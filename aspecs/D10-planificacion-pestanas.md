# A.SPEC D10 — Demanda pendiente y Calendario como pestañas reales

> `risk: low` — Solo UI: dos botones planos pasan a tabs con estado accesible. `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

En Planificación, "Demanda pendiente" y "Calendario" se renderizan como botones sueltos sin estilo de pestaña ni rol accesible; no se leen como las dos vistas alternativas que son. El approver pidió que sean 2 pestañas.

## WHAT

El conmutador pasa a un `role="tablist"` con dos `role="tab"`:
- borde inferior y `aria-selected` en la pestaña activa,
- texto atenuado en la inactiva, hover a foreground,
- misma estética que las tabs de Ventas,
- conserva el orden actual: primero "Demanda pendiente", luego "Calendario", y el contenido y filtros existentes.

## SCOPE

- `plugins/logistics/frontend/planning/PlanningWorkspace.tsx`
- `ADD/aspecs/D10-planificacion-pestanas.md`

## OUT OF SCOPE

- Contenido de cada pestaña, filtros, datos o endpoints.
- La leyenda de estados (D9).

## CONTRACT

- **Post:** existen dos tabs accesibles; la activa muestra subrayado y `aria-selected=true`; al pulsar la otra cambia la vista sin recargar.
- **Verdad nueva:** las dos vistas de Planificación se presentan y comportan como pestañas.

## INVARIANTS

```yaml
invariants:
  - "El cambio de pestaña conserva el estado y los filtros existentes."
  - "No se alteran datos ni llamadas al backend."
  - "La pestaña por defecto sigue siendo Demanda pendiente."
```

## VERIFICATION

```bash
corepack pnpm --filter @systutor/web exec tsc --noEmit
# PASS si no hay errores nuevos en el archivo tocado
# Playwright: /app/logistics/planning muestra role=tablist con 2 tabs;
# el clic en Calendario marca aria-selected=true y muestra el calendario.
```

## ROLLBACK

`git revert`. Solo frontend.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/logistics/frontend/planning/PlanningWorkspace.tsx
    - ADD/aspecs/D10-planificacion-pestanas.md
  prohibited:
    - plugins/logistics/backend/**
    - plugins/logistics/frontend/planning/components/**
    - plugins/ventas/**
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - conmutador de vistas de Planificación
  indirect: []
  must_not_affect:
    - contenido y filtros de ambas pestañas
    - demanda pendiente y calendario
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

- Requirement: el approver pidió que Demanda pendiente y Calendario sean 2 pestañas (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: 19f5e4d
- Deployment: no aplica
- Evidencia: Playwright verifico role=tablist con 2 tabs y aria-selected al cambiar; captura /tmp/opencode/d10-planning-tabs.png.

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
