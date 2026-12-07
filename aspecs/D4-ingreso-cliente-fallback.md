# A.SPEC D4 — Fallback "Confirmar ingreso" a cliente y proveedor sin jornada

> `risk: high` — Cambia posesión de activos del cliente y la confirmación de custodia de proveedor; toca ventas, compras, logística y trazabilidad documental. `approver:` Lucas (humano).
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

Una salida confirmada (`DESPACHADO`, "Salida confirmada") deja los cilindros "en camino", pero el ingreso solo se confirma con una operación de ruta. Si la salida se creó sin jornada (`session_id = null`), no existe forma de confirmar que el cliente o el proveedor recibieron los cilindros: el activo queda con advertencias/desviación y sin comprobante. El approver aprobó un fallback para ambos lados: **cliente** (ventas) y **proveedor** (compras).

## WHAT

### Cliente — Salidas a cliente (ventas)
Para una salida `DESPACHADO` **sin jornada**, en la tabla "Salidas a cliente" aparece el botón **"Confirmar ingreso a cliente"**. Al usarlo:

1. Se bloquea la salida (`SELECT ... FOR UPDATE`) y se validan: tenant, estado `DESPACHADO`, ausencia de jornada, cliente del tenant, ítems no vacíos, y que **todos** los cilindros pertenezcan a la salida, estén activos, en estado compatible (`LLENADO_OK` o `EN_RUTA`) y con ubicación coherente.
2. Cada cilindro transiciona a `EN_CLIENTE_LLENO` con evento `CUSTOMER_DELIVERY` al cliente.
3. Se registra el hecho de negocio persistente **`ventas.dispatch.customer_entry_confirmed`** en `event_logs` (`entity_type=sales_dispatch`, `entity_id=dispatch.id`, payload con cilindros y cliente). **Este evento, no el POD, es la fuente de verdad** de `customer_entry_confirmed`.
4. Se emite un único **POD** HTML A4 (`module=ventas`, `entity_type=sales_dispatch`, `template_code=POD`, `status=ISSUED`) registrado en Trazabilidad documental.
5. La salida conserva `status=DESPACHADO`; no se mueve stock.
6. La UI muestra el badge **"Recibido por cliente"** cuando el flag es true; si no, **"En camino"**. El botón desaparece tras confirmar.

### Proveedor — Salidas a proveedor (compras)
Para un despacho `DESPACHADO` **sin jornada**, en "Salidas a proveedor" aparece **"Confirmar ingreso a proveedor"**:

1. Bloqueo y validación equivalentes (tenant, estado, sin jornada, proveedor, ítems `EN_CUSTODIA`, cilindros activos y pertenecientes al despacho).
2. Se registra el hecho **`compras.dispatch.supplier_entry_confirmed`** en `event_logs` (`entity_type=com_dispatch`, `entity_id=dispatch.id`).
   - Compras **no escribe** `lg_*` (VISION-001): la custodia sigue siendo `ComDispatchCylinder.status='EN_CUSTODIA'`.
3. Se emite un único documento **"Comprobante de ingreso a proveedor"** (`module=compras`, `entity_type=com_dispatch`, `template_code=INGRESO_PROVEEDOR`, `status=ISSUED`).
4. La UI distingue **"En camino"** de **"Recibido por proveedor"**.

### Común
- **Idempotencia y concurrencia**: bloqueo transaccional de la salida; si el evento de negocio ya existe, se responde el mismo resultado sin re-transicionar, sin nuevo evento y sin nueva versión documental. Dos solicitudes concurrentes no pueden confirmar dos veces.
- **Atomicidad total**: si cualquier cilindro falla la validación o la transición, se revierte todo (ningún cilindro cambia, no hay evento, no hay documento). Prohibida la confirmación parcial.
- **Documento vs hecho**: si el POD/documento se anula después, el hecho de negocio persiste y un reintento no vuelve a transicionar ni duplica; devuelve el estado confirmado.
- **Toast único** (solo si el documento quedó registrado):
  - Cliente: `Ingreso a cliente confirmado. 1 documento guardado en Trazabilidad documental`
  - Proveedor: `Ingreso a proveedor confirmado. 1 documento guardado en Trazabilidad documental`
- No se abren documentos ni se fuerzan descargas.

## SCOPE

- Ventas backend: `plugins/ventas/backend/services/dispatch_customer_entry.py` (nuevo), `plugins/ventas/backend/services/dispatch_documents.py` (nuevo), `plugins/ventas/backend/routers/dispatches.py`.
- Compras backend: `plugins/commerce/purchase/backend/services/dispatch_supplier_entry.py` (nuevo), `plugins/commerce/purchase/backend/services/dispatch_documents.py` (nuevo), `plugins/commerce/purchase/backend/routers/dispatches.py`.
- Frontend ventas: `plugins/ventas/frontend/{types.ts,api.ts,pages/SalesDispatchesPage.tsx}`.
- Frontend compras: `plugins/commerce/purchase/frontend/{types.ts,api.ts,pages/DispatchesPage.tsx}`.
- Tests: `plugins/ventas/backend/tests/` (nuevo) y `plugins/commerce/purchase/backend/tests/` o ubicación existente equivalente; tests de concurrencia, rollback, tenant, estados incompatibles y reintento tras anulación documental.
- `ADD/aspecs/D4-ingreso-cliente-fallback.md` (esta A.SPEC).

## OUT OF SCOPE

- Cambiar `DESPACHADO` o crear estados nuevos persistentes.
- Migraciones/columnas: el flag se deriva de `event_logs`.
- Entregas con jornada (siguen por ruta/POD de D2).
- Devoluciones / "Ingresos desde cliente" / `RETORNADO` de proveedor.
- Re-emitir documentación anulada automáticamente.
- Flujo de proveedores más allá del comprobante de ingreso: no se toca `lg_*`.

## CONTRACT

- **Pre:** salida `DESPACHADO` sin jornada; cilindros sin hecho de ingreso confirmado; UI sin distinción "recibido".
- **Post:**
  - `POST /api/v1/plugins/ventas/salidas-a-cliente/{id}/confirm-customer-entry` → salida con `customer_entry_confirmed=true`, POD y cilindros `EN_CLIENTE_LLENO`.
  - `POST /api/v1/plugins/compras/purchase/dispatches/{id}/confirm-supplier-entry` → despacho con `supplier_entry_confirmed=true` y documento de ingreso.
  - Ambos hechos persisten en `event_logs` con `entity_id` de la salida y son consultables/verificables.
  - Reintentos devuelven el mismo resultado sin nuevas transiciones/eventos/documentos.
  - Con jornada → 409; estado distinto de `DESPACHADO` → 400; tenant ajeno → 404; inconsistencia de cilindro → 409/400 con rollback total.
  - **Verdad nueva:** una salida sin jornada puede confirmar el ingreso de cliente/proveedor de forma atómica, idempotente y auditable, con evidencia documental y sin mover stock.
- Depende de D1 (índice/documentos) y D2 (convención `document`).

## INVARIANTS

```yaml
invariants:
  - "El stock no se ajusta: no se ejecuta ningún movimiento de inventario."
  - "Una salida con session_id nunca usa el fallback (409)."
  - "status permanece DESPACHADO en ventas y compras."
  - "El flag customer_entry_confirmed/supplier_entry_confirmed se deriva de event_logs, no del POD."
  - "Concurrencia: dos solicitudes simultáneas producen un solo evento y una sola transición."
  - "Rollback total: fallo en cualquier cilindro no deja transiciones, eventos ni documentos parciales."
  - "Aislamiento por tenant en salida, evento y documento."
  - "Reintento tras anulación documental no duplica el hecho de negocio."
  - "Compras no escribe tablas lg_*."
```

## VERIFICATION

```bash
# Fallback cliente
.venv/bin/python -m pytest plugins/ventas/backend/tests/test_dispatch_customer_entry.py -q
# Fallback proveedor
.venv/bin/python -m pytest plugins/commerce/purchase/backend/tests/test_dispatch_supplier_entry.py -q
# Regresión documental y flujos
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_documents_operational.py -q
corepack pnpm --filter @systutor/web exec tsc --noEmit
```

Tests obligatorios de D4:
1. cliente: confirmación feliz + cilindro `EN_CLIENTE_LLENO` + evento + POD único.
2. proveedor: confirmación feliz + evento + documento, sin escritura `lg_*`.
3. concurrencia: dos solicitudes simultáneas → un solo evento/transición.
4. rollback: un cilindro incompatible entre varios → ninguno cambia, sin evento/documento.
5. tenant: salida de otro tenant → 404; no filtra datos.
6. estado incompatible: salida `PREPARADO`/`CANCELADO` → 400.
7. retry tras anulación documental: el hecho persiste, no re-transiciona ni duplica.
8. con jornada → 409.

## ROLLBACK

`git revert`. Sin migración. Los cilindros ya transicionados se corrigen con transición manual auditada; los eventos/documentos quedan en el historial. El botón desaparece y las salidas sin jornada vuelven a quedar sin confirmar.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/ventas/backend/services/dispatch_customer_entry.py
    - plugins/ventas/backend/services/dispatch_documents.py
    - plugins/ventas/backend/routers/dispatches.py
    - plugins/ventas/backend/tests/**
    - plugins/ventas/frontend/types.ts
    - plugins/ventas/frontend/api.ts
    - plugins/ventas/frontend/pages/SalesDispatchesPage.tsx
    - plugins/commerce/purchase/backend/services/dispatch_supplier_entry.py
    - plugins/commerce/purchase/backend/services/dispatch_documents.py
    - plugins/commerce/purchase/backend/routers/dispatches.py
    - plugins/commerce/purchase/backend/tests/**
    - plugins/commerce/purchase/frontend/types.ts
    - plugins/commerce/purchase/frontend/api.ts
    - plugins/commerce/purchase/frontend/pages/DispatchesPage.tsx
    - plugins/commerce/frontend/components/operations/OperationStatusBadge.tsx
    - tools/e2e/d4-ingreso-fallback.mjs
    - ADD/aspecs/D4-ingreso-cliente-fallback.md
  prohibited:
    - vendor/systutor-core/**
    - apps/web/src/features/documents/**
    - plugins/ventas/backend/services/dispatches.py
    - plugins/commerce/purchase/backend/services/dispatches.py
    - plugins/logistics/backend/services/**
    - apps/api/migrations/
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - salidas a cliente/proveedor (flag, endpoint, botón)
    - cilindros del cliente (EN_CLIENTE_LLENO)
    - event_logs (hechos de ingreso)
    - índice documental (POD / ingreso proveedor)
  indirect:
    - resumen de activos del cliente
    - custodia de proveedor
    - UI de salidas
  must_not_affect:
    - stock e inventario
    - salidas con jornada
    - devoluciones y RETORNADO
    - tablas lg_* desde compras
    - aislamiento por tenant
```

## Composition

```yaml
composition:
  requires_aspecs: ["D1", "D2"]
  must_compose_with: []
  systemic_invariants:
    - "Ambos documentos usan la misma base A4/HTML/sha256 del índice D1."
  composition_checks:
    - "Cliente y proveedor sin jornada: ingreso confirmado, un evento por salida, un documento, stock intacto y badges correctos."
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations:
    - plugins/ventas/backend/services/dispatch_customer_entry.py
    - plugins/commerce/purchase/backend/services/dispatch_supplier_entry.py
```

## Traceability

- Requirement: fallback "Confirmar ingreso" para salidas sin jornada en cliente y proveedor, aprobado con precisiones (2026-12-07).
- owner: agente OpenCode (SubQ Savant)
- approver: Lucas
- Commit: eeb476e (merge D4) + 530b7d3 (badge/anulado/validacion proveedor)
- Deployment: no aplica (dev local)
- Evidencia: `/tmp/opencode/D4-ingreso-cliente-proveedor.mp4` (E2E), enviada a Milton por WhatsRust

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
