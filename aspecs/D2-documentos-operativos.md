# A.SPEC D2 — Documentos operativos de reparto y comercial (F1+F2)

> `risk: high` — Hooks documentales en cierres de jornada, operaciones de ruta, ventas y comercio; escriben en el índice documental dentro de transacciones de negocio. `approver:` Lucas (humano).
> `mode: extreme-poverty` — `toolcalls: 0` (implementación y verificación en el hilo principal).
> `parallel_with: D3` — superficies disjuntas; base compartida D1 en solo lectura.

## WHY

El índice documental (D1) ya guarda el acta de conciliación, pero el resto del ciclo operativo sigue sin evidencia documental: salidas, entregas, recogidas, retornos, despachos, recepciones, devoluciones, reclamos y conteos. El approver pidió unir F1 (núcleo logístico) y F2 (comercial/compras) en un solo corte documental.

## WHAT

Cada hecho de F1+F2 genera un documento HTML A4 en el índice D1 y su acción devuelve `document` para que la UI muestre el toast "Documento X guardado". No hay firma ni aprobación.

Documentos y disparadores:

1. **Orden de salida / manifiesto de carga** — al pasar la jornada a `OUTBOUND` (`POST /vehicle-sessions/{id}/depart`): vehículo, conductor, ruta, almacén origen, carga confirmada y cilindros asignados.
2. **Comprobante de entrega (POD)** — al confirmar una operación de entrega en ruta (`route-operations` / `route-stop-results`): cliente, dirección, productos, cantidades y cilindros entregados.
3. **Comprobante de recogida (POR)** — al confirmar una recogida en ruta: cliente, envases recogidos y estado.
4. **Acta de recepción de retorno** — al ejecutar `unload` de la jornada: stock y cilindros que vuelven al almacén origen.
5. **Nota de despacho** — al confirmar un despacho de ventas (`/ventas/dispatches/{id}/confirm`).
6. **Acta de recepción de compra** — al confirmar una recepción (`/ventas/receipts/{id}/confirm`).
7. **Nota de devolución** — al registrar/confirmar una devolución de comercio (`/commerce/returns`).
8. **Acta de reclamo** — al registrar un reclamo de comercio (`/commerce/claims`).
9. **Acta de conteo físico** — al cerrar un conteo físico (`/commerce/physical-counts`).
10. **Reporte de incidencia de ruta** — al registrar una incidencia (`route-incidents`).

Convenciones: `module` = `logistics` | `ventas` | `commerce`; `entity_type` = `vehicle_session` | `route_operation` | `sales_dispatch` | `sales_receipt` | `commerce_return` | `commerce_claim` | `physical_count` | `route_incident`; `template_code` = `ORDEN_SALIDA`, `POD`, `POR`, `ACTA_RECEPCION`, `NOTA_DESPACHO`, `ACTA_RECEPCION_COMPRA`, `NOTA_DEVOLUCION`, `ACTA_RECLAMO`, `ACTA_CONTEO`, `REPORTE_INCIDENCIA`; `status=ISSUED`.

## SCOPE

- `plugins/logistics/backend/services/documents_ops.py` (nuevo: constructores HTML de manifiesto, POD, POR, recepción, incidencia).
- `plugins/logistics/backend/routers/sessions.py` (`depart`, `unload`).
- `plugins/logistics/backend/routers/route_operations.py` (entrega, recogida, incidencia).
- `plugins/ventas/backend/routers/dispatches.py` y `receipts.py` (confirmaciones).
- `plugins/commerce/backend/routers/returns.py`, `claims.py`, `physical_counts.py` (creación/cierre).
- Clientes API frontend de esas acciones + toasts en sus páginas.
- Tests backend por documento y regresión de los flujos tocados.
- `ADD/aspecs/D2-documentos-operativos.md` (esta A.SPEC).

## OUT OF SCOPE

- D3 (cilindros, calidad, stock, ajustes/transferencias).
- Firmas, aprobaciones, PDF con plantillas externas (D1 ya entrega PDF A4 desde HTML).
- Nuevos estados, columnas o migraciones: se usa el índice D1.
- Cambiar reglas de negocio de las acciones: solo se agrega el documento y el campo `document` en la respuesta.
- Cierre de caja y liquidación de jornada (no existen endpoints).

## CONTRACT

- **Pre:** las acciones listadas no generan documento; sus respuestas no incluyen `document`.
- **Post:**
  - Cada acción listada crea exactamente un documento `ISSUED` con el `template_code` indicado y su HTML A4, dentro de la misma transacción de la acción.
  - Si la generación falla, la acción se revierte (no queda hecho sin documento).
  - La respuesta HTTP de cada acción incluye `document {id,title,template_code,version_number,sha256}`.
  - El documento es consultable en `GET /core/documents?entity_type=...&entity_id=...` y descargable en PDF A4.
  - La UI muestra el toast "Documento X guardado" solo cuando la respuesta trae documento.
  - **Verdad nueva:** todo hecho operativo F1/F2 deja evidencia HTML inmutable en el índice documental.
- Depende de D1: índice, render HTML/PDF, preview y toast helper. D1 es solo lectura para D2.

## INVARIANTS

```yaml
invariants:
  - "Las transiciones y reglas de negocio existentes no cambian: mismas validaciones, estados y movimientos de stock/cilindros."
  - "Cada acción genera como máximo un documento por llamada (idempotencia de la acción se mantiene)."
  - "El documento se crea en la misma transacción: rollback de la acción revierte la fila y el archivo."
  - "No se agregan permisos nuevos: se usan los permisos de cada acción y core.documents.read/manage para consultar."
  - "El índice y la descarga siguen aislados por tenant."
  - "D1 (acta de conciliación) sigue generándose una sola vez al cerrar."
```

## VERIFICATION

```bash
# 1. Documentos nuevos (servicios)
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_documents_operational.py -q
.venv/bin/python -m pytest plugins/ventas/backend/tests -q -k "document"
.venv/bin/python -m pytest plugins/commerce/backend/tests -q -k "document"

# 2. Regresión de flujos tocados
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py \
  plugins/logistics/backend/tests/test_e2e_inbound_outbound_blackbox.py \
  plugins/ventas/backend/tests/test_dispatches.py -q

# 3. Tipado frontend
corepack pnpm --filter @systutor/web exec tsc --noEmit
```

## ROLLBACK

`git revert` del commit. Sin migración. Los documentos generados quedan en el índice (inocuos); el rollback vuelve a no generarlos y a devolver respuestas sin `document`. No hay replay de stock.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/logistics/backend/services/documents_ops.py
    - plugins/logistics/backend/routers/sessions.py
    - plugins/logistics/backend/routers/route_operations.py
    - plugins/logistics/backend/tests/test_documents_operational.py
    - plugins/ventas/backend/routers/dispatches.py
    - plugins/ventas/backend/routers/receipts.py
    - plugins/ventas/frontend/api/*.ts
    - plugins/ventas/frontend/pages/*.tsx
    - plugins/commerce/backend/routers/returns.py
    - plugins/commerce/backend/routers/claims.py
    - plugins/commerce/backend/routers/physical_counts.py
    - plugins/commerce/purchase/frontend/**
    - plugins/logistics/frontend/api/*.ts
    - plugins/logistics/frontend/pages/VehicleSessionDetailPage.tsx
    - plugins/logistics/frontend/components/vehicle-sessions/useSessionRouteTabController.ts
    - ADD/aspecs/D2-documentos-operativos.md
  prohibited:
    - vendor/systutor-core/**
    - apps/web/src/features/documents/**
    - plugins/logistics/backend/services/reconciliation_document.py
    - plugins/logistics/backend/services/load_plans.py
    - apps/api/migrations/
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - respuestas de actions de reparto/ventas/comercio (campo document)
    - índice documental (nuevas filas y archivos)
  indirect:
    - UI de reparto, ventas y comercio (toasts)
  must_not_affect:
    - reglas de transición y stock/cilindros de las acciones tocadas
    - acta de conciliación D1
    - aislamiento por tenant
    - build/tsc
```

## Composition

```yaml
composition:
  requires_aspecs: ["D1"]
  must_compose_with: []
  systemic_invariants:
    - "Todo documento D2 usa la misma base A4/HTML/sha256 del índice D1."
    - "D1 y D2 pueden convivir en la misma jornada (acta + manifiesto + POD)."
  composition_checks:
    - "Una jornada completa genera manifiesto, POD/POR (si aplica), acta de recepción y acta de conciliación, cada uno con su hash y sin duplicados."
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations:
    - plugins/logistics/backend/services/documents_ops.py
```

## Traceability

- Requirement: documentomaxxing — unir F1+F2 en un corte documental paralelizable (decisión del approver, 2026-12-07).
- owner: agente OpenCode (SubQ Savant)
- approver: Lucas
- Commit: pendiente
- Deployment: no aplica (dev local)

## Definition of Done

- [ ] Objective satisfied
- [ ] Scope respected
- [ ] Contract satisfied
- [ ] Independent falsable truth exists now
- [ ] Invariants preserved
- [ ] Verification passed
- [ ] Rollback / compensation is honest
- [ ] Composition checks passed when applicable
- [ ] No unrelated changes
- [ ] Structural constraints respected
- [ ] Traceability established
