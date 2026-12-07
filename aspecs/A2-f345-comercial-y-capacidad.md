# A.SPEC A2 — Ventas unificada, operaciones y capacidad por tramo (F345)

> `risk: normal` — UI comercial + atributos, sin runtime de jornadas ni movimientos stock. Sin señales §4.1 high.
> `mode: extreme-poverty` — `toolcalls: 0|1` (solo GENERATOR si hay implementación).
> Prototipo UX: `/Descargas/systutor-flujo-v6.html` (referencia visual/funcional, datos ficticios; no copiar JS/pesos/rutas).

## WHY

Cotización y pedido viven en superficies separadas; falta `channel/transporte`; `SalesDispatch` no tiene `order_id` (`plugins/ventas/backend/models.py:98-129`) y va por cilindros desligado del pedido; la capacidad del prototipo usa pesos ficticios (`products{full:60/empty:45}`) y rutas estáticas en vez de `weight_kg + net_weight_kg` y puntos reales.

## WHAT

Unificar visualmente `VentasPage` (tabs + filtros + columna logística) con modal comercial compartido; añadir `channel/transport_mode` + `POST /orders/{id}/formalize` + `POST /demand/direct` (`Nueva operación directa`); calcular capacidad por tramo (inicial/entregas/recojos/pico/retorno) con pesos reales; publicar `ventas.order.confirmed` para la demanda A1.

## SCOPE

Servicios `plugins/ventas/cotizacion/backend/services/cotizacion.py:convert_cotizacion`, `plugins/ventas/backend/services/orders.py:transition`; routers `routers/cotizaciones.py`, `routers/orders.py`; migración opcional `plugins/ventas/migrations/00zz_channel_transport_v1.py` (si approver aprueba); frontend `plugins/ventas/frontend/pages/*Ventas*`, `pages/sales/*`, `frontend/api.ts`; cálculo tramo en `plugins/logistics/frontend/planning/utils/*` (lógica UI, sin backend jornadas); lectura `plugins/commerce/purchase/backend/services/dispatches.py|receipts.py` y `plugins/productos/backend/models.py:weight_kg`, `ProductAdr.net_weight_kg`.

## OUT OF SCOPE

Crear tablas `lg_*`; tocar `planning_reservations.py:activate`, `stock/*`, `sessions.py`, `load_plans confirm`, `route_control/*`, `vehicle-sessions/*`; copiar JS de `/Descargas/systutor-flujo-v6.html`; datos hardcodeados; refactors ajenos.

## CONTRACT

Pre: quote `CONFIRMED` con items con precio / pedido `DRAFT` válido. Post: cotización nunca genera demanda; `Formalizar` conserva original + `source_quote_id` navegable + idempotente (doble → 409); `CONFIRMED+PROPIO` emite evento consumible por A1; `EXTERNO` y conteos excluidos; tramo cuadra inicial/pico/retorno con pesos reales; proveedor puede traer llenos.

## INVARIANTS

```yaml
invariants:
  - Máquinas ventas MUST NOT cambiar (CONVERTED terminal, TRANSITIONS intactas).
  - Precios/cantidades comerciales MUST ser propiedad de Ventas.
  - Sin roles nuevos (canal es atributo, no rol).
  - Pesos ficticios MUST NOT existir en producción.
  - Ventas MUST NOT escribir lg_* directo (solo evento).
```

## VERIFICATION

* Doble `convert`/`formalize` → 409 sin duplicado (`uq tenant+source_quote`).
* `formalize` inválido → 422 con causa; válido → orden `CONFIRMED` navegable a quote.
* Pedido `PROPIO` visible en demanda (mock/contrato A1); `EXTERNO` ausente.
* Tramo mixto (20 llenos + 15 llenos + 10 vacíos recojo + 12 a proveedor) cuadra pico/retorno; `pytest ventas` + `tsc` verdes.

## ROLLBACK

Reversible. Revertir `VentasPage` a páginas previas; `downgrade 00zz` ejecutado en VERIFY si hubo migración (§9.1).

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/ventas/backend/services/cotizacion.py
    - plugins/ventas/backend/services/orders.py
    - plugins/ventas/backend/routers/cotizaciones.py
    - plugins/ventas/backend/routers/orders.py
    - plugins/ventas/migrations/00zz_channel_transport_v1.py
    - plugins/ventas/frontend/pages/**
    - plugins/ventas/frontend/api.ts
    - plugins/ventas/frontend/types.ts
    - plugins/logistics/frontend/planning/utils/*
  prohibited:
    - plugins/logistics/backend/models/**
    - plugins/logistics/migrations/**
    - plugins/logistics/backend/services/planning_reservations.py
    - plugins/logistics/backend/services/sessions.py
    - plugins/logistics/backend/services/load_plans.py
    - plugins/logistics/backend/services/route_control.py
    - plugins/stock/**
    - plugins/logistics/frontend/components/vehicle-sessions/**
```

## Blast Radius

```yaml
blast_radius:
  direct: [ventas UI, formalización, capacidad tramo UI]
  indirect: [demanda publicada vía evento]
  must_not_affect: [reservas existentes, jornadas runtime, stock]
```

## Composition

```yaml
composition:
  requires_aspecs: [A1-contrato-demand]
  must_compose_with: [A3-materializa]
  systemic_invariants: [ventas no escribe lg_* directo, idempotencia convert/formalize]
  composition_checks: [pedido A2 aparece en demanda A1 sin duplicar ni doble conteo]
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations: [plugins/ventas/backend/services/orders.py]
```

## Traceability

* Requirement: F345 comercial + capacidad (PRE-SPEC F000 §A2)
* owner: muse spark 1.3 contributor (A2 F345)
* approver: TBD
* Commit: pendiente en `add/f345-comercial` (`/tmp/opencode/systutor-f345-comercial`)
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
