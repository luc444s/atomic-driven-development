# A.SPEC D13 — Ventas con el layout minimalista de Operaciones con proveedores

> `risk: low` — Solo UI de Ventas: mismo patrón de workspace con tabs en card. `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

La página Ventas quedó como cabecera libre + tabs con subrayado + contenido, mientras Operaciones con proveedores usa el patrón minimalista del sistema: cabecera con acciones, una card con tabs arriba y contenido dentro. El approver pidió imitar ese diseño en Ventas.

## WHAT

1. `VentasPage` usa `OperationsWorkspace` (mismo componente que proveedores):
   - título "Ventas" y su descripción,
   - acción "Nueva operación directa" a la derecha,
   - tabs "Resumen | Cotizaciones | Pedidos" en la cabecera de la card, con el estilo de pestañas del sistema,
   - contenido dentro de la card.
2. `CotizacionesPage` deja de renderizar su propia `Card` y usa `CommerceSection` (título, descripción, filtro y alta), igual que Pedidos. Así no hay card dentro de card y la pestaña se ve como sección del workspace.
3. Se conservan datos, filtros, acciones, diálogos y permisos.

## SCOPE

- `plugins/ventas/frontend/pages/VentasPage.tsx`
- `plugins/ventas/frontend/pages/CotizacionesPage.tsx`
- `ADD/aspecs/D13-ventas-layout-proveedores.md`

## OUT OF SCOPE

- Backend, rutas, permisos, lógica de negocio.
- Pedidos (`OrdersPanel`) y sus diálogos.
- El módulo global de documentos.

## CONTRACT

- **Post:** `/app/ventas` muestra el mismo patrón visual que `/app/commerce/dispatches`: cabecera con acciones + card con tabs + contenido. No hay card anidada en la pestaña Cotizaciones.
- **Verdad nueva:** la superficie de Ventas comparte el lenguaje visual de Operaciones con proveedores.

## INVARIANTS

```yaml
invariants:
  - "Los tabs cambian de vista y conservan el estado existente."
  - "Filtros, tablas, acciones y diálogos siguen funcionando."
  - "No se alteran datos ni llamadas al backend."
  - "Cotizaciones sigue disponible como ruta propia."
```

## VERIFICATION

```bash
corepack pnpm --filter @systutor/web exec tsc --noEmit
# PASS si no hay errores nuevos en los archivos tocados
# Playwright: /app/ventas muestra un solo nivel de card, tabs en la card y
# las tres vistas cargan sin errores.
```

## ROLLBACK

`git revert`. Solo frontend.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/ventas/frontend/pages/VentasPage.tsx
    - plugins/ventas/frontend/pages/CotizacionesPage.tsx
    - ADD/aspecs/D13-ventas-layout-proveedores.md
  prohibited:
    - plugins/ventas/backend/**
    - plugins/ventas/frontend/pages/sales/**
    - plugins/ventas/frontend/pages/SalesOrdersPage.tsx
    - plugins/commerce/**
    - apps/web/src/**
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - layout de Ventas y pestaña Cotizaciones
  indirect:
    - ruta standalone de Cotizaciones
  must_not_affect:
    - datos, filtros y acciones
    - Pedidos y documentos
```

## Composition

```yaml
composition:
  requires_aspecs: ["D11", "D12"]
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

- Requirement: el approver pidió imitar el diseño de Salidas a proveedor en Ventas (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: 715d40a
- Deployment: no aplica
- Evidencia: Playwright verifico 3 tabs y las vistas Resumen/Cotizaciones/Pedidos; capturas /tmp/opencode/d13-ventas-*.png.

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
