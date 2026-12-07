# A.SPEC A4 — Estándar de tablas + países y documentos (UX-CRM)

> `risk: normal` — Toca componente tabla compartido (alto reuso, cambio aditivo) + seeds CRM idempotentes. Sin señales §4.1 high.
> `mode: extreme-poverty` — `toolcalls: 0|1` (solo GENERATOR si hay implementación).
> Prototipo UX: `/Descargas/systutor-flujo-v6.html` (referencia, no copiar).
> Evidencia origen (verificada en código + DB live `systutor@localhost:6432`): `crm_geography` VACÍA (0 filas); `GEOGRAPHY_SEEDS` solo `PE/CR/ES` (`plugins/crm/backend/services/geography.py:21,79,113`); `data-table.tsx` sin sorting y `paginated-data-table.tsx` sin `onRowDoubleClick`; doc-types `RUC/DNI` existen en live pero el combo depende de países.

## WHY

Papá (WhatsApp 6/12): doble clic sin estándar visible; encabezados no ordenan; combo país vacío y sin CL/MX/AR; documentos "sin opciones"; columna País vacía en alguna pantalla; hora ausente en formularios clave.

## WHAT

1. Estándar tabla: 1 clic selecciona/vista previa, doble clic abre detalle, con pista visual (cursor + tooltip "Doble clic para ver detalle"); sorting por encabezado (asc/desc + indicador ▲▼) en `DataTable` y propagar `onRowDoubleClick` en `PaginatedDataTable`.
2. Países y documentos: seeds `CL/MX/AR` (+ departamentos principales) + migración/seed idempotente que puebla `crm_geography` en live; default documento (RUC si PE+empresa); columna País donde falte (Proveedores); hora en formularios donde el backend ya la soporte (sin migraciones nuevas salvo la de seed).

## SCOPE

`vendor/systutor-shell/src/ui/data-table.tsx`, `paginated-data-table.tsx`; `plugins/crm/backend/services/geography.py` (seeds CL/MX/AR), `plugins/crm/migrations/00xx_geography_latam_v1.py` (kernel runtime, up+down, idempotente); `plugins/crm/frontend` (defaults país/documento, columna País Proveedores si falta); hora solo en formularios con campo backend existente (`delivery_time`, `planned_start_at/end_at`).

## OUT OF SCOPE

Cambiar máquinas de estado, runtime jornadas, stock, nuevas entidades, copiar JS del prototipo, datos hardcodeados en producción (solo seeds), tocar `ventas/backend/models.py`, `logistics/backend/services/sessions|load_plans|route_control`.

## CONTRACT

Pre: tabla sin sort, `crm_geography` vacía en live. Post: clic en encabezado ordena (3 estados: asc→desc→off) con ▲▼; doble clic abre el mismo detalle que el botón Ver; combo país lista PE/CR/ES/CL/MX/AR; doc por defecto preseleccionado y cambiable; columna País con dato, no vacía; hora capturada donde aplique. Todo aditivo: pantallas que no usen sort/doble-clic siguen igual.

## INVARIANTS

```yaml
invariants:
  - Tablas existentes MUST NOT cambiar comportamiento por defecto (sort/doble-clic opt-in por props).
  - Seeds MUST ser idempotentes (ON CONFLICT DO NOTHING, re-ejecutables).
  - Sin migraciones destructivas ni borrado de datos.
  - Tenant isolation MUST hold.
```

## VERIFICATION

* `tsc` en shell + frontend afectado verde; `pytest plugins/crm -q` verde.
* En live (tenant prueba, luego cleanup): `SELECT DISTINCT country_code FROM crm_geography` incluye PE/CR/ES/CL/MX/AR; combo país y documentos con opciones; screenshot Playwright de tabla ordenada + combo país + columna País (evidencia para WhatsApp).
* `git diff --stat` solo archivos allowed.

## ROLLBACK

Reversible. `downgrade` de la migración de seed ejecutado en VERIFY (§9.1); revert de commits del componente tabla (aditivo, sin consumidores obligados).

## Change Surface

```yaml
change_surface:
  allowed:
    - vendor/systutor-shell/src/ui/data-table.tsx
    - vendor/systutor-shell/src/ui/paginated-data-table.tsx
    - plugins/crm/backend/services/geography.py
    - plugins/crm/migrations/00xx_geography_latam_v1.py
    - plugins/crm/frontend/components/ModalNuevoCliente.tsx
    - plugins/crm/frontend/components/FiscalInfoSection.tsx
    - plugins/crm/frontend/pages/CustomersListPage.tsx
    - plugins/commerce/purchase/frontend/components/SupplierFormModal.tsx
    - plugins/commerce/purchase/frontend/pages/**
    - plugins/crm/backend/tests/**
    - tools/e2e/captures-a4.*
  prohibited:
    - plugins/logistics/backend/services/sessions.py
    - plugins/logistics/backend/services/load_plans.py
    - plugins/logistics/backend/services/route_control.py
    - plugins/ventas/backend/models.py
    - apps/api/migrations/**
```

## Blast Radius

```yaml
blast_radius:
  direct: [tabla compartida (aditivo), seeds geografía, combos país/documento]
  indirect: [todas las pantallas con DataTable (sin cambio por defecto)]
  must_not_affect: [jornadas runtime, stock, ventas, tenant isolation]
```

## Composition

```yaml
composition:
  requires_aspecs: []
  must_compose_with: [F000, A1, A2, A3]
  systemic_invariants: [cero diff Repartos runtime, seeds idempotentes]
  composition_checks: [tablas A1/A2/A3 siguen verdes con el componente actualizado]
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations: [vendor/systutor-shell/src/ui/data-table.tsx]
```

## Traceability

* Requirement: feedback papá WhatsApp 6/12 (doble clic, sort, hora, RUC/DNI, países CL/CR/MX/AR, columna País)
* owner: TBD (GENERATOR TT)
* approver: TBD
* Commit: pendiente en `add/a4-ux-crm` (`/tmp/opencode/systutor-a4-uxcrm`)
* Deployment: n/a

## Definition of Done

* [ ] Objective satisfied
* [ ] Scope respected
* [ ] Contract satisfied
* [ ] Independent falsable truth exists now
* [ ] Invariants preserved
* [ ] Verification passed
* [ ] Rollback / compensation is honest
* [ ] Composition checks passed when applicable
* [ ] No unrelated changes
* [ ] Structural constraints respected
* [ ] Traceability established
