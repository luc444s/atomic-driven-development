# A.SPEC D1 — Índice documental mínimo con acta de conciliación en HTML

> `risk: high` — Activa y extiende el kernel de documentos (`core_document_versions`) y escribe un documento dentro del cierre de jornada (flujo de stock/cilindros). `approver:` Lucas (humano).
> `mode: extreme-poverty` — `toolcalls: 0` (implementación y verificación en el hilo principal).

## WHY

El índice documental ya existe en el kernel (`systutor.kernel.documents` y `core_document_versions`) pero en este entorno no está provisionado, solo renderiza PDF de texto plano, no tiene listado global y ningún flujo del sistema lo alimenta. No hay una superficie donde consultar "qué documentos generó el sistema" ni un primer documento real que valide el índice.

## WHAT

Se activa el índice documental mínimo y se conecta un primer hecho documentable: **el cierre de jornada genera un Acta de conciliación en HTML**, visible en un listado global de documentos, sin aprobación de terceros: solo se guarda y la UI muestra un toast "Documento X guardado".

Concretamente:

1. El servicio de documentos del kernel gana `render_document_html` (guarda `.html`, `sha256`, versionado por entidad) y `list_document_versions` (índice global por tenant con filtros y paginación).
2. `POST /api/v1/core/documents/render` acepta `format: "pdf" | "html"` (default `pdf`, comportamiento actual intacto).
3. `GET /api/v1/core/documents` devuelve el índice paginado (módulo, tipo de entidad, entidad, texto).
4. `GET /api/v1/core/documents/{id}/download` sirve `text/html` cuando el archivo es `.html`; sigue sirviendo `application/pdf` para PDF.
   `GET /api/v1/core/documents/{id}/pdf` convierte el HTML guardado a PDF A4 (Chrome headless) y lo entrega como descarga.
5. `close_vehicle_session` (ruta) genera exactamente un documento `module=logistics`, `entity_type=vehicle_session`, `entity_id=<session>`, `template_code=ACTA_CONCILIACION`, `status=ISSUED`, con el conteo esperado/contado/diferencia, vehículo, conductor, almacén y fechas, y lo confirma en la misma transacción del cierre.
6. La respuesta de `POST /vehicle-sessions/{id}/close` incluye `document {id,title,template_code,version_number,sha256}`.
7. La UI de jornada muestra `toast.success("Documento <título> guardado")` al cerrar.
8. Nueva página "Documentos" (permiso `core.documents.read`) que lista el índice, previsualiza el HTML en un diálogo y descarga el PDF A4.

## SCOPE

- `vendor/systutor-core/src/systutor/kernel/documents/service.py` (render HTML + listado + helper de media type).
- `vendor/systutor-core/src/systutor/api/v1/core/documents.py` (listado, `format`, media type de descarga).
- `vendor/systutor-core/src/systutor/api/v1/core/schemas.py` (request `format`/`html`, página de documentos).
- `plugins/logistics/backend/services/reconciliation_document.py` (nuevo: constructor HTML del acta).
- `plugins/logistics/backend/routers/reconciliation.py` (generar documento en el cierre y devolverlo).
- `plugins/logistics/frontend/api/reconciliation.ts` (tipo de respuesta del cierre).
- `plugins/logistics/frontend/pages/VehicleSessionDetailPage.tsx` (toast).
- `apps/web/src/features/documents/api.ts` y `DocumentsPage.tsx` (nuevo índice UI).
- `apps/web/src/app/router.tsx` y `apps/web/src/features/shell/navigation.ts` (ruta y entrada "Documentos").
- `plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py` (test del acta).
- `ADD/aspecs/D1-indice-documental-minimo.md` (esta A.SPEC).
- Provisión del entorno local: crear `core_document_versions` en la DB de desarrollo (la migración Alembic `20260708_0008` ya existe; la DB local está estampada en `20260910_0016` sin la tabla).

## OUT OF SCOPE

- Firmas, aprobación de terceros o workflow de estados distinto de `ISSUED`.
- Generadores para el resto del catálogo (orden de salida, POD/POR, compras, conteos, retimbrado, etc.): vendrán en A.SPECs posteriores usando este mismo índice.
- Plantillas PDF externas (se usa el HTML guardado + Chrome headless), almacenamiento externo (S3), QR de verificación y folios correlativos por serie.
- Cambios de esquema/migraciones nuevas.
- Tocar la generación PDF existente de contratos.

## CONTRACT

- **Pre:** un cierre de jornada no deja artefacto documental; `core_document_versions` no tiene HTML ni listado global en este entorno.
- **Post:**
  - `render_document_html` crea una versión nueva (version_number+1) con archivo `.html`, `sha256` correcto y `status` indicado.
  - `GET /core/documents` devuelve solo documentos del tenant actual, filtrables por `module`, `entity_type`, `entity_id` y `q`, con `total`, `page`, `per_page`.
  - Cerrar una jornada con conciliación `MATCHED` crea exactamente una fila `ACTA_CONCILIACION` con las líneas del conteo en su HTML; la respuesta del cierre incluye su resumen.
  - El toast aparece solo cuando la respuesta trae documento.
  - La página "Documentos" lista el índice y muestra el HTML del documento seleccionado.
  - **Verdad nueva:** el sistema conserva un acta HTML inmutable (hash) del conteo con el que se cerró una jornada, consultable desde un índice global.
- La generación documental ocurre dentro de la transacción del cierre: si falla la escritura, el cierre se revierte.

## INVARIANTS

```yaml
invariants:
  - "El render PDF existente (contratos) conserva su contrato: mismo endpoint, mismo archivo .pdf, mismo sha256 y misma descarga application/pdf."
  - "close_vehicle_session sigue exigiendo conciliación MATCHED sin discrepancias abiertas y sigue devolviendo stock/cilindros igual que antes."
  - "La descarga y el listado respetan tenant: un documento de otro tenant no se lista ni se descarga."
  - "No se crea ninguna firma ni sesión de firma; el documento queda en ISSUED y no requiere aprobación."
  - "El listado global está paginado y no expone archivos ni rutas internas."
  - "La generación del acta no altera el conteo ni el estado de la jornada ya cerrada."
```

## VERIFICATION

```bash
# 1. Servicio: HTML + listado (unit)
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py -q

# 2. Regresión PDF de contratos (kernel documents)
.venv/bin/python -m pytest apps/api/tests/test_logistics_contract_signing.py -q

# 3. Regresión de cierre/carga
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_e2e_inbound_outbound_blackbox.py \
  plugins/logistics/backend/tests/test_outbound_sc_sp_carga.py -q

# 4. Tipado frontend
corepack pnpm --filter @systutor/web exec tsc --noEmit

# 5. Provisión local del índice (idempotente) + listado real + descarga PDF A4
curl -s -D- -o /tmp/acta.pdf -H "Authorization: Bearer <token>" localhost:8000/api/v1/core/documents/<id>/pdf | grep -i "content-type\|content-disposition"
PYTHONPATH=vendor/systutor-core/src .venv/bin/python -c "..."   # create CoreDocumentVersion table
curl -s -H "Authorization: Bearer <token>" localhost:8000/api/v1/core/documents
```

## ROLLBACK

`git revert` del commit. Sin migración nueva (se reutiliza `core_document_versions` y su migración existente). Los documentos generados son archivos + filas; se pueden conservar (inocuos) o borrar por `entity_type/entity_id`. El cierre vuelve a no generar documento; no hay replay de stock.

## Change Surface

```yaml
change_surface:
  allowed:
    - vendor/systutor-core/src/systutor/kernel/documents/service.py
    - vendor/systutor-core/src/systutor/api/v1/core/documents.py
    - vendor/systutor-core/src/systutor/api/v1/core/schemas.py
    - plugins/logistics/backend/services/reconciliation_document.py
    - plugins/logistics/backend/routers/reconciliation.py
    - plugins/logistics/backend/tests/test_reconciliation_in_vehicle.py
    - plugins/logistics/frontend/api/reconciliation.ts
    - plugins/logistics/frontend/pages/VehicleSessionDetailPage.tsx
    - apps/web/src/features/documents/api.ts
    - apps/web/src/features/documents/DocumentsPage.tsx
    - apps/web/src/app/router.tsx
    - apps/web/src/features/shell/navigation.ts
    - ADD/aspecs/D1-indice-documental-minimo.md
  prohibited:
    - apps/api/migrations/
    - plugins/logistics/backend/models.py
    - plugins/logistics/backend/services/reconciliation.py
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - kernel documents (render/list/download)
    - cierre de jornada (respuesta + transacción)
    - sidebar/rutas del shell
  indirect:
    - contratos de cilindro (render PDF)
    - UI de jornada (toast)
  must_not_affect:
    - generación PDF de contratos
    - cierre de jornada (stock/cilindros/conciliación)
    - aislamiento por tenant
    - build/tsc del frontend
```

## Composition

```yaml
composition:
  requires_aspecs: ["A6"]
  must_compose_with: []
  systemic_invariants:
    - "El acta se genera sobre el conteo ya validado por A6 (MATCHED) y no modifica el retorno físico."
  composition_checks:
    - "Cerrar una jornada con conteo MATCHED crea exactamente un acta y deja stock móvil en 0 y cilindros en origen."
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations:
    - plugins/logistics/backend/services/reconciliation_document.py
    - apps/web/src/features/documents/
```

## Traceability

- Requirement: documentomaxxing — índice mínimo de documentos con HTML y primer documento real (decisión del approver, 2026-12-07).
- owner: agente OpenCode (SubQ Savant)
- approver: Lucas
- Commit: 1424807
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
