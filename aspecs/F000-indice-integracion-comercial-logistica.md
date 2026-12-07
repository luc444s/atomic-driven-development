# PRE-SPEC — Integración comercial y logística SYSTUTOR (documento amplio, no es A.SPEC)

> Este documento no es una A.SPEC. Es el índice amplio de todo lo que se integrará.
> Tras este documento solo se usará `ADD/ASPEC-TEMPLATE.md` + `ADD/task-tools/GENERATOR.md` para paralelizar.
> Base: `main@a40b491`. Prototipo UX: `/Descargas/systutor-flujo-v6.html` (datos ficticios, no copiar JS/pesos/rutas).
> Modo: planificación. Sin código, sin migraciones, sin commits de implementación en este paso.

## 1. Objetivo

Conectar operaciones comerciales (cotización → venta), operaciones con clientes/proveedores, planificación logística y Repartos, eliminando el registro duplicado y sin reconstruir Repartos.

Restricciones vigentes: no modificar Repartos ni su UI; no reconstruir runtime de jornadas (`sessions.py`, `load_plans.py:confirm_*`, `route_control/*`, `vehicle-sessions/*`); no modificar carga/salida/retorno/conciliación; sin roles nuevos (canal = atributo, no rol); sin duplicar entidades/servicios/endpoints/componentes; sin copiar JS del prototipo; respetar plugins, `systutor-core`, multi-tenant, permisos, auditoría, temas Nord Dark, modales, sin dependencias nuevas, sin refactors ajenos.

## 2. Estado actual verificado (código real, no docs)

* Ventas: `QuoteDraft DRAFT→CONFIRMED→CONVERTED` (`plugins/ventas/cotizacion/backend/services/cotizacion.py:139-185 convert_cotizacion`) crea `SalesOrder DRAFT` con `source_quote_id` + `uq tenant+source`. `SalesOrder DRAFT→CONFIRMED→PARTIAL/DISPATCHED→CLOSED/CANCELLED` (`plugins/ventas/backend/services/orders.py:10-18`). Termina aislada: nada publica a logistics.
* Despachos ventas: `SalesDispatch(session_id→lg_vehicle_sessions)` valida jornada operativa (`plugins/ventas/backend/services/dispatches.py:22-35`) pero sin `order_id` (`plugins/ventas/backend/models.py:98-129`). Desconectado del pedido.
* Logistics: `LogisticsOrder` (`models/operations.py:34`), `LogisticsPlanningReservation` (`models/planning.py`, estados `PLANNED/READY/IN_PROGRESS`), solape por intervalo + capacidad (`services/planning_reservations.py:283-345`), `lg_plan_preloads`, `lg_load_plans DRAFT→CONFIRMED + confirm_transfer_out/in`, `lg_vehicle_sessions DRAFT→…→CLOSED` + `rules.py:ensure_single_live_session`, rutas/stops/delivery-points + auto-ruta desde `crm_customer_addresses`, `quote_id` ya existe en reserva (mig `033`) sin uso sistemático.
* Stock: `stk_balance(quantity/reserved_quantity)`, `allocate_stock(with_for_update)`, `sale_out/transfer/adjust`, `uq_stk_ledger_idempotency`, `stock_bridge.py`. Planning solo muestra colores, no reserva.
* Commerce-compra: `ComPurchaseOrder DRAFT→ORDERED→PARTIAL/RECEIVED→CLOSED`, `ComDispatch PREPARADO→DESPACHADO→RETORNADO`, custodia derivada sin escribir `lg_*`. Triplica despacho/recepción con ventas/logistics.
* CRM/productos: `CrmCustomer/Address/CommercialAssignment`, `LogisticsZone/DeliveryPoint`, `Product.weight_kg + ProductAdr.net_weight_kg + ProductCost BASE`. Pesos reales disponibles.
* Core: `EventContract`, `kernel/events/service.py:emit_event→event_log+outbox`, `audit/service.py:record_audit`, permisos, tenant/branch scope. Eventos ventas/logistics declarados en `plugin.py` pero sin suscripción cruzada ventas→logistics.
* Frontend: `PlanningWorkspace + dialogs + detail-panel + vehicle-planned-load-panel`, `SessionLoadTab:Carga planificada`, `CreateJornadaDialog` (intocable), `Ventas: CotizacionesPage/OrdersPanel/Dispatches/Receipts`, modales + Nord Dark.

Clasificación 13 puntos: cotización (implementada funcional), pedido venta (implementada pero desconectada), despachos comerciales (parcial/desconectada, sin order_id), operaciones cliente/proveedor (implementadas pero dispersas en 3 dominios), movimientos físicos cilindros (funcional), demanda pendiente (parcial/desconectada), reservas planificación (funcional, reutilizar), vehículo/conductor/almacén (funcional), rutas/puntos (funcional), materialización en jornada (funcional vía `linked_session_id`, falta link reserva→load_plan), consumo Repartos (funcional lectura), reserva/transfiere/descuenta (mecanismos listos, punto de llamada sin definir), eventos/outbox/idempotencia (disponible, sin wiring ventas→demanda).

## 3. Flujos

Actual: `Cotizar→Formalizar→SalesOrder DRAFT→CONFIRMED (fin)` en paralelo a `lg_orders→preloads→reservations→sessions→load_plans→ruta→conciliación`. Sin puente.

Objetivo: `Cotización→(Formalizar)→SalesOrder→Confirmar(+transporte PROPIO)→demanda lg_orders` + `operación cliente/proveedor CONFIRMADA+PROPIO→demanda` + `directa→demanda` → `Demanda pendiente→selección→reserva BORRADOR→APROBADA (intervalo+capacidad+stock)` → `linked_session DRAFT + load_plan DRAFT` → Repartos existente ejecuta. Cotización nunca demanda. `EXTERNO`/conteos nunca demandan. Cancelar libera reserva. Parcial deja resto.

## 4. Diferencias prototipo vs real

`docs[]` unificado → 3 stores reales (agregador lectura, no tabla genérica nueva). Estados simples → máquinas estrictas reales. `trucks/products{60/45}` → pesos reales. Rutas estáticas → `zones/delivery-points/crm_addresses`. `approve()` crea reparto → `aprobar` vincula sesión existente, sin auto-jornada. Click día crea → precarga fecha + valida intervalo (no “1 viaje/día”). Sin tenant/auditoría → con tenant/auditoría/outbox.

Acción `Reparto directo` se renombra a `Nueva operación directa` (genera demanda, no jornada, no duplica botón Crear reparto).

## 5. Decisiones

D1 Sin `TransportDemand` nueva: ampliar `lg_orders/items` + tabla enlace `lg_reservation_demands`. D2 Dueños: Ventas precios/cantidades; Logistics asignaciones/rutas/planificación/ejecución; Stock existencia/reserva/movimiento; CRM contraparte/dirección. Sin circulares. D3 Canal (`Oficina/Asesor/Repartidor`) y `transport_mode (PROPIO/EXTERNO/DIRECTO_ALMACEN)` como atributos. D4 Reserva al aprobar, transferencia al confirmar carga, descuento al despachar/entregar. D5 Concurrencia con `FOR UPDATE` + TX corta + 409 reintentable; idempotencia por `Idempotency-Key→ledger uq + operation.idempotency_key + outbox correlation_id`. D6 Repartos intocable; si aparece bloqueo citar archivo/símbolo y pedir autorización. D7 UI: `Ventas` tabs Todos/Cotizaciones/Pedidos, `Planificación` tabs Demanda/Calendario/Planificaciones, todo modal.

## 6. Entidades y máquinas

Ampliar `lg_orders(source_module/source_type/source_id/counterparty/delivery_point/address/route/operation/transport/channel/priority)` + `uq(tenant,source)`; `lg_order_items(pending/reserved/attended/condition/weight_snapshot)`; nueva `lg_reservation_demands(reservation,order_item,qty_reserved,status)` + `uq(reservation,item)`. Opcional `ventas_orders(channel/transport/delivery)` con default histórico. Reutilizar sin esquema: reservas, rutas/stops, sesiones, load_plans, allocation/ledger/balance, crm/prod. Demanda: `PENDIENTE→PARC_PLANIF→PLANIFICADO→PARC_ATEND→ATENDIDO→CANCELADO`. Ventas/reserva/jornada sin cambio estructural. `Formalizar` puede ser `CONVERTED→CONFIRMED` atómico si valida todo (decisión approver).

## 7. Contratos, eventos, endpoints

`ventas.order.confirmed{order_id,tenant,customer,address,items,expected_date,transport,channel,correlation_id} → logistics demand upsert idempotente`; `commerce→logistics` igual con `source_module=commerce`; `logistics→stock: allocate(reservation)` al aprobar, `transfer/sale_out` al cargar/despachar (allocation→sale_out, nunca doble); `planning.reservation_activated{linked_session_id}` ya consumido por Repartos. Síncrono: validar→reservar→enlazar en una TX. Asíncrono: publicación demanda vía outbox + worker reintentable.

Reutilizar todos los routers existentes ventas/logistics/stock/crm/productos. Nuevos estrictos: `GET /logistics/demand` (agregador), `POST /planning-reservations/from-demand` (bulk TX), `POST /ventas/orders/{id}/formalize` (opcional), `POST /logistics/demand/direct`, worker `/internal/demand-sync` idempotente.

## 8. Frontend

`VentasPage` nueva (tabs, filtros estado/canal, búsqueda cliente/referencia, columna logística, 2 botones → modal compartido). `CotizacionesPage/OrdersPanel`: channel/transporte, link `quote↔order`, botón Formalizar. `PlanningWorkspace`: Demanda por defecto (checkbox/masiva/por ruta, filtros fecha/almacén/origen/tipo, resumen, `Planificar selección`), Calendario (reservas fecha/vehículo/estado, click día precarga, sin botones por celda), Planificaciones (tabla + modal detalle). Modal planificación: vehículo/almacén/conductor, inicio/fin con solape real, demanda precargada, parciales, orden paradas, consolidados, entregas/recojos por parada, capacidad por tramo, borrador/aprobar. Mantener Repartos en menú.

## 9. Carga/capacidad, migraciones, compatibilidad

Por tramo: inicial, entregas, recojos, carga por tramo, pico simultáneo, retorno esperado. Lleno vs vacío por condición; proveedor puede traer llenos. Migraciones kernel `plugins/*/migrations/*.py` con `upgrade/downgrade` ejecutado: `lg demand_source`, `lg reservation_demands`, opcional `ventas channel_transport`. Backfill idempotente `demand-sync`: solo `CONFIRMED/PARTIAL` con `pendiente>0`; ignora despachadas/cerradas; `ON CONFLICT DO NOTHING`; histórico sin borrar; contratos estables.

## 10. Pruebas E2E 01-16

01 cotizar→formalizar→confirmar→demanda→aprobar→carga vehículo. 02 pedido directo. 03 masiva multi-canal por ruta. 04 envío vacíos a proveedor propio. 05 recojo y tramo. 06 mixto ventas+cliente+proveedor. 07 externo excluido. 08 capacidad excedida rechazada. 09 solape vehículo rechazado. 10 parcial deja resto. 11 concurrencia una gana. 12 cancel libera. 13 replay sin duplicados. 14 aprobada materializable sin tocar Repartos. 15 regresión. 16 aislamiento tenant.

## 11. Riesgos y fases

Riesgos: doble demanda venta+operación (dedup por `source_link`), sobreasignación (FOR UPDATE), doble descuento (allocation→sale_out), pesos nulos (bloquear aprobar), triplicidad despachos (no unificar ahora), tocar Repartos (gate + A.SPEC separada).

Fases: F0  este índice. F1 demanda lectura. F2 enlace+from-demand+allocate. F3 ventas unificada+formalize+publicación. F4 operaciones+directa+externo. F5 capacidad tramo real+ADR. F6 materialización linked_session+load_plan DRAFT. F7 backfill+regresión+E2E. Archivos por fase según §21 del plan previo (logistics planning/reservations, ventas services/routers/frontend, commerce lectura, e2e/tests).

Criterios: `CONFIRMADO+PROPIO` visible <2s; resto excluido; masiva precarga; concurrente 409; aprobada en Carga planificada; `git diff Repartos` vacío; sin pesos ficticios; replay estable; E2E verdes; cross-tenant 403/vacío.

## 12. Paralelización n=3 (worktrees ya creados, mismo SHA a40b491)

* A1 F012 Demanda+reserva → `/tmp/opencode/systutor-f012-demanda` (`add/f012-demanda`). No toca `ventas/**`, `commerce/**`, `sessions.py`, `confirm_*`, `vehicle-sessions/*`.
* A2 F345 Comercial+operaciones+capacidad → `/tmp/opencode/systutor-f345-comercial` (`add/f345-comercial`). No crea tablas `lg_*`, no toca `activate`, `stock/*`, `sessions.py`, `vehicle-sessions/*`.
* A3 F67 Materialización+backfill+E2E → `/tmp/opencode/systutor-f67-materializacion` (`add/f67-materializacion`). Solo llama `activate`, lectura paneles, e2e/tests. Cero diff Repartos.

Orden: A1 contrato → A2 consume (mock hasta merge A1) → A3 integra. 1 A.SPEC = 1 commit en su `add/*`. Bloqueos approver: ampliar `lg_orders` vs tabla nueva; `formalize` auto-confirma; `SalesDispatch.order_id` sí/no; defaults históricos channel/transporte.

## 13. Resumen de las 4 A.SPECs (sin template, solo qué hará cada una)

* **F000 — Índice (este documento).** Estado: hecho. No implementa. Fija contratos, partición y gates. 1 commit docs.
* **A1 — F012 Demanda y reserva.** Amplía `lg_orders/items` + `lg_reservation_demands`; expone `GET /demand` y `POST from-demand` con `FOR UPDATE` + `allocate` al aprobar; tab Demanda pendiente. Worktree `systutor-f012-demanda`. No toca ventas/commerce/jornadas.
* **A2 — F345 Comercial y capacidad.** `VentasPage` unificada + modal compartido, `channel/transport_mode`, `formalize` y `directa`; publica `ventas.order.confirmed`; capacidad por tramo con pesos reales. Worktree `systutor-f345-comercial`. No crea tablas `lg_*`, no toca `activate`/stock/jornadas.
* **A3 — F67 Materialización y E2E.** Llama `activate → linked_session + load_plan DRAFT` visible en Carga planificada; `demand-sync` backfill idempotente; E2E 01-16 + regresión + aislamiento. Worktree `systutor-f67-materializacion`. Cero diff en Repartos.

Orden: A1 → A2 (mock hasta merge A1) → A3 integra. Cada una se redactará con `ASPEC-TEMPLATE.md` y se ejecutará solo con `GENERATOR.md`.
