# A.SPEC A5 — Corregir lectura diferida de `event.currentTarget` en checkbox de devolución de despachos

> `risk: low` — Cambio local de un handler frontend; reversible; sin migración, sin lógica de stock/dinero, sin blast radius amplio.
> `mode: extreme-poverty` — `toolcalls: 0` (solo código frontend; sin delegación).

## WHY

Al marcar un cilindro en custodia dentro del diálogo "Registrar ingreso de activos" de
`DispatchesPage`, la aplicación lanza:

```
Unexpected Application Error!
can't access property "checked", event.currentTarget is null
```

El handler hace `setReturnCylinderIds((current) => event.currentTarget.checked ? ... : ...)`.
El updater de `useState` se ejecuta durante el render, después de que React haya
limpiado `currentTarget` del evento sintético; en ese momento es `null` y la lectura
`.checked` revienta y tumba la página.

## WHAT

El handler captura `event.currentTarget.checked` de forma síncrona (mientras el evento
se está despachando) en una constante local y el updater de estado usa esa constante.
Marcar/desmarcar un cilindro actualiza `returnCylinderIds` sin excepción.

## SCOPE

- `plugins/commerce/purchase/frontend/pages/DispatchesPage.tsx` (handler del checkbox de `returnCylinderIds`, línea ~290).

## OUT OF SCOPE

- `ReceiptPanel.tsx`, `CylinderFiltersCard.tsx` y cualquier otro `event.currentTarget.checked` evaluado síncronamente (no tienen el defecto: no leen dentro de un updater diferido).
- Cambios de UI, de contrato del endpoint `registerDispatchReturn`, de estado de stock o de `markFilled`.
- Refactors oportunistas del archivo.

## CONTRACT

- **Pre:** marcar el checkbox de un cilindro EN_CUSTODIA en el diálogo de ingreso produce un error de render (`currentTarget` null dentro del updater).
- **Post:** el mismo clic agrega/quita el `cylinder_id` de `returnCylinderIds` y la página sigue montada; el checkbox refleja `returnCylinderIds.includes(...)`.
- **Verdad nueva:** ningún updater de estado de este archivo lee `event.currentTarget`.

## INVARIANTS

```yaml
invariants:
  - "El checkbox de 'Marcar los cilindros retornados como llenos' sigue actualizando markFilled."
  - "El botón 'Confirmar ingreso' sigue habilitándose solo con returnCylinderIds no vacío, almacén y sin bloqueo por stock."
  - "registerDispatchReturn recibe la misma firma (ids, warehouse, markFilled) que antes."
```

## VERIFICATION

```bash
# 1. El patrón defectuoso ya no existe
grep -n "setReturnCylinderIds((current) => event" plugins/commerce/purchase/frontend/pages/DispatchesPage.tsx && exit 1 || echo OK

# 2. Tipado del frontend completo
corepack pnpm --filter @systutor/web exec tsc --noEmit
```

Resultado (SHA 714ecd7):
- `grep`: OK, el patrón diferido ya no existe.
- `tsc --noEmit`: sin errores en `DispatchesPage.tsx`; el único error (`logistics-route-context.test.ts`, `closing_warnings`) es preexistente y idéntico al baseline medido con el cambio en stash (diff de errores vacío).

## ROLLBACK

`git revert` del commit de esta A.SPEC. Cambio puramente local y reversible; sin datos
ni esquema afectados.

## Change Surface

```yaml
change_surface:
  allowed:
    - plugins/commerce/purchase/frontend/pages/DispatchesPage.tsx
  prohibited:
    - plugins/commerce/purchase/frontend/pages/purchase/ReceiptPanel.tsx
    - plugins/logistics/frontend/cylinders/components/CylinderFiltersCard.tsx
    - cualquier archivo backend, migración o contrato de API
```

## Blast Radius

```yaml
blast_radius:
  direct:
    - "Diálogo de ingreso de activos (return) en DispatchesPage"
  indirect:
    - "mutación registerDispatchReturn al confirmar"
  must_not_affect:
    - "Checkbox markFilled"
    - "Habilitación de 'Confirmar ingreso' y chequeo de stock"
    - "Resto de la página de despachos (listado, formulario, conteo físico)"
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
  preferred_new_logic_locations:
    - plugins/commerce/purchase/frontend/pages/DispatchesPage.tsx
```

## Traceability

- Requirement: error de runtime reportado por el usuario al marcar un cilindro en el diálogo de ingreso de activos.
- owner: agente OpenCode (SubQ Savant)
- approver: Lucas (approver humano del repo)
- Commit: 714ecd7
- Deployment: no aplica (frontend dev server)

## Definition of Done

- [x] Objective satisfied
- [x] Scope respected
- [x] Contract satisfied
- [x] Independent falsable truth exists now
- [x] Invariants preserved
- [x] Verification passed
- [x] Rollback / compensation is honest
- [x] Composition checks passed when applicable (no aplica)
- [x] No unrelated changes
- [x] Structural constraints respected
- [x] Traceability established
