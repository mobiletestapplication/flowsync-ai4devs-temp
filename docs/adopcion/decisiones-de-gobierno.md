# Decisiones de gobierno del agente (Parte B)

Estado leído el 2026-12-02 en `CLAUDE.md`, `AGENTS.md`, `.claude/`, `.mcp.json` y los ficheros a los que apuntan (`.github/workflows/`, `Makefile`, `.githooks/`, `backend/database/dbhub.toml`). Solo lectura: no se cambió nada para medirlo. `AGENTS.md` es idéntico a `CLAUDE.md` (`diff -q` sin salida), así que no aporta una decisión propia.

Convenciones:

- **Obliga**: bloquea aunque el modelo no quiera (regla de permisos, hook `PreToolUse` con `exit 2`, rol de base de datos, lista de herramientas de un agente o de un workflow).
- **Recomienda**: texto que el agente puede no seguir, o un aviso que llega cuando la herramienta ya ha actuado (un hook `PostToolUse` no deshace nada).
- Revisión de todas las decisiones: **PENDIENTE** (no hay nombres en el repositorio y no se inventan). Fecha de revisión: **2027-01-01** (30 días desde hoy).

## Inventario de piezas

| # | Pieza | Decisión | Tipo |
|---|---|---|---|
| 1 | `.claude/settings.json` → `permissions.deny`: `backups/` (Read, Edit, `Bash(*backups*)`) y, desde 2026-12-02, `git push`, `npm publish`, `npm install` y `node ace add` | B | obliga |
| 2 | Hook `datos-que-no-salen.sh` (`PreToolUse` Bash, solo `git commit`) | B | obliga |
| 3 | Hook `sin-borrar-datos.sh` (`PreToolUse` Bash) | B | obliga |
| 4 | Rol `flowsync_ro` (solo SELECT) y `readonly = true` en `dbhub.toml` | B / C | obliga (en la base, no en el agente) |
| 5 | `tools:` en el frontmatter de los 5 agentes de `.claude/agents/` | A | obliga |
| 6 | `revisor.yml`: `--allowedTools`, `permissions`, solo PR del propio repo | A / B | obliga |
| 7 | `revisor.yml`: `--max-turns 40`, `timeout-minutes: 10`, `--model sonnet` | D | obliga (por ejecución, no por equipo) |
| 8 | `ci.yml`: `permissions: {}` y acciones fijadas por SHA | B / C | obliga |
| 9 | `.claude/settings.local.json` → `disabledMcpjsonServers` (los tres) | A | obliga, pero solo en esta máquina |
| 10 | `.mcp.json`: declara `atlassian`, `dbhub` (1.4.0) y `postman` (2.13.0) | A / C | recomienda (ofrece; no hay lista de aprobados) |
| 11 | `CLAUDE.md:167` — todo el backend por la skill `backend-feature` | A | recomienda |
| 12 | `CLAUDE.md:168` — toda pieza de interfaz por `frontend-feature` | A | recomienda |
| 13 | `CLAUDE.md:169` — rama por unidad de trabajo, nunca commit en `main`/`sN/*` | B | recomienda |
| 14 | Skill `commit` («Commitea directamente») | B | recomienda |
| 15 | Reglas en texto de `test-writer`, `implementer`, `story-writer`, `ui-implementer` (qué no leer, qué no tocar) | B | recomienda |
| 16 | Skill `priority-ticket` (aprobar el plan antes de actuar sobre Jira) | B | recomienda |
| 17 | `.githooks/pre-push` (`make test-ui`) | B | recomienda (no está instalado aquí) |
| 18 | `docs/seguridad/analisis-de-amenazas-2026-09-25.md` | C | recomienda |
| 19 | `README.md:42` («recházalos») | C | recomienda |
| 20 | `docs/ci-revisor.md`, sección «En qué se va el dinero» | D | recomienda |
| 21 | Hooks `color-con-nombre.sh` y `workflow-valido.sh` (`PostToolUse`, avisan) | ninguna | — |
| 22 | Hook de Prettier, `CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR` | ninguna | — |
| 23 | Skills `openspec-*`, `revisar-migracion`, `analisis-de-amenazas`, `.claude/commands/opsx/`, `REVIEW.md`, `docs/convenciones/`, secciones de arquitectura de `CLAUDE.md` | ninguna | — |

Recuento: **9 piezas obligan, 11 solo recomiendan** (14 ficheros, contando por separado los cuatro agentes de la fila 15), **3 filas no responden a ninguna de las cuatro decisiones**.

## A. Qué herramientas y agentes se aprueban

- **Qué decidimos:** hoy no hay una decisión escrita de qué herramientas se aprueban. Lo que existe de hecho: cada agente del repositorio lleva su lista cerrada de herramientas (obliga; `adversarial-reviewer` solo tiene `Read, Grep, Glob`), el revisor de CI solo puede leer y comentar, y las tres herramientas externas del proyecto están declaradas en `.mcp.json` sin una lista de aprobadas. Qué agentes y herramientas nuevos se admiten y con qué criterio: **PENDIENTE**.
- **Dónde se ejecuta:** `.claude/agents/*.md` y `.github/workflows/revisor.yml` (lo que obliga); `.mcp.json` (lo que se ofrece). Una lista de herramientas aprobadas para toda la organización: fuera del repositorio: configuración de administración (no hay ninguna en el repositorio ni en `/etc/claude-code`).
- **Quién la revisa:** PENDIENTE
- **Fecha de revisión:** 2027-01-01

Contradicciones con el estado actual:

- `CLAUDE.md:32` y `.claude/skills/backend-feature/SKILL.md:21,113` mandan consultar la base «por el MCP `dbhub`», y `SKILL.md:128` cierra con Postman; `priority-ticket` pide Jira. Pero `.claude/settings.local.json` desactiva los tres servidores, y `README.md:42` pide rechazarlos. Prueba: en esta sesión no hay herramientas `mcp__dbhub__*` (solo las declara `implementer`). Un agente que siga la skill al pie de la letra no puede cumplirla.
- `settings.local.json` no viaja con el repositorio (lo ignora el `ignore` global del usuario, `git check-ignore -v`): en otro clon los tres servidores estarían habilitados.
- Los cuatro agentes de texto (`test-writer` «no leas `backend/app/`», `implementer` «no tocas `backend/tests/`») tienen `Read`/`Grep`/`Write`/`Edit`: la restricción es un texto, no una lista de herramientas.

## B. Qué puede hacer un agente sin preguntar

- **Qué decidimos:** sin preguntar se puede **leer, editar en una rama de trabajo y ejecutar los tests**. No se puede **publicar, desplegar, empujar a un remoto ni instalar dependencias nuevas**. La frontera: lo que se deshace con `git` y una base de pruebas efímera es reversible; lo que sale de la máquina o cambia lo que se instala no.
- **Dónde se ejecuta:** `.claude/settings.json` (`permissions.deny` y los hooks `PreToolUse`). El `deny` cubre `backups/` y, desde 2026-12-02, `git push`, `npm publish`, `npm install` y `node ace add` (cada una con su variante con argumentos). **Prueba:** justo tras editar el fichero, `git push --dry-run origin HEAD` **no fue bloqueado** (respondió `[new branch] HEAD -> adopcion-sg`; el `--dry-run` no subió nada), porque la sesión aún no había recargado la regla. Repetida después, la misma orden exacta fue **denegada** («Permission to use Bash … has been denied»).
- **Quién la revisa:** PENDIENTE
- **Fecha de revisión:** 2027-01-01

Contradicciones con el estado actual:

- Límites de las reglas `deny` nuevas: solo bloquean esas formas literales. No cubren `npm i`, `npm ci`, `npm --prefix … install`, `yarn`, `pnpm`, `npx shadcn@latest add` (que usan `frontend-feature` y `ui-implementer` y añade dependencias), `node ace configure`, `git -C . push`, un `git push` o `npm install` que lance `make` (`Makefile:40,42`), ni nada de publicar o desplegar por otra vía (`gh pr merge`, `gh release`, `railway up`, `docker push`). Hoy la frontera «no publicar ni desplegar» sigue sin regla.
- Las reglas `deny` nuevas chocan con flujos que el repositorio manda: `CLAUDE.md:172` pide `gh pr create` al terminar la unidad, que exige empujar la rama; `frontend-feature/SKILL.md:108` da por hecho que `git push` se ejecuta; y la sección de comandos de `CLAUDE.md` pone `npm install` como primer paso. Mientras estén denegadas, empujar e instalar lo hace una persona.
- `CLAUDE.md:170` (corregida en este cambio) ya dice que la rama manda sobre el «commitea directamente» de la skill `commit`, pero es una precedencia escrita, no un mecanismo: la skill sigue diciendo lo contrario y sigue sin haber un hook de rama.
- `CLAUDE.md:169` («Nunca commitear directo en `main` ni en una `sN/*`»): ninguna pieza lo impide. No hay hook de rama, y la skill `commit` (paso 3) dice «Commitea directamente».
- `CLAUDE.md:174` («revisa cada `git commit`»): el hook solo reacciona si el texto contiene `git commit`. Prueba: `git -C . commit -m x` → el hook sale con código 0 y no revisa nada.
- `sin-borrar-datos.sh` dice protegerse contra el borrado de la base, pero `make clean` pasa (código 0) y ejecuta `docker compose down -v` (`Makefile:256`), que borra el volumen. El propio hook lo admite en sus líneas 9-21: «es una red, no un candado».
- El mismo hook produjo un falso positivo en esta sesión: un `grep` que solo nombraba `truncate` fue bloqueado. Y `Bash(*backups*)` denegó una orden de solo lectura por contener la palabra. Los dos bloquean de verdad, pero por texto, no por intención.
- `.githooks/pre-push` está en el repositorio, pero `git config core.hooksPath` está vacío: no corre en este clon (`make hooks`, `Makefile:158`). Y `git push --no-verify` lo salta (lo dice el propio hook).
- El análisis de amenazas de 2026-09-25 (línea 14) dice que `settings.json` «no tiene bloque `permissions`» y que `settings.local.json` habilita `atlassian`. Hoy es al revés en ambos puntos: está desfasado.

## C. Quién revisa una herramienta externa antes de conectarla, y qué datos ve

- **Qué decidimos:** ninguna herramienta externa se conecta sin que alguien con nombre haya revisado qué datos ve. Hoy nadie lo tiene asignado: **PENDIENTE**. Lo que ve cada una hoy, según el repositorio: `dbhub` ve **toda** la base de desarrollo (también los hashes de `users` y `auth_access_tokens`, `CLAUDE.md:30`), solo en lectura; `postman` ve lo que permita `POSTMAN_API_KEY` y recibe `docs/api/openapi.json`; `atlassian` actúa con la identidad de quien usa la sesión sobre Jira.
- **Dónde se ejecuta:** `.mcp.json` declara las conexiones (con versión fijada en `dbhub` y `postman`, sin versión en `atlassian`). La aprobación previa a conectar: fuera del repositorio: configuración de administración (no hay lista de servidores permitidos en el repositorio).
- **Quién la revisa:** PENDIENTE
- **Fecha de revisión:** 2027-01-01

Contradicciones con el estado actual:

- `docs/seguridad/analisis-de-amenazas-2026-09-25.md:76` acepta las dependencias porque «vienen del propio proveedor» y dice que, si se añade un tercero, hay que «fijar por SHA». Después se añadieron `chromaui/action@v18` (`.github/workflows/chromatic.yml:48`, acción de un tercero, por etiqueta móvil) y los servidores `postman` y `dbhub`, que el análisis no cubre (solo menciona `atlassian`). `ci.yml` sí fija por SHA; `revisor.yml:41,47`, `openapi.yml` y `chromatic.yml` no.
- `backend-feature/SKILL.md:130` pide revisar que `openapi.json` no lleve correos ni claves antes de subirlo a Postman: es un texto. El hook `datos-que-no-salen.sh` solo mira `git commit`, y los hooks `PreToolUse` de este repositorio solo miran `Bash`: lo que viaja por una herramienta MCP no pasa por ellos (lo dice `sin-borrar-datos.sh:18-19`).

## D. Cuánto consumo tiene cada equipo

- **Qué decidimos:** esta decisión **no tiene ninguna pieza que la responda**. Solo existe un tope por ejecución del revisor de CI (`--max-turns 40`, `timeout-minutes: 10`, modelo `sonnet`), y consume la suscripción de la persona cuyo token está en el secreto `CLAUDE_CODE_OAUTH_TOKEN` (`docs/ci-revisor.md:50`), no la de un equipo. Cuánto consume cada equipo y quién lo mide: **PENDIENTE**.
- **Dónde se ejecuta:** fuera del repositorio: configuración de administración (el panel de uso y los límites de la organización). Dentro del repositorio solo el tope por ejecución, en `.github/workflows/revisor.yml`.
- **Quién la revisa:** PENDIENTE
- **Fecha de revisión:** 2027-01-01

Presupuesto, sin importes:

| Partida | Importe | De dónde saldría la cifra |
|---|---|---|
| Asientos | PENDIENTE | Facturación del plan de la organización: nº de personas con acceso al agente × precio del plan (administración de la cuenta) |
| Consumo medido | PENDIENTE | Panel de uso de la organización, por equipo; y, para CI, el uso del token del revisor (hoy sin desglose) |
| Formación | PENDIENTE | Quien presupueste: horas de sesiones × personas, y el coste del material (no está en el repositorio) |
| Tiempo de las personas | PENDIENTE | Horas que declaren las propias personas en revisar lo que el agente produce y en mantener las reglas de este documento (no hay registro hoy) |

Contradicción con el estado actual: `docs/ci-revisor.md` presenta el revisor como «no abre una factura nueva» porque usa la suscripción, pero esa suscripción y su límite son de una sola persona y se agotan para todo lo demás que esa persona haga. No hay forma, desde el repositorio, de ver cuánto de ese límite se ha ido en revisar PR.

## Número que vigilamos

**Supervivencia del código**, definida y medida en `docs/adopcion/linea-de-partida.md` (corte 2026-07-31: 1.671 de 2.096 líneas, 79,7 %; corte 2026-08-31: 3.676 de 4.139, 88,8 %; muestras pequeñas y sin concluir). Se vuelve a medir **cada 30 días**, en la fecha de revisión de este documento (la próxima, 2027-01-01), con los mismos comandos y los mismos cortes, y se anota junto al valor anterior.
