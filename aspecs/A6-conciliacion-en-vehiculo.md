# A.SPEC A6 — Conciliar con la carga en el vehículo y retornar al cerrar

> `risk: high` — Cambia la máquina de estados de la jornada y el momento en que se mueven stock y cilindros (dinero/stock). La reversión es por código; no hay migración. `approver:` humano obligatorio (§4.1/§10.2).
> `mode: extreme-poverty` — `toolcalls: 0` (implementación en el hilo principal; sin task tools).

## WHY

Hoy `return_remaining_stock` (`services/load_plans.py`) hace tres cosas en una sola acción de
"Retornar remanente": devuelve el stock del almacén móvil (`TRANSFER_IN`), devuelve físicamente
los cilindros a bodega y recién entonces deja la jornada en `AWAITING_RECONCILIATION`. Peor:
`mark_session_returning` invoca ese retorno incluso al pasar `OUTBOUND → RETURNING`.

Consecuencia: cuando el operador abre la conciliación, el vehículo ya está vacío. El conteo
físico siempre muestra "No hay líneas para conciliar todavía", el estado queda `MATCHED` sin
evidencia y la conciliación no puede detectar faltantes. Evidencia en vivo (jornada
`dc4a8595-…`, T5H1234): `TRANSFER_IN` confirmado 00:17:13, cilindro CIL-0011 ya en
`EN_ALMACEN_VACIO`, almacén móvil en 0 y vista de conciliación sin líneas, mientras la preview
viva v1 seguía declarando 1 bulto.

## WHAT

La conciliación se hace **con la carga todavía en el vehículo**:

1. `OUTBOUND → RETURNING` solo marca el regreso (sin mover nada).
2. `RETURNING → AWAITING_RECONCILIATION` es una transición nueva (`begin_session_reconciliation`),
   sin `TRANSFER_IN` ni cambios de estado de cilindros.
3. En `AWAITING_RECONCILIATION` la vista de conciliación deriva lo esperado del stock del almacén
   móvil y los cilindros físicamente en el vehículo **sin duplicar el mismo envase** (1 envase
   lleno = 1 unidad de stock), y el conteo registra diferencias reales.
4. El retorno físico (stock + cilindros a bodega) ocurre **solo al cerrar**, dentro de la misma
   transacción que valida el conteo `MATCHED` sin discrepancias abiertas.

## SCOPE

- `plugins/logistics/backend/services/load_plans.py` (`return_remaining_stock`: sin transición de estado).
- `plugins/logistics/backend/services/sessions.py` (`mark_session_returning`, nueva `begin_session_reconciliation`).
- `plugins/logistics/backend/services/reconciliation.py` (`close_vehicle_session`: retorno físico al cerrar).
- `plugins/logistics/backend/services/stock_bridge.py` (import roto `_ensure_mobile_warehouse_for_vehicle` → `ensure_mobile_warehouse_for_vehicle`; prerrequisito de verificación: sin él ninguna prueba de la suite logística importa `confirm_admin`).
- `plugins/logistics/backend/routers/sessions.py` (endpoint `POST /{session_id}/begin-reconciliation`).
- Frontend de jornadas: `api/sessions.ts` (nueva llamada + `closeVehicleSession`), `pages/VehicleSessionDetailPage.tsx`, `components/vehicle-sessions/modals/ReconciliationModal.tsx`, `SessionReconciliationTab.tsx`, `session-ui-map.ts`.
- `AGENTS.md`: regla de dominio permanente.
- Test nuevo: `plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py`.

## OUT OF SCOPE

- Esquema, migraciones, tablas nuevas (no hay cambio de DB).
- Precio, ventas, `plugins/ventas/backend/models.py`.
- La frescura/roles de la carta porte (preview viva) y la emisión oficial.
- Resolución automática de discrepancias: el operador recuenta (endpoint existente), como hoy.
- Rediseñar el stepper o los paneles de ruta.

## CONTRACT

- **Pre:** tras volver de ruta, la jornada entra a conciliación con el vehículo vacío (stock y cilindros ya devueltos); el conteo nunca tiene líneas.
- **Post:**
  - `begin_session_reconciliation` deja la sesión en `AWAITING_RECONCILIATION` conservando intactos el stock del almacén móvil y los cilindros con `session_id` en estados retornables.
  - `get_reconciliation_view` en ese estado devuelve líneas con `expected_quantity > 0` por cada producto con carga móvil o cilindros en el vehículo, tomando el mayor de ambas fuentes para no contar dos veces el mismo envase.
  - `record_reconciliation_count` compara contra esas líneas (MATCHED/HAS_DIFF reales).
  - `close_vehicle_session` ejecuta `TRANSFER_IN` del remanente y devuelve los cilindros a `session.origin_warehouse_id` antes de cerrar; al terminar, el almacén móvil queda en 0 y la jornada en `CLOSED`.
  - Si no hay stock ni cilindros que devolver, el cierre no crea operaciones vacías.
- **Verdad nueva:** existe un estado observable (`AWAITING_RECONCILIATION`) en el que la carga sigue físicamente en el vehículo y el conteo se calcula contra ella; el retorno ocurre en el cierre.

## INVARIANTS

```yaml
invariants:
  - "load_plans.return_remaining_stock ya no cambia session.status (no escribe AWAITING_RECONCILIATION)."
  - "begin-reconciliation no ejecuta TRANSFER_IN ni cambia current_state de cilindros."
  - "close_vehicle_session sigue exigiendo conciliación registrada MATCHED y sin discrepancias abiertas."
  - "close_vehicle_session no crea TRANSFER_IN vacío cuando el almacén móvil está en 0 y no hay cilindros retornables."
  - "El stock origen vuelve a su cantidad previa a la carga tras el cierre (ida y vuelta simétrica)."
  - "Un cilindro cargado desde stock no incrementa el esperado dos veces: max(saldo móvil, cilindros físicos por producto)."
  - "Outbound/return/cancel/replan mantienen su comportamiento salvo el momento del retorno físico."
  - "Tenant isolation se mantiene en todas las consultas nuevas."
```

## VERIFICATION

```bash
# 1. El retorno ya no transiciona la jornada
grep -n 'session.status = "AWAITING_RECONCILIATION"' plugins/logistics/backend/services/load_plans.py && exit 1 || echo OK

# 2. Test nuevo: conciliación con carga en el vehículo + retorno al cerrar
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py -q

# 3. Regresión de cierre, carga, outbound y replan
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_replan_pending_link.py \
  plugins/logistics/backend/tests/test_e2e_inbound_outbound_blackbox.py \
  plugins/logistics/backend/tests/test_outbound_sc_sp_carga.py \
  plugins/logistics/backend/tests/test_confirm_sp_ifp_with_vehicle_creates_draft_and_mobile_stock.py -q

# 4. Tipado frontend (se compara contra el baseline: 1 error preexistente en logistics-route-context.test.ts)
corepack pnpm --filter @systutor/web exec tsc --noEmit
```

## ROLLBACK

`git revert` del commit de esta A.SPEC. Sin migración ni datos persistidos nuevos: las jornadas
existentes en `AWAITING_RECONCILIATION` con vehículo vacío siguen cerrando (el cierre solo devuelve
lo que quede). No hay replay: el `TRANSFER_IN` es idempotente por `session:operation:index`.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/logistics/backend/services/load_plans.py
    - plugins/logistics/backend/services/sessions.py
    - plugins/logistics/backend/services/reconciliation.py
    - plugins/logistics/backend/services/stock_bridge.py
    - plugins/logistics/backend/routers/sessions.py
    - plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py
    - plugins/logistics/frontend/api/sessions.ts
    - plugins/logistics/frontend/pages/VehicleSessionDetailPage.tsx
    - plugins/logistics/frontend/components/vehicle-sessions/modals/ReconciliationModal.tsx
    - plugins/logistics/frontend/components/vehicle-sessions/SessionReconciliationTab.tsx
    - plugins/logistics/frontend/components/vehicle-sessions/session-ui-map.ts
    - AGENTS.md
    - ADD/aspecs/A6-conciliacion-en-vehiculo.md
  prohibited:
    - plugins/logistics/backend/models.py
    - apps/api/migrations/
    - plugins/ventas/
    - plugins/logistics/backend/services/route_control.py
    - plugins/logistics/backend/services/load_serials.py
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - "Transición de jornada RETURNING → AWAITING_RECONCILIATION"
    - "Cierre de jornada (close_vehicle_session)"
    - "Vista y registro de conciliación"
  indirect:
    - "Stepper y consola de jornada en frontend"
    - "Stock del almacén móvil y de origen al cerrar"
    - "Estados de cilindros en el retorno"
  must_not_affect:
    - "Confirmación de carga y salida (load_plans.confirm_load_plan, depart)"
    - "Cancelación temprana y replan"
    - "Facturación/ventas y carta porte oficial"
    - "Aislamiento por tenant"
```

## Composition

```yaml
composition:
  requires_aspecs: []
  must_compose_with:
    - "Regla de dominio 'jornadas de recojo salen vacías' (AGENTS.md)"
  systemic_invariants:
    - "Una jornada sin carga puede conciliarse y cerrarse sin líneas (pickup-only)."
  composition_checks:
    - "Jornada vacía: begin-reconciliation → conteo vacío MATCHED → close sin TRANSFER_IN vacío → CLOSED."
    - "Jornada con carga: begin-reconciliation conserva stock móvil → conteo con líneas → close devuelve stock y cilindros."
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations:
    - plugins/logistics/backend/services/sessions.py
    - plugins/logistics/backend/services/reconciliation.py
```

## Traceability

- Requirement: conciliación debe hacerse en el vehículo (decisión del approver, 2026-12-07).
- owner: agente OpenCode (SubQ Savant)
- approver: Lucas (approver humano del repo)
- Commit: 2acb0df
- Deployment: no aplica (dev local)

## Definition of Done

- [x] Objective satisfied
- [x] Scope respected
- [x] Contract satisfied
- [x] Independent falsable truth exists now
- [x] Invariants preserved
- [x] Verification passed
- [x] Rollback / compensation is honest
- [x] Composition checks passed when applicable
- [x] No unrelated changes
- [x] Structural constraints respected
- [x] Traceability established
