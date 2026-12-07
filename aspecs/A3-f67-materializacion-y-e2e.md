# A.SPEC A3 — Materialización en Repartos, backfill y E2E (F67)

> `risk: high` — Roza jornadas y stock; exige approver humano (§4.1, §10.2).
> `mode: extreme-poverty` — `toolcalls: 0|1` (solo GENERATOR si hay implementación).
> Prototipo UX: `/Descargas/systutor-flujo-v6.html` (referencia visual/funcional, datos ficticios; no copiar JS/pesos/rutas).

## WHY

La reserva aprobada no deja `Carga planificada` utilizable en el vehículo; el histórico (ventas confirmadas, operaciones pendientes, reservas) no tiene demanda; faltan E2E 01-16, regresión y prueba de aislamiento tenant sin tocar Repartos.

## WHAT

Llamar `activate → linked_session DRAFT + load_plan DRAFT` visible en Carga planificada con cero diff en Repartos + `demand-sync` backfill idempotente + E2E 01-16 + regresión + aislamiento.

## SCOPE

Llamada a `plugins/logistics/backend/services/planning_reservations.py:activate`; lectura `frontend/planning/panels/vehicle-planned-load-panel.tsx`, `components/vehicle-sessions/SessionLoadTab.tsx`; `tools/e2e/**`; `plugins/ventas/backend/tests/**`, `plugins/logistics/backend/tests/**`, `plugins/stock/backend/tests/**`; script nuevo `scripts/demand-sync*` (runtime kernel, nunca `apps/api/migrations`).

## OUT OF SCOPE

Cualquier edición en `frontend/components/vehicle-sessions/**`, `backend/services/sessions.py`, `backend/services/load_plans.py`, `services/route_control.py`, `routers/route_control.py`; esquema comercial; endpoints comerciales nuevos; copiar JS del prototipo.

## CONTRACT

Pre: reserva APROBADA de A1 con líneas de A2. Post: aparece en Carga planificada del vehículo y se materializa con el flujo Repartos existente; backfill solo crea demanda para `CONFIRMED/PARTIAL` con `pendiente>0` con `ON CONFLICT DO NOTHING`; `CLOSED/DISPATCHED` sin demanda nueva; replay de eventos/requests sin duplicados; tenant B no ve demanda de tenant A.

## INVARIANTS

```yaml
invariants:
  - Repartos runtime MUST NOT cambiar (diff vacío en sessions/load_plans confirm/vehicle-sessions).
  - Stock MUST NOT descontar dos veces (allocation->sale_out + idempotency_key + uq ledger).
  - Tenant B MUST NOT ver ni asignar demanda/vehículos/activos de tenant A.
  - Jornadas históricas MUST NOT alterarse.
```

## VERIFICATION

* `git diff -- plugins/logistics/frontend/components/vehicle-sessions plugins/logistics/backend/services/sessions.py plugins/logistics/backend/services/load_plans.py` vacío.
* E2E 01-16 verdes: 01 flujo completo, 02 directo, 03 masiva por ruta, 04 proveedor, 05 recojo/tramo, 06 mixto, 07 externo excluido, 08 capacidad rechazada, 09 solape rechazado, 10 parcial deja resto, 11 concurrencia, 12 cancel libera, 13 replay, 14 materializable, 15 regresión, 16 aislamiento.
* `demand-sync --dry-run` + re-ejecución estable (`count` estable).

## ROLLBACK

`cancel_reservation` libera `qty_reserved`; `demand-sync --revert-run-id` auditable revierte solo lo creado por ese run; si creó tablas auxiliares, `downgrade` ejecutado en VERIFY (§9.1). Compensación documentada si la jornada ya salió (no se borra ejecución).

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/logistics/backend/services/planning_reservations.py
    - plugins/logistics/frontend/planning/panels/vehicle-planned-load-panel.tsx
    - tools/e2e/**
    - plugins/ventas/backend/tests/**
    - plugins/logistics/backend/tests/**
    - plugins/stock/backend/tests/**
    - scripts/demand-sync*
  prohibited:
    - plugins/logistics/frontend/components/vehicle-sessions/**
    - plugins/logistics/backend/services/sessions.py
    - plugins/logistics/backend/services/load_plans.py
    - plugins/logistics/backend/services/route_control.py
    - plugins/logistics/backend/routers/route_control.py
    - plugins/logistics/backend/routers/sessions.py
    - plugins/ventas/backend/models.py
    - plugins/commerce/**
```

## Blast Radius

```yaml
blast_radius:
  direct: [materialización lectura, backfill, e2e]
  indirect: [carga planificada visible]
  must_not_affect: [jornadas runtime, stock ledger, ventas, tenant isolation]
```

## Composition

```yaml
composition:
  requires_aspecs: [A1-contrato-demand, A2-pedido-publicado]
  must_compose_with: []
  systemic_invariants: [cero diff Repartos, sin doble descuento, tenant aislado]
  composition_checks:
    - reserva A1+A2 aparece en vehículo y materializa sin cambios Repartos
    - E2E 01-16 verdes en conjunto
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations: []
```

## Traceability

* Requirement: F67 materialización + E2E (PRE-SPEC F000 §A3)
* owner: gpt (A3 F67)
* approver: humano (high exige humano)
* Commit: pendiente en `add/f67-materializacion` (`/tmp/opencode/systutor-f67-materializacion`)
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
