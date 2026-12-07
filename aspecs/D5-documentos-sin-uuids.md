# A.SPEC D5 — Documentos A4 sin UUIDs crudos de producto ni metadatos

> `risk: normal` — Solo presentación documental: no cambia estados, stock ni eventos. El blast radius es amplio (ventas, compras, logística) por cantidad de builders, pero cada salida es HTML A4 ya emitido. `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

Los documentos operativos del módulo documental (D1–D4) imprimen identificadores internos cuando no existe número de negocio: la columna **Producto** muestra `item.product_id` (UUID completo) en POD, nota de despacho, acta de recepción de compra, ingreso a proveedor y nota de devolución; y los metadatos muestran UUIDs crudos de despacho, orden, recepción, devolución, reclamo, conteo, almacén y jornada. Un documento entregado a un cliente o proveedor no debe exponer claves internas. El approver lo detectó en el POD de la prueba E2E del 2026-12-07 (columna Producto con `6e8614f6-...`).

## WHAT

Todo documento A4 emitido por los builders listados en SCOPE pasa a mostrar **referencias humanas**:

1. **Producto** → `"<sku> — <nombre>"` resuelto por lote desde `prod_products` del tenant; si no existe → `"—"`. Nunca el UUID.
2. **Almacén** → `"<code> — <name>"` desde `lg_warehouses`; si no existe → `"—"`.
3. **Jornada / vehículo** → `"<vehicle_plate>"` desde `lg_vehicle_sessions` + `lg_vehicles`; si no se resuelve → referencia corta.
4. **Proveedor** → `Supplier.name` de `com_suppliers`; si no se resuelve → referencia corta.
5. **Referencias sin nombre de negocio** (despacho, orden, recepción, devolución, reclamo, conteo, jornada en acta) → referencia corta `#XXXXXXXX` (8 hex en mayúsculas del id, sin guiones) vía helper de kernel `document_reference(...)`. Nunca el UUID completo.

## SCOPE

- Kernel: `vendor/systutor-core/src/systutor/kernel/documents/service.py` (helper `document_reference`).
- Ventas: `plugins/ventas/backend/services/document_labels.py` (nuevo), `plugins/ventas/backend/services/dispatch_documents.py`, `plugins/ventas/backend/routers/dispatches.py`, `plugins/ventas/backend/routers/receipts.py`.
- Compras/comercio: `plugins/commerce/backend/services/document_labels.py` (nuevo), `plugins/commerce/backend/services/dispatch_documents.py`, `plugins/commerce/purchase/backend/routers/returns.py`, `plugins/commerce/purchase/backend/routers/claims.py`, `plugins/commerce/purchase/backend/routers/physical_counts.py`.
- Logística: `plugins/logistics/backend/services/reconciliation_document.py`, `plugins/logistics/backend/services/documents_ops.py` (solo el fallback de título).
- Tests: `plugins/logistics/backend/tests/test_documents_operational.py`, `plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py`, `plugins/commerce/purchase/backend/tests/test_dispatch_supplier_entry.py`.
- `ADD/aspecs/D5-documentos-sin-uuids.md` (esta A.SPEC).

## OUT OF SCOPE

- Migraciones o columnas nuevas.
- Frontend del índice documental (`apps/web/src/features/documents/**`) y visor PDF.
- Emisión de nuevos documentos o cambios de `template_code`, `entity_id`, `status` o versionado.
- Otros builders que ya resuelven nombres (manifiesto/ORDEN_SALIDA, actas de activos, stock).
- Cambiar reglas de negocio, stock, eventos o transiciones.

## CONTRACT

- **Pre:** existen documentos A4 emitidos por los builders de SCOPE cuyo HTML contiene UUIDs completos en Producto o metadatos.
- **Post:** para cualquier documento emitido por esos builders:
  - el HTML no contiene UUID completo de producto, almacén, proveedor, jornada, despacho, orden, recepción, devolución, reclamo ni conteo;
  - Producto muestra SKU y nombre; Almacén muestra código y nombre; Proveedor muestra nombre; Jornada muestra placa;
  - el resto usa referencia corta `#XXXXXXXX`;
  - el documento se registra exactamente igual (mismo `template_code`, `entity_id`, `status=ISSUED`, `sha256` recalculado sobre el nuevo HTML).
- **Verdad nueva:** un documento A4 de los flujos D2/D3/D4 es presentable a un tercero sin exponer claves internas.

## INVARIANTS

```yaml
invariants:
  - "Ningún HTML emitido por los builders de SCOPE contiene un UUID completo (36 chars con guiones)."
  - "La columna Producto muestra SKU — nombre del tenant; sin producto resoluble usa '—'."
  - "Almacén, proveedor y jornada se resuelven con nombres/placa del tenant."
  - "Se preservan template_code, entity_type, entity_id, status ISSUED y el registro en core_document_versions."
  - "No se modifica stock, estados de cilindros, eventos ni transacciones."
  - "Las resoluciones filtran por tenant; ids ajenos caen a '—' o referencia corta."
```

## VERIFICATION

```bash
LOGISTICS_TEST_DATABASE_URL="postgresql+psycopg://postgres:postgres@localhost:5432/systutor_f012_test" \
PYTHONPATH=vendor/systutor-core/src .venv/bin/python -m pytest \
  plugins/logistics/backend/tests/test_documents_operational.py \
  plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py \
  plugins/commerce/purchase/backend/tests/test_dispatch_supplier_entry.py \
  plugins/ventas/backend/tests/test_dispatch_customer_entry.py -q -p no:cacheprovider

.venv/bin/ruff check \
  vendor/systutor-core/src/systutor/kernel/documents/service.py \
  plugins/ventas/backend/services/document_labels.py \
  plugins/ventas/backend/services/dispatch_documents.py \
  plugins/ventas/backend/routers/dispatches.py \
  plugins/ventas/backend/routers/receipts.py \
  plugins/commerce/purchase/backend/services/document_labels.py \
  plugins/commerce/purchase/backend/services/dispatch_documents.py \
  plugins/commerce/purchase/backend/routers/returns.py \
  plugins/commerce/purchase/backend/routers/claims.py \
  plugins/commerce/purchase/backend/routers/physical_counts.py \
  plugins/logistics/backend/services/documents_ops.py \
  plugins/logistics/backend/services/reconciliation_document.py

# proof: no queda impresión directa de product_id/cylinder_id en documentos
! grep -rn "escape(\(item\|line\)\.product_id" plugins/ventas/backend plugins/commerce/backend plugins/commerce/purchase/backend
```

Tests obligatorios (se agregan asserts a los existentes):
1. POD cliente: contiene SKU — nombre, no contiene el id de producto.
2. Nota de despacho y acta de recepción: producto legible; despacho/almacén/jornada sin UUID.
3. Ingreso a proveedor: nombre del proveedor y producto legible.
4. Nota de devolución / reclamo / conteo: producto legible y referencias cortas.
5. Acta de conciliación: Jornada muestra placa, footer con referencia corta, sin UUID de sesión.

## ROLLBACK

`git revert` del commit. Sin migración ni estado persistente que compensar: los documentos ya emitidos conservan su HTML previo (inmutable por versión); los nuevos vuelven al formato anterior.

## Change Surface

```yaml
change_surface:
  allowed:
    - vendor/systutor-core/src/systutor/kernel/documents/service.py
    - plugins/ventas/backend/services/document_labels.py
    - plugins/ventas/backend/services/dispatch_documents.py
    - plugins/ventas/backend/routers/dispatches.py
    - plugins/ventas/backend/routers/receipts.py
    - plugins/commerce/backend/services/document_labels.py
    - plugins/commerce/backend/services/dispatch_documents.py
    - plugins/commerce/purchase/backend/routers/returns.py
    - plugins/commerce/purchase/backend/routers/claims.py
    - plugins/commerce/purchase/backend/routers/physical_counts.py
    - plugins/logistics/backend/services/reconciliation_document.py
    - plugins/logistics/backend/services/documents_ops.py
    - plugins/logistics/backend/tests/test_documents_operational.py
    - plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py
    - plugins/commerce/purchase/backend/tests/test_dispatch_supplier_entry.py
    - ADD/aspecs/D5-documentos-sin-uuids.md
  prohibited:
    - apps/api/migrations/
    - plugins/*/migrations/
    - apps/web/src/features/documents/**
    - plugins/ventas/backend/services/dispatches.py
    - plugins/commerce/purchase/backend/services/dispatches.py
    - plugins/logistics/backend/services/documents_assets.py
    - plugins/stock/backend/services/documents_stock.py
    - plugins/logistics/backend/services/session_waybills.py
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - HTML de POD, nota de despacho, acta de recepción de compra, ingreso a proveedor, nota de devolución, acta de reclamo, acta de conteo, acta de conciliación
  indirect:
    - índice documental (muestra título; sin cambio de contrato)
    - descarga PDF derivada del HTML
  must_not_affect:
    - stock e inventario
    - estados de cilindros y despachos
    - eventos y hechos de negocio
    - template_code/entity_id/versionado documental
    - aislamiento por tenant
```

## Composition

```yaml
composition:
  requires_aspecs: ["D1", "D2", "D3", "D4"]
  must_compose_with: []
  systemic_invariants:
    - "Todos los documentos de la capability documental presentan referencias humanas."
  composition_checks:
    - "Los tests de D2/D3/D4 siguen verdes y sus documentos no contienen UUIDs completos."
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations:
    - plugins/ventas/backend/services/document_labels.py
    - plugins/commerce/backend/services/document_labels.py
```

## Traceability

- Requirement: el approver advirtió UUIDs visibles en documentos, específicamente en productos (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: c300c40
- Deployment: no aplica (dev local)
- Evidencia: 32 tests verdes en `systutor_f012_test`; ruff verde en archivos tocados; grep sin `escape(item.product_id)`.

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
