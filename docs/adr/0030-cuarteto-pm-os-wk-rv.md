# 0030 — Cuarteto por proyecto: PM, OS, WK y RV, con modo dúo y modo duro

Fecha: 2026-12-04 · Estado: propuesto (decidido con Roberto el 2026-12-04; vale al mergear este PR) · Enmienda: ADR 0019 (equipo fijo), la nota de OS de `CIRCUITO.md`, `templates/os.md`, `templates/pm.md` y las entradas «Trío» y «OS» de `GLOSSARY.md`

## Contexto
ADR 0019 fijó tres bots por proyecto: PM, WK y RV. El rol OS (oneshot quirúrgico, `templates/os.md`) nació fuera de ese equipo: lo invoca Roberto o el CEO para llevar un ticket de punta a punta sin PM ni RV. Con el OS ya probado en tickets reales (2026-12-01), Roberto quiere que cada proyecto nuevo nazca con los cuatro roles y que lo normal sea el camino corto: un PM que reparte y un OS que implementa. El camino largo (WK con cloud agents y RV) queda para cuando él lo pida.

## Decisión
1. **Cuatro bots fijos por proyecto:** `PM-<proyecto>`, `OS-<proyecto>`, `WK-<proyecto>` y `RV-<proyecto>`, cada uno con su ficha (`bots/<NOMBRE>.md`). `create-pm` crea los cuatro de una vez. Los tríos que ya existen siguen como están: sin OS en la ficha del PM, solo hay modo duro. Un bot quieto no gasta cuota (ADR 0019), así que tener los dos caminos no cuesta.
2. **Modo dúo (el de por defecto), PM·OS.** El PM hace el flujo de Matt completo (restate, grill, spec, tickets) y le pasa los tickets al OS de uno en uno. El OS trabaja según `templates/os.md`, abre el PR con `## Summary`, `## Evidence` y `## Merge Danger`, y le avisa al PM; **no mergea**. El PM revisa ese PR con el checklist del RV (`templates/ficha-reviewer.md`) y publica `APRUEBO <sha>` o `BLOQUEO` como comentario. El PM mergea él solo si se cumple todo el Merge Gate de OS: validación local del OS pasó, CI verde, PR mergeable, **Door: two-way** y **Blast Radius: Low**, con `gh pr merge --squash --match-head-commit <sha>`, sin `--admin`, sin `--force` y sin `--delete-branch`. Si algo no cumple, no mergea: deja el PR con `ready-to-merge` o `needs-info`, abre o etiqueta el issue `needs-roberto`, y se lo escala a Roberto en su chat con el motivo. Con `BLOQUEO`, el PM devuelve el PR al OS. El RV no interviene.
3. **Modo duro, PM·WK·RV.** Es el circuito de siempre (CIRCUITO C1–C8): el PM delega al WK, que programa con cloud agents; el RV revisa el PR final; el PM mergea con la orden de Roberto (C6, C12). El PM lo usa solo cuando Roberto lo pide, para una tarea o para un spec. Si una tarea le parece de más peso que el dúo, el PM se lo sugiere a Roberto y espera: no cambia de modo por su cuenta.
4. **Límites que no cambian.** Los de C13 y los de OS: sin `Co-authored-by` ni atribución a agentes, nunca `POST /repos/{owner}/{repo}/merges`, nadie crea, mueve ni archiva repos de una org, los secretos no se imprimen, y todo cambio a reglas, fichas, skills, prompts o al Merge Gate de un rol es Blast Radius Medium como mínimo (no se auto-mergea). El OS no usa subagentes ni cloud agents; eso sigue siendo del WK.
5. **Tablero.** Cuando la ficha del PM dice que no hay lista de TickTick (ADR 0027, 0028), el tablero son los GitHub Issues del home repo del proyecto y las etiquetas de triage (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-to-merge`, más `needs-roberto` para el Merge Gate). Si al repo le faltan, el PM las crea.
6. **El OS sin PM no cambia.** `OS-prueba` y cualquier OS invocado por Roberto o el CEO sin PM siguen como en `templates/os.md`: ahí el OS sí mergea él mismo bajo el Merge Gate. Dentro de un cuarteto, el que mergea es el PM.

## Choques con ADR anteriores que este ADR resuelve
- ADR 0019 y GLOSSARY («OS no es miembro del trío»): con proyectos nuevos, el OS es el cuarto miembro del equipo.
- `templates/os.md` §Cuándo usar OS («el trío entra cuando el cambio amerita revisión»): dentro del cuarteto la revisión la hace el PM y la puerta es el Merge Gate; lo que no pasa el gate escala a Roberto.
- `templates/pm.md` y ADR 0029 (el PM mergea solo con orden de Roberto): se agrega una excepción acotada, los PRs del OS que pasan el Merge Gate completo (two-way y Low). Todo lo demás sigue necesitando su orden.
- CIRCUITO C5 (el RV publica el veredicto): en modo dúo lo publica el PM, porque no hay RV en ese camino.

## Cómo se aplica
- `CIRCUITO.md` gana C14 (modo dúo) y su nota de OS se reescribe.
- `templates/pm.md` gana §Equipo y modos, y su primer mensaje y sus anti-jobs mencionan la excepción del dúo. `templates/os.md` gana §En un cuarteto. `templates/ficha-pm.md` gana «OS fijo» y «Modo por defecto»; `templates/ficha-os.md` cambia su presentación para decir que, si te despacha un PM, él revisa y mergea.
- No hace falta una ficha nueva: `templates/ficha-os.md` ya es la ficha fija del OS (`bots/OS-<proyecto>.md`), con el encargo propio del cuarteto.
- `GLOSSARY.md` (entradas «Trío» y «OS») y `README.md` dicen cuatro roles por proyecto.
- La skill `create-pm` (fuera de este repo) crea los cuatro bots y la ficha del OS.

## Aplicado en haku (primer cuarteto)
- Proyecto `haku`: org `haku-os` con los repos `haku-os/haku` (monorepo con `vault/`, `home/` de chezmoi y `tui/`) y `haku-os/haku-arch` (repo de pacman). El home repo de los agentes es `robert-flo/HR-HAKU`, privado y fuera de la org. Rama por defecto `master` en los tres.
- El tablero son los Issues de `robert-flo/HR-HAKU`, sin TickTick.
