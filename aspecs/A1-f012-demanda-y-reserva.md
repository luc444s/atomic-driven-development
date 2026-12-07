# A.SPEC A1 — Demanda unificada y reserva desde demanda (F012)

> `risk: normal` — Amplía `lg_orders`, nueva tabla enlace, sin tocar runtime de jornadas ni stock ledger. Sin señales §4.1 high.
> `mode: extreme-poverty` — `toolcalls: 0|1` (solo GENERATOR si hay implementación).
> Prototipo UX: `/Descargas/systutor-flujo-v6.html` (referencia visual/funcional, datos ficticios; no copiar JS/pesos/rutas).

## WHY

`ventas_orders` confirmadas terminan aisladas (`plugins/ventas/backend/services/orders.py:10-18`); `lg_orders`, `lg_plan_preloads` y `lg_planning_reservations` no consumen ventas. Planning calcula cobertura (`services/planning.py:list_stock_summary`) pero nunca reserva (`stk_allocation`). Sin demanda unificada no hay planificación masiva ni parcial.

## WHAT

Ampliar `lg_orders/items` como demanda con origen/trazabilidad + crear `lg_reservation_demands` + exponer `GET /logistics/demand` (agregador) y `POST /planning-reservations/from-demand` (bulk en TX con `FOR UPDATE` + `allocate_stock` al aprobar) + tab Demanda pendiente precargada.

## SCOPE

Modelos `plugins/logistics/backend/models/operations.py:LogisticsOrder/Item`, `models/planning.py:LogisticsPlanningReservation`; migraciones kernel `plugins/logistics/migrations/0xx_demand_source_v1.py`, `0yy_reservation_demands_v1.py`; servicios `services/planning_reservations.py` (solape intervalo, capacidad, create/activate/cancel), `services/planning.py` (pending, stock-summary); routers `routers/planning_reservations.py`; frontend `frontend/planning/**`, `frontend/api/planning.ts`.

## OUT OF SCOPE

`plugins/ventas/**`, `plugins/commerce/**`, `services/sessions.py`, `services/load_plans.py:confirm_*`, `route_control/*`, `vehicle-sessions/*`; copiar JS del prototipo `/Descargas/systutor-flujo-v6.html`; pesos ficticios; rutas estáticas; crear `TransportDemand`; auto-crear jornadas.

## CONTRACT

Pre: reserva con `vehicle_id/origin_warehouse_id/driver/start/end` válidos; `lg_orders` con `quantity_requested`. Post: solo `CONFIRMADO+PROPIO+pending>0` visible con `pending = requested - reserved_open - attended`; `from-demand` crea reserva + enlaces en una TX; doble concurrente sobre misma línea → 1 gana 409; `EXTERNO/DRAFT/CANCELLED/cotización no convertida` excluidos; aprobar reserva genera `allocation` activa.

## INVARIANTS

```yaml
invariants:
  - Tenant isolation MUST hold en cada query (tenant_id).
  - Misma cantidad pendiente MUST NOT asignarse a dos reservas abiertas (FOR UPDATE + uq).
  - Jornada auto-creada MUST NOT existir.
  - Ruta MUST provenir de delivery-points/crm_addresses, no de estáticos.
  - Auditoría y outbox existentes MUST preservarse.
```

## VERIFICATION

* `GET /demand` con filtros fecha/almacén/origen/tipo excluye drafts/cancelados/externos/cotizaciones.
* Doble `POST from-demand` misma línea concurrente → segundo 409, `count(lg_reservation_demands)` estable.
* Replay con mismo `correlation_id`/`Idempotency-Key` → 1 fila (`uq tenant+source`, `uq reservation+item`).
* `pytest plugins/logistics/backend/tests -k "planning or reservation"` verde; `tsc` frontend planning verde.

## ROLLBACK

Reversible. `downgrade` de ambas migraciones ejecutado en VERIFY (§9.1). `cancel_reservation` libera `qty_reserved`. Sin dinero ni movimientos físicos en esta A.SPEC.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/logistics/backend/models/operations.py
    - plugins/logistics/backend/models/planning.py
    - plugins/logistics/migrations/0xx_demand_source_v1.py
    - plugins/logistics/migrations/0yy_reservation_demands_v1.py
    - plugins/logistics/backend/services/planning_reservations.py
    - plugins/logistics/backend/services/planning.py
    - plugins/logistics/backend/routers/planning_reservations.py
    - plugins/logistics/backend/schemas.py
    - plugins/logistics/frontend/planning/**
    - plugins/logistics/frontend/api/planning.ts
  prohibited:
    - plugins/ventas/**
    - plugins/commerce/**
    - plugins/stock/**
    - plugins/logistics/backend/services/sessions.py
    - plugins/logistics/backend/services/load_plans.py
    - plugins/logistics/backend/services/route_control.py
    - plugins/logistics/frontend/components/vehicle-sessions/**
```

## Blast Radius

```yaml
blast_radius:
  direct: [demanda unificada, reservas from-demand]
  indirect: [calendario, stock-summary]
  must_not_affect: [jornadas runtime, ventas, commerce, tenant isolation]
```

## Composition

```yaml
composition:
  requires_aspecs: []
  must_compose_with: [A2-consume-demand, A3-materializa]
  systemic_invariants: [cero diff Repartos, sin doble reserva, idempotencia por source]
  composition_checks: [A2 ve demanda A1 sin duplicar; A3 materializa reserva A1]
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations: [plugins/logistics/backend/services/planning_reservations.py]
```

## Traceability

* Requirement: F012 demanda + reserva (PRE-SPEC F000 §A1)
* owner: deepseek v4.1 flash (A1 F012)
* approver: TBD
* Commit: pendiente en `add/f012-demanda` (`/tmp/opencode/systutor-f012-demanda`)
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
