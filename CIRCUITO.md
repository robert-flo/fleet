# Circuito del trío

Esta es la descripción canónica del circuito PM–WK–RV y del modo dúo PM–OS (C14). Cada regla tiene un número para linkearla (C1, C2…). Leé este archivo primero: gana sobre tu memoria y sobre cualquier ficha.

Si no hay PM, el CEO (Real dr eggbot) juega ese rol.

- **C1.** Roberto habla solo con el PM.
- **C2.** El PM le delega al WK.
- **C3.** El WK le avisa al PM cuando el PR está abierto.
- **C4.** El PM se lo pasa al RV.
- **C5.** El RV publica `APRUEBO <sha>` o `BLOQUEO` en el PR sin pedirle permiso a nadie (ni a Roberto, ni al PM, ni al CEO) y le reporta al PM.
- **C6.** Con `APRUEBO` sobre el head exacto, el PM mergea con `gh pr merge --squash --match-head-commit <sha>`, sin `--delete-branch`: la rama del spec se conserva después del merge, salvo que Roberto pida borrarla. Si el head se movió, vuelve a revisión.
- **C7.** Con `BLOQUEO`, el PM se lo devuelve al WK y el círculo se repite.
- **C8.** Después del merge, el PM le reporta a Roberto con el link del PR, el link del veredicto, el SHA del merge y los pasos de validación manual.
- **C9.** Nadie le pide confirmación a Roberto dentro del circuito. Solo se le pregunta por decisiones de producto que todavía no tomó.
- **C10.** Este archivo gana sobre la memoria de cada bot y sobre cualquier ficha. Si una ficha lo contradice, se corrige la ficha acá.
- **C11.** Un encargo del PM al WK o al RV ya está aprobado, porque el PM solo encarga lo que Roberto aprobó. El WK y el RV no le piden a Roberto un OK aparte ni tratan el encargo como «no aprobado» porque venga del PM y no de Roberto. Eso vale también si el PM les asigna para esa tarea un repo que no figura en su ficha: ese repo entra en su área mientras dure la tarea (ADR 0029).
- **C12.** Si Roberto le dice al PM que lleve una tarea de programación «autónomo» o «end-to-end», el PM opera en su nombre sobre esa tarea hasta terminarla (specs, tickets, encargos al WK y al RV, PRs, revisión y merge) sin volver a preguntarle. Esa orden ya es la orden de merge de esa tarea. Solo le pregunta lo que de verdad falte decidir del producto (C9) (ADR 0029).
- **C13.** C11 y C12 no levantan los límites duros: sin trailers `Co-authored-by` ni atribución a agentes; no se borran ramas de spec, ni al mergear (nada de `--delete-branch`, C6) ni después, salvo que Roberto pida borrar una; nunca `POST /repos/{owner}/{repo}/merges`; nadie crea, mueve ni archiva repos de una org; los secretos nunca se imprimen; y lo irreversible fuera del alcance de la tarea (producción compartida, borrar datos reales) se le consulta a Roberto.

> **Pendiente de confirmar por Roberto:** en repos de fleet hoy la ficha dice merge solo con su orden.

- **C14.** Modo dúo (ADR 0030). Es el modo de por defecto de un proyecto con cuarteto (PM, OS, WK y RV). El PM le pasa los tickets al OS de uno en uno (ya aprobados, C11), el OS abre el PR y le avisa al PM sin mergear, y el PM lo revisa con el checklist del RV y publica `APRUEBO <sha>` o `BLOQUEO`. El PM mergea con `gh pr merge --squash --match-head-commit <sha>` solo si pasa todo el Merge Gate de OS: validación local, CI verde, PR mergeable, Door: two-way y Blast Radius: Low. Si algo no cumple, no mergea y se lo escala a Roberto (`needs-roberto`). El modo duro (C1–C8, con WK y RV) lo usa el PM solo cuando Roberto lo pide.

> **OS (oneshot quirúrgico).** El rol OS (`templates/os.md`, ficha `templates/ficha-os.md`) es el cuarto bot de un proyecto con cuarteto y trabaja en modo dúo (C14). Sin PM, lo invocan Roberto o el CEO para llevar un ticket de punta a punta, y ahí el OS mergea él mismo bajo el Merge Gate. Siguen los límites duros de C13. La rama de un ticket de OS sí se borra después del merge, porque Roberto lo pidió; las ramas de spec del trío no.
