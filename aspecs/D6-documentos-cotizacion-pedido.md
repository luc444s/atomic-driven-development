# A.SPEC D6 — Documento A4 de cotizaciones y pedidos con evidencia en UI

> `risk: normal` — Emisión documental nueva sobre entidades existentes; no cambia estados, stock ni eventos. Blast radius acotado a ventas (cotizaciones y pedidos). `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 1` (GENERATOR).

## WHY

Los diálogos "Acciones de pedido" y "Cotización …" muestran solo metadatos en pantalla; no existe documento que respalde la cotización ni el pedido en Trazabilidad documental ni dentro del propio diálogo. El approver pidió que ambas entidades "merezcan su documento" y que ese documento se muestre ahí como evidencia.

## WHAT

1. Cada **cotización** emite un documento A4 HTML (`module="ventas"`, `entity_type="venta_cotizacion"`, `template_code="COTIZACION"`, `status="ISSUED"`) al crearse y una **nueva versión** en cada cambio de estado (CONFIRMED, CONVERTED, CANCELLED).
2. Cada **pedido** emite un documento A4 HTML (`module="ventas"`, `entity_type="venta_pedido"`, `template_code="PEDIDO_VENTA"`, `status="ISSUED"`) al crearse y una **nueva versión** en cada transición (CONFIRMED, DISPATCHED, CANCELLED, CLOSED) y al editarse en DRAFT.
3. Título: `Cotización {quote_number o #XXXXXXXX}` / `Pedido #XXXXXXXX`, usando `document_reference` del kernel.
4. Contenido del A4: encabezado con título; metadatos Cliente, Fecha, Estado, Entrega/Validez, Moneda y Vendedor (cotización); tabla de líneas con **Producto = `SKU — nombre`** (resuelto por lote desde `prod_products`), Cantidad, Precio unitario y Total; fila de **Total**; Notas/Condiciones; footer estándar de SYSTUTOR. Sin UUIDs completos visibles.
5. Los endpoints de listado/detalle/creación/transición de cotizaciones y pedidos devuelven `document` con `{id, title, template_code, version_number, sha256}` de la **última versión ISSUED**.
6. Los diálogos de `SalesOrdersPage` y `CotizacionesPage` muestran un bloque de evidencia documental (título, `template · vN · ISSUED`, SHA-256) con botón **"Ver documento"** que abre el HTML en un `Dialog` con `iframe srcDoc`, más botón Cerrar.
7. La emisión ocurre en la misma transacción que la creación/transición: si falla, no queda estado sin documento.

## SCOPE

- `ADD/aspecs/D6-documentos-cotizacion-pedido.md` (esta A.SPEC).
- Backend nuevo: `plugins/ventas/backend/services/document_evidence.py`.
- Backend ventas: `plugins/ventas/backend/services/orders.py`, `plugins/ventas/backend/routers/orders.py`, `plugins/ventas/backend/schemas/orders.py`.
- Backend cotización: `plugins/ventas/cotizacion/backend/services/cotizacion.py`, `plugins/ventas/cotizacion/backend/routers/cotizaciones.py`.
- Frontend ventas: `plugins/ventas/frontend/types.ts`, `plugins/ventas/frontend/pages/SalesOrdersPage.tsx`, `plugins/ventas/frontend/pages/CotizacionesPage.tsx`, `plugins/ventas/frontend/components/DocumentEvidence.tsx` (nuevo).
- Frontend cotización: `plugins/ventas/cotizacion/frontend/types.ts`.
- Tests nuevo: `plugins/ventas/backend/tests/test_order_quote_documents.py`.

## OUT OF SCOPE

- Migraciones o columnas nuevas.
- Cambiar reglas de estados, precios, stock, eventos o flujos de despacho.
- Documentos de otras entidades (salidas, ingresos, compras, logística).
- Modificar `apps/web/src/features/documents/**` o el visor global de documentos.
- PDF firmado, envío por correo/WhatsApp.

## CONTRACT

- **Pre:** existen cotizaciones y pedidos sin documento asociado; la UI no ofrece evidencia.
- **Post:**
  - crear/transicionar cotización o pedido produce una versión documental ISSUED con el estado vigente y las líneas legibles;
  - `GET /api/v1/plugins/ventas/orders` y `GET /api/v1/plugins/ventas/cotizaciones` incluyen `document` por fila;
  - los diálogos muestran el bloque de evidencia y permiten abrir el HTML;
  - reintentar una transición inválida no emite documento (falla antes);
  - la emisión fallida revierte la creación/transición (misma transacción).
- **Verdad nueva:** cotización y pedido son presentables como documento verificable (versión + SHA-256) dentro de su propio diálogo y en Trazabilidad documental.

## INVARIANTS

```yaml
invariants:
  - "No se alteran estados, precios, stock, eventos ni transiciones existentes."
  - "Cada emisión crea una versión nueva; nunca sobrescribe versiones previas."
  - "El documento muestra Producto como 'SKU — nombre'; jamás el UUID del producto."
  - "document.template_code es COTIZACION para cotizaciones y PEDIDO_VENTA para pedidos."
  - "entity_type es venta_cotizacion / venta_pedido y entity_id es el id de la entidad."
  - "Los endpoints previos conservan sus rutas y campos; document es adicional."
  - "Aislamiento por tenant en documentos y resoluciones de producto."
```

## VERIFICATION

```bash
LOGISTICS_TEST_DATABASE_URL="postgresql+psycopg://postgres:postgres@localhost:5432/systutor_f012_test" \
PYTHONPATH=vendor/systutor-core/src .venv/bin/python -m pytest \
  plugins/ventas/backend/tests/test_order_quote_documents.py -q -p no:cacheprovider

.venv/bin/ruff check \
  plugins/ventas/backend/services/document_evidence.py \
  plugins/ventas/backend/services/orders.py \
  plugins/ventas/backend/routers/orders.py \
  plugins/ventas/backend/schemas/orders.py \
  plugins/ventas/cotizacion/backend/services/cotizacion.py \
  plugins/ventas/cotizacion/backend/routers/cotizaciones.py \
  plugins/ventas/backend/tests/test_order_quote_documents.py

corepack pnpm --filter @systutor/web exec tsc --noEmit
# PASS si no hay errores nuevos en los archivos frontend de SCOPE; errores
# preexistentes fuera de esos archivos se reportan y no bloquean.
```

Tests obligatorios del archivo nuevo:
1. `emit_quote_document` crea ISSUED `COTIZACION` con `SKU — nombre`, total y número de cotización; sin UUID de producto.
2. `emit_order_document` crea ISSUED `PEDIDO_VENTA` con cliente, líneas y total; sin UUID de producto.
3. una segunda emisión tras cambio de estado crea `version_number=2` y refleja el nuevo estado.
4. `create_order` (servicio) deja documento asociado en la misma transacción.

## ROLLBACK

`git revert`. Sin migración. Los documentos ya emitidos permanecen versionados; los nuevos dejan de generarse y la UI oculta el bloque cuando `document` es null.

## Change Surface

```yaml
change_surface:
  allowed:
    - ADD/aspecs/D6-documentos-cotizacion-pedido.md
    - plugins/ventas/backend/services/document_evidence.py
    - plugins/ventas/backend/services/orders.py
    - plugins/ventas/backend/routers/orders.py
    - plugins/ventas/backend/schemas/orders.py
    - plugins/ventas/cotizacion/backend/services/cotizacion.py
    - plugins/ventas/cotizacion/backend/routers/cotizaciones.py
    - plugins/ventas/backend/tests/test_order_quote_documents.py
    - plugins/ventas/frontend/types.ts
    - plugins/ventas/frontend/pages/SalesOrdersPage.tsx
    - plugins/ventas/frontend/pages/CotizacionesPage.tsx
    - plugins/ventas/frontend/components/DocumentEvidence.tsx
    - plugins/ventas/cotizacion/frontend/types.ts
  prohibited:
    - apps/api/migrations/
    - plugins/*/migrations/
    - apps/web/src/features/documents/**
    - vendor/systutor-core/**
    - plugins/logistics/**
    - plugins/stock/**
    - plugins/commerce/**
    - plugins/ventas/backend/services/dispatch_documents.py
    - plugins/ventas/backend/services/document_labels.py
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - emisión documental de cotizaciones y pedidos
    - respuestas JSON de pedidos y cotizaciones (campo document)
    - diálogos de pedidos y cotizaciones
  indirect:
    - índice documental (nuevas filas)
    - conteo de documentos por tenant
  must_not_affect:
    - estados y reglas de negocio de pedidos/cotizaciones
    - stock, cilindros y eventos
    - flujos de despacho e ingreso
    - contratos existentes sin el campo document
    - aislamiento por tenant
```

## Composition

```yaml
composition:
  requires_aspecs: ["D1"]
  must_compose_with: []
  systemic_invariants:
    - "Los documentos nuevos usan el mismo índice A4/HTML/sha256 y versionado del kernel."
  composition_checks:
    - "Cotización y pedido abren su HTML desde el diálogo y aparecen en Documentos con su SHA."
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations:
    - plugins/ventas/backend/services/document_evidence.py
    - plugins/ventas/frontend/components/DocumentEvidence.tsx
```

## Traceability

- Requirement: el approver pidió documento y evidencia documental para cotizaciones y pedidos (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: 8af1558
- Deployment: backend :8000 relanzado con el código; UI verificada en capturas.
- Evidencia: /tmp/opencode/d6-cotizacion.png, /tmp/opencode/d6-pedido.png, /tmp/opencode/d6-pedido-documento.png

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
