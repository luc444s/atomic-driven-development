# A.SPEC D3 — Documentos de activos, calidad y stock (F3+F4)

> `risk: high` — Hooks documentales en operaciones de cilindros y stock (activos regulados, ajustes y transferencias). `approver:` Lucas (humano).
> `mode: extreme-poverty` — `toolcalls: 0` (implementación y verificación en el hilo principal).
> `parallel_with: D2` — superficies disjuntas; base compartida D1 en solo lectura.

## WHY

El índice documental (D1) ya guarda el acta de conciliación, pero la vida del activo (llenado, vaciado, servicios, baja) y los movimientos manuales de stock (transferencias y ajustes) no dejan evidencia documental. El approver pidió unir F3 (activos/calidad) y F4 (stock/finanzas) en un solo corte.

## WHAT

Cada hecho de F3+F4 genera un documento HTML A4 en el índice D1 y su acción devuelve `document` para el toast "Documento X guardado". Sin firma ni aprobación.

Documentos y disparadores:

1. **Certificado de llenado** — al ejecutar `POST /cylinders/{id}/fill`: serial, producto, kg, operador, fecha, almacén.
2. **Acta de vaciado** — al ejecutar `POST /cylinders/{id}/vacate`: serial, producto y remanente.
3. **Certificado de servicio** — al registrar/completar un servicio o retimbrado (`cylinders/{id}/services`, retimbrados): tipo, fecha, vencimiento y técnico.
4. **Acta de baja / desincorporación** — al transicionar el cilindro a un estado final (`cylinders/{id}/transition`): motivo y estado previo.
5. **Comprobante de transferencia de stock** — al confirmar `POST /stock/transfer`: origen, destino, producto y cantidad.
6. **Acta de ajuste de inventario** — al confirmar `POST /stock/adjust`: producto, cantidad, motivo, saldo resultante.

Convenciones: `module` = `logistics` | `stock`; `entity_type` = `cylinder` | `stock_operation`; `template_code` = `CERTIFICADO_LLENADO`, `ACTA_VACIADO`, `CERTIFICADO_SERVICIO`, `ACTA_BAJA`, `COMPROBANTE_TRANSFERENCIA`, `ACTA_AJUSTE`; `status=ISSUED`.

## SCOPE

- `plugins/logistics/backend/services/documents_assets.py` (nuevo: constructores HTML de llenado, vaciado, servicio, baja).
- `plugins/logistics/backend/routers/cylinders.py` (fill, vacate, services, transition a estado final).
- `plugins/stock/backend/services/documents_stock.py` (nuevo: constructores HTML de transferencia y ajuste).
- `plugins/stock/backend/router.py` (transfer, adjust).
- Clientes API frontend de esas acciones + toasts en las páginas de activos y stock.
- Tests backend por documento y regresión de los flujos tocados.
- `ADD/aspecs/D3-documentos-activos-stock.md` (esta A.SPEC).

## OUT OF SCOPE

- D2 (reparto, ventas, comercio, rutas).
- Firmas/aprobaciones y plantillas PDF externas (D1 ya entrega PDF A4 desde HTML).
- Nuevos estados, columnas o migraciones: se usa el índice D1.
- Cambiar reglas de transición, cantidades o saldos: solo se agrega el documento y `document` en la respuesta.
- Liquidación de jornada y cierre de caja (no existen endpoints).
- Hoja de vida completa del cilindro como documento (queda como consulta de trazabilidad).

## CONTRACT

- **Pre:** las acciones listadas no generan documento; sus respuestas no incluyen `document`.
- **Post:**
  - Cada acción listada crea exactamente un documento `ISSUED` con su `template_code` y HTML A4, dentro de la misma transacción de la acción.
  - Si la generación falla, la acción se revierte (no queda movimiento sin documento).
  - La respuesta HTTP incluye `document {id,title,template_code,version_number,sha256}`.
  - El documento es consultable por entidad y descargable en PDF A4.
  - La UI muestra el toast "Documento X guardado" solo cuando la respuesta trae documento.
  - **Verdad nueva:** todo hecho de activo/calidad/stock deja evidencia HTML inmutable en el índice documental.
- Depende de D1: índice, render HTML/PDF, preview y toast helper. D1 es solo lectura para D3.

## INVARIANTS

```yaml
invariants:
  - "Las transiciones de estado del cilindro y los saldos de stock no cambian (mismas validaciones y resultados)."
  - "Cada acción genera como máximo un documento por llamada; reintentos idempotentes no duplican documentos."
  - "El documento se crea en la misma transacción: rollback de la acción revierte la fila y el archivo."
  - "No se agregan permisos nuevos: se usan los permisos de cada acción y core.documents.read/manage para consultar."
  - "El índice y la descarga siguen aislados por tenant."
  - "D1 (acta de conciliación) y D2 (documentos operativos) no se alteran."
```

## VERIFICATION

```bash
# 1. Documentos nuevos (servicios)
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_documents_assets.py -q
.venv/bin/python -m pytest plugins/stock/backend/tests -q -k "document"

# 2. Regresión de flujos tocados
.venv/bin/python -m pytest plugins/logistics/backend/tests/test_cylinder_fill.py \
  plugins/logistics/backend/tests/test_cylinder_services.py \
  plugins/stock/backend/tests/test_operations.py -q

# 3. Tipado frontend
corepack pnpm --filter @systutor/web exec tsc --noEmit
```

## ROLLBACK

`git revert` del commit. Sin migración. Los documentos generados quedan en el índice (inocuos); el rollback vuelve a no generarlos y a devolver respuestas sin `document`. No hay replay de stock ni de estados de cilindro.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/logistics/backend/services/documents_assets.py
    - plugins/logistics/backend/routers/cylinders.py
    - plugins/logistics/backend/tests/test_documents_assets.py
    - plugins/stock/backend/services/documents_stock.py
    - plugins/stock/backend/router.py
    - plugins/stock/backend/tests/test_documents_stock.py
    - plugins/logistics/frontend/api/cylinders.ts
    - plugins/logistics/frontend/pages/CylindersPage.tsx
    - plugins/stock/frontend/**
    - ADD/aspecs/D3-documentos-activos-stock.md
  prohibited:
    - vendor/systutor-core/**
    - apps/web/src/features/documents/**
    - plugins/logistics/backend/services/reconciliation_document.py
    - plugins/ventas/**
    - plugins/commerce/**
    - apps/api/migrations/
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - respuestas de acciones de cilindros y stock (campo document)
    - índice documental (nuevas filas y archivos)
  indirect:
    - UI de activos y stock (toasts)
  must_not_affect:
    - transiciones y saldos de stock
    - documentos D1 y D2
    - aislamiento por tenant
    - build/tsc
```

## Composition

```yaml
composition:
  requires_aspecs: ["D1"]
  must_compose_with: ["D2"]
  systemic_invariants:
    - "D3 usa la misma base A4/HTML/sha256 del índice D1."
    - "Un mismo cilindro puede tener certificados de llenado/servicio y acta de baja, todos versionados por entidad."
  composition_checks:
    - "Llenar y luego dar de baja un cilindro genera dos documentos distintos, sin sobrescribir versiones ni alterar el estado final."
    - "Transferir y ajustar stock genera documentos con el saldo resultante correcto."
```

## Structural Constraints

```yaml
structural_constraints:
  primary_rule: one coherent responsibility and one main reason to change
  entrypoints_must_stay_thin: true
  review_threshold_lines: 400
  extraction_threshold_lines: 600
  preferred_new_logic_locations:
    - plugins/logistics/backend/services/documents_assets.py
    - plugins/stock/backend/services/documents_stock.py
```

## Traceability

- Requirement: documentomaxxing — unir F3+F4 en un corte documental paralelizable (decisión del approver, 2026-12-07).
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
