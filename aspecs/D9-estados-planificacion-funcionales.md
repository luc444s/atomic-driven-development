# A.SPEC D9 — Estados de planificación con función real

> `risk: low` — Cambio de UI: la leyenda de estados filtra el calendario y los estados usan su color/label. `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

La fila "Planificada / Lista / En curso / Conflicto / Completada" en Planificación es una leyenda estática: todos los badges tienen el mismo color, no coinciden con el color de las reservas y no hacen nada al interactuar. El approver reportó que "no tienen función alguna".

## WHAT

1. `PlanningStatusLegend` se convierte en **filtro**: cada estado es un botón toggle (`aria-pressed`); al activar uno o varios, el calendario muestra solo reservas cuyo `status` esté en la selección. Sin selección = todas.
2. Cada botón usa el color real de `PLANNING_STATUS_TONE` y su etiqueta en español; los no seleccionados se atenúan cuando hay filtro activo.
3. Las tarjetas de reserva del calendario muestran el estado con su **label en español y su color** (hoy muestran el código crudo en gris), reutilizando el mismo mapa.
4. `PlanningWorkspace` mantiene el estado del filtro y pasa `filteredReservations` al calendario; la selección/detalle siguen resolviéndose sobre todas las reservas.

## SCOPE

- `plugins/logistics/frontend/planning/components/planning-status-legend.tsx`
- `plugins/logistics/frontend/planning/components/planning-reservation-content.tsx`
- `plugins/logistics/frontend/planning/utils/planning-calendar-colors.ts`
- `plugins/logistics/frontend/planning/PlanningWorkspace.tsx`
- `ADD/aspecs/D9-estados-planificacion-funcionales.md`

## OUT OF SCOPE

- Backend, endpoints, estados nuevos o transiciones.
- Estilos globales del calendario fuera del badge de estado.
- Demanda pendiente (D8).

## CONTRACT

- **Post:** hacer clic en "En curso" deja en el calendario solo reservas `IN_PROGRESS`; volver a hacer clic la quita del filtro. Sin estados activos se muestran todas. El badge de cada reserva muestra "En curso" con su color.
- **Verdad nueva:** la leyenda de estados tiene efecto observable sobre el calendario y sus colores coinciden con las tarjetas.

## INVARIANTS

```yaml
invariants:
  - "No se alteran datos ni llamadas al backend."
  - "La selección de una reserva y el panel de detalle siguen funcionando."
  - "Sin filtro activo el calendario muestra todas las reservas."
  - "Los estados sin label conocido se muestran con su código."
```

## VERIFICATION

```bash
corepack pnpm --filter @systutor/web exec tsc --noEmit
# PASS si no hay errores nuevos en los archivos tocados

# Reproducción UI (Playwright): login → /app/logistics/planning → Calendario
# PASS si al pulsar un estado cambia la cantidad de reservas visibles y el
# badge de la tarjeta muestra el label español.
```

## ROLLBACK

`git revert`. Solo frontend.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/logistics/frontend/planning/components/planning-status-legend.tsx
    - plugins/logistics/frontend/planning/components/planning-reservation-content.tsx
    - plugins/logistics/frontend/planning/utils/planning-calendar-colors.ts
    - plugins/logistics/frontend/planning/PlanningWorkspace.tsx
    - ADD/aspecs/D9-estados-planificacion-funcionales.md
  prohibited:
    - plugins/logistics/backend/**
    - plugins/ventas/**
    - apps/web/src/**
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - leyenda de estados de Planificación
    - tarjetas de reserva del calendario
  indirect:
    - selección de reserva (sin cambio de lógica)
  must_not_affect:
    - datos, endpoints y transiciones
    - demanda pendiente y cotizaciones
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

- Requirement: el approver reportó que los estados de planificación no tienen función (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: 54fe73a
- Deployment: no aplica
- Evidencia: Playwright: En curso oculta la reserva COMPLETED; Completada la muestra; 0 bloques de error.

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
