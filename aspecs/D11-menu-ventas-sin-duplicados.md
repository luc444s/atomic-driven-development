# A.SPEC D11 — Quitar Pedidos y Cotizaciones del menú de Ventas

> `risk: low` — Solo navegación: se eliminan dos entradas de sidebar. `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

El sidebar muestra "Ventas", "Pedidos" y "Cotizaciones" en el grupo Ventas. La página Ventas ya contiene ambas vistas como pestañas (Pedidos y Cotizaciones), por lo que las entradas separadas duplican navegación. El approver pidió eliminarlas.

## WHAT

Se eliminan del arreglo `navigation` del plugin ventas las entradas "Pedidos" y "Cotizaciones". Se conservan:
- la entrada "Ventas",
- las rutas `ventas/pedidos` y `ventas/cotizaciones` (deep links y pestañas internas siguen funcionando),
- "Operaciones con clientes" en el grupo Logistics.

## SCOPE

- `plugins/ventas/frontend/register.ts`
- `ADD/aspecs/D11-menu-ventas-sin-duplicados.md`

## OUT OF SCOPE

- Rutas, páginas, pestañas, permisos o backend.
- El grupo Logistics del sidebar.

## CONTRACT

- **Post:** el grupo Ventas del sidebar muestra solo "Ventas"; "Pedidos" y "Cotizaciones" ya no aparecen como entradas. Sus rutas siguen respondiendo.
- **Verdad nueva:** una única entrada de navegación para la superficie de ventas.

## INVARIANTS

```yaml
invariants:
  - "La ruta /app/ventas y sus pestañas siguen funcionando."
  - "Los deep links /app/ventas/pedidos y /app/ventas/cotizaciones siguen resolviendo."
  - "No se alteran permisos ni otras entradas del sidebar."
```

## VERIFICATION

```bash
corepack pnpm --filter @systutor/web exec tsc --noEmit
# PASS si no hay errores nuevos en el archivo tocado
# Playwright: el sidebar del grupo Ventas contiene solo "Ventas";
# /app/ventas/pedidos y /app/ventas/cotizaciones siguen cargando.
```

## ROLLBACK

`git revert`. Solo navegación.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/ventas/frontend/register.ts
    - ADD/aspecs/D11-menu-ventas-sin-duplicados.md
  prohibited:
    - plugins/ventas/backend/**
    - plugins/ventas/frontend/pages/**
    - apps/web/src/**
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - menú lateral, grupo Ventas
  indirect:
    - navegación por deep links existentes
  must_not_affect:
    - rutas y páginas
    - permisos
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

- Requirement: el approver pidió quitar Pedidos y Cotizaciones del menú porque Ventas ya los contiene (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: (pendiente)
- Deployment: no aplica

## Definition of Done

- [ ] Objective satisfied
- [ ] Scope respected
- [ ] Contract satisfied
- [ ] Independent falsable truth exists now
- [ ] Invariants preserved
- [ ] Verification passed
- [ ] Rollback / compensation is honest
- [ ] No unrelated changes
- [ ] Structural constraints respected
- [ ] Traceability established
