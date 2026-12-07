# A.SPEC D8 — Demanda pendiente no falla por fechas ISO

> `risk: low` — Solo normalización de parámetros de consulta en frontend. `approver:` Lucas.
> `mode: extreme-poverty` — `toolcalls: 0`.

## WHY

El overlay "Demanda pendiente" de Planificación llama a `GET /cotizaciones` con `date_from`/`date_to` en ISO (`2026-12-01T05:00:00.000Z`); el backend declara esos parámetros como `date`, por lo que FastAPI responde **422 Unprocessable Entity** y el overlay muestra "Error al cargar. ¿Reiniciaste el backend?". No es consecuencia del reinicio del backend ni código vestigial: es un desajuste de formato fecha/datetime preexistente.

## WHAT

`listCotizaciones` normaliza `date_from` y `date_to` a `YYYY-MM-DD` (primeros 10 caracteres cuando recibe ISO-8601) antes de construir el query string. Valores ya date-only se envían sin cambios.

## SCOPE

- `plugins/ventas/cotizacion/frontend/api.ts`
- `ADD/aspecs/D8-demanda-pendiente-fechas-iso.md`

## OUT OF SCOPE

- Backend, contratos de rutas y esquemas.
- Otros filtros u otros endpoints.
- Cambiar la semántica del rango de fechas.

## CONTRACT

- **Post:** `listCotizaciones({ date_from: "2026-12-01T05:00:00.000Z" })` envía `date_from=2026-12-01`; el endpoint responde 200 y el overlay deja de mostrar error.
- **Verdad nueva:** el overlay "Demanda pendiente" carga cotizaciones DRAFT/CONFIRMED del rango.

## INVARIANTS

```yaml
invariants:
  - "Ningún otro parámetro de listCotizaciones cambia."
  - "Fechas date-only siguen enviándose igual."
  - "No se modifica el backend ni sus esquemas."
```

## VERIFICATION

```bash
corepack pnpm --filter @systutor/web exec tsc --noEmit
# PASS si no hay errores nuevos en el archivo tocado

# Reproducción UI (Playwright): login → /app/logistics/planning
# PASS si las dos llamadas a /cotizaciones responden 200 y no aparece
# "Error al cargar" en el overlay.
```

## ROLLBACK

`git revert`. Solo frontend.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/ventas/cotizacion/frontend/api.ts
    - ADD/aspecs/D8-demanda-pendiente-fechas-iso.md
  prohibited:
    - plugins/ventas/cotizacion/backend/**
    - plugins/logistics/frontend/**
    - apps/web/src/**
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - listado de cotizaciones con filtro de fechas
  indirect:
    - overlay Demanda pendiente y selector de cotizaciones en Planificación
  must_not_affect:
    - resto de endpoints de cotizaciones
    - backend y contratos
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

- Requirement: el approver reportó "Error al cargar" en Demanda pendiente (2026-12-07).
- owner: agente OpenCode (DeepSeek V4.1 Flash)
- approver: Lucas
- Commit: de3d632
- Deployment: no aplica
- Evidencia: Reproduccion Playwright: overlay sin error y llamadas 200.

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
