# A.SPEC D7 — Acciones de ventas sin duplicados en la cabecera

> `risk: low` — Solo UI: se eliminan dos botones duplicados de la cabecera. `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

La cabecera de Ventas muestra "+ Nueva cotización", "+ Nuevo pedido" y "Nueva operación directa", pero cada pestaña ya ofrece su propia acción en la cabecera de su panel (Cotizaciones: "+ Nueva cotización"; Pedidos: "Clientes" y "Nuevo pedido"). La cabecera global duplica acciones y compite visualmente con "Nueva operación directa".

## WHAT

- La cabecera de `VentasPage` conserva **solo** el botón "Nueva operación directa", alineado al extremo derecho.
- Se eliminan de la cabecera global "+ Nueva cotización" y "+ Nuevo pedido"; siguen disponibles en las cabeceras de sus pestañas (sin cambios en esos paneles).
- No cambian tabs, filtros, tablas ni diálogos.

## SCOPE

- `plugins/ventas/frontend/pages/VentasPage.tsx`
- `ADD/aspecs/D7-acciones-ventas-sin-duplicados.md`

## OUT OF SCOPE

- Botones dentro de `CotizacionesPage` y `SalesOrdersPage`.
- Rutas, endpoints, permisos o lógica de negocio.

## CONTRACT

- **Post:** la cabecera muestra un único botón de acción ("Nueva operación directa") a la derecha; no hay botones duplicados de alta de cotización/pedido en esa cabecera.
- **Verdad nueva:** una sola acción primaria en la cabecera; las altas viven en la pestaña que les corresponde.

## INVARIANTS

```yaml
invariants:
  - "Los diálogos de alta existentes siguen funcionando desde sus paneles."
  - "No se tocan rutas, permisos ni datos."
  - "La pestaña Todos y sus filtros no cambian."
```

## VERIFICATION

```bash
grep -c "+ Nueva cotización\|\+ Nuevo pedido" plugins/ventas/frontend/pages/VentasPage.tsx
# PASS si el resultado es 0
corepack pnpm --filter @systutor/web exec tsc --noEmit
# PASS si no hay errores nuevos en VentasPage.tsx
```

## ROLLBACK

`git revert`. Solo UI.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/ventas/frontend/pages/VentasPage.tsx
    - ADD/aspecs/D7-acciones-ventas-sin-duplicados.md
  prohibited:
    - plugins/ventas/frontend/pages/CotizacionesPage.tsx
    - plugins/ventas/frontend/pages/SalesOrdersPage.tsx
    - plugins/ventas/backend/**
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - cabecera de Ventas
  indirect: []
  must_not_affect:
    - altas de cotización y pedido desde sus paneles
    - tabs y filtros
```

## Composition

```yaml
composition:
  requires_aspecs: []
  must_compose_with: []
  systemic_invariants: []
  composition_checks: []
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

- Requirement: el approver pidió quitar duplicados y dejar "Nueva operación directa" a la derecha (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: e45b5be
- Deployment: no aplica

## Definition of Done

- [x] Objective satisfied
- [x] Scope respected
- [x] Contract satisfied
- [x] Independent falsable truth exists now
- [x] Invariants preserved
- [x] Verification passed
- [x] Rollback / compensation is honest
- [x] No unrelated changes
- [x] Structural constraints respected
- [x] Traceability established
