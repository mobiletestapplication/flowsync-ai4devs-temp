# Línea de partida de la adopción (Parte A)

Medido el 2026-12-02 sobre el historial **local** de la rama `adopcion-sg` (HEAD `9d5e57c`, 104 commits, 5 de ellos de fusión —2 son fusiones de PR (#1 y #2) y 3 son fusiones de ramas del curso—, clon no superficial). No se ha consultado GitHub, Railway ni ninguna otra fuente. Este documento no concluye si el proyecto va bien o mal: fija de dónde se parte.

Convenciones de todo el documento:

- **Fecha de autor** (`%ad`): cuándo se escribió el cambio. **Fecha de commit** (`%cd`): cuándo se registró en esta historia. Se muestran en el huso de la propia fecha (`--date=short`); ninguna fecha de autor cae a menos de tres días de un corte (la más cercana, 2026-08-28, está a tres del de agosto), así que el huso no cambia ningún resultado.
- Rutas medidas: `backend/app`, `backend/database`, `backend/start`, `frontend/src`.
- Se excluyen los commits de fusión (`--no-merges`): `git log --numstat` no les atribuye líneas.
- Los comandos son reproducibles tal cual desde la raíz del repo. `conjunto.txt` es un fichero temporal.

## 1. Supervivencia del código

Para cada corte: se toman los commits con fecha ≤ corte, se suman las líneas que añadieron en las rutas medidas, y se cuentan las líneas que `git blame` atribuye hoy a esos mismos commits. Total de líneas hoy en las rutas: **6.590**.

| Corte | Fecha usada | Commits (total / que tocan las rutas) | Líneas añadidas | Siguen hoy (blame) | Proporción |
|---|---|---|---|---|---|
| 2026-07-31 | autor | 16 / 3 | 2.096 | 1.671 | **79,7 %** |
| 2026-08-31 | autor | 48 / 13 | 4.139 | 3.676 | **88,8 %** |
| 2026-07-31 | commit | 9 / 1 | 876 | 464 | 53,0 % |
| 2026-08-31 | commit | 48 / 13 | 4.139 | 3.676 | 88,8 % |

Comando (cambiar `CORTE` y `CAMPO`: `ad` = fecha de autor, `cd` = fecha de commit):

```bash
CORTE=2026-07-31; CAMPO=ad
P="backend/app backend/database backend/start frontend/src"
git log --no-merges --format="%H %$CAMPO" --date=short | awk -v c="$CORTE" '$2<=c{print $1}' | sort > conjunto.txt

# líneas añadidas por esos commits en las rutas
git log --no-merges --format="@@%H" --numstat -- $P | awk -v f=conjunto.txt \
  'BEGIN{while((getline l<f)>0)s[l]=1} /^@@/{h=substr($0,3);next} NF==3 && s[h] && $1!="-"{a+=$1} END{print a+0}'

# líneas de hoy que blame atribuye a esos commits
git ls-files -- $P | while read f; do
  git blame --line-porcelain HEAD -- "$f" | grep -E '^[0-9a-f]{40} ' | cut -d' ' -f1
done | sort | awk -v f=conjunto.txt 'BEGIN{while((getline l<f)>0)s[l]=1} s[$1]{n++} END{print n+0}'
```

### Comprobación con la fecha de commit

**Sí sale otra cosa, y solo en el corte de julio.** Siete commits (de ellos, solo dos tocan las rutas medidas: `6b255ec`, el frontend de registro/login con 1.179 líneas, y `ffcb0ec`, con 41) se escribieron entre el 2026-07-25 y el 2026-08-13 pero llevan fecha de commit 2026-08-28: se volvieron a registrar en bloque, probablemente al reconstruir las ramas de curso (`sN/start`). Con la fecha de commit, el corte de julio solo contiene el commit base (`c1975a1`, 876 líneas) y la supervivencia baja de 79,7 % a 53,0 %. En el corte de agosto ambas fechas dan el mismo conjunto de commits y por tanto las mismas cifras.

### Qué invalida estas cifras como medida

- **Muestra pequeña y dominada por un commit.** En el corte de julio, 876 de 2.096 líneas (42 %) son el commit base `c1975a1` (starter de AdonisJS + React), no trabajo del equipo; otras 1.179 son un solo commit. Un solo commit que se reescriba mueve la proporción varios puntos.
- **`blame` mide «sin tocar desde entonces», no «útil».** Un formateo, un renombrado de variable o un reordenado de imports hace que la línea deje de «sobrevivir» aunque el comportamiento siga igual. No se ha usado `-w` ni `-M`/`-C`, así que mover código entre ficheros también cuenta como pérdida.
- **Líneas añadidas ≠ esfuerzo ni valor.** Incluye código generado o pegado (p. ej. `database/schema.ts` y `.adonisjs/` son generados; `.adonisjs/` queda fuera de las rutas, `database/schema.ts` no).
- **La fecha de autor se puede reescribir** (rebase, `--date`, cherry-pick): se ha visto en este mismo repo. Y los dos cortes tienen distinta antigüedad (el de julio ha tenido un mes más para que lo reescriban), así que comparar sus proporciones entre sí no es una comparación de igual a igual.
- Los cortes se miden sobre HEAD de una rama; el código que vivió y se borró en otra rama no aparece.

## 2. Retrabajo aproximado

Commits `fix` sobre `feat + fix`, agrupados por mes de la fecha de autor. Un commit cuenta si su asunto empieza por `feat` o `fix` (con o con alcance entre paréntesis), seguido de `:`. Todo lo demás (`docs`, `chore`, `test`, `refactor`, `ci`, `style`, `merge`) queda fuera.

| Mes (autor) | feat | fix | fix / (feat + fix) | Otros commits |
|---|---|---|---|---|
| 2026-07 | 1 | 3 | 3/4 = 75 % | 13 |
| 2026-08 | 3 | 2 | 2/5 = 40 % | 27 |
| 2026-09 | 0 | 0 | sin datos (denominador 0) | 15 |
| 2026-10 | 12 | 3 | 3/15 = 20 % | 22 |
| 2026-11 | 1 | 0 | 0/1 = 0 % | 2 |
| **Total** | **17** | **8** | **8/25 = 32 %** | 79 |

Comando (los 104 commits suman 17 + 8 + 79):

```bash
git log --format='%ad|%s' --date=format:%Y-%m | awk -F'|' '
  { m=$1; t="otro"
    if ($2 ~ /^feat(\([^)]*\))?!?:/) t="feat"
    else if ($2 ~ /^fix(\([^)]*\))?!?:/) t="fix"
    c[m" "t]++; ms[m]=1 }
  END { for (m in ms) print m, "feat="c[m" feat"]+0, "fix="c[m" fix"]+0, "otro="c[m" otro"]+0 }' | sort
```

Contraste con `git log --format=%s | grep -cE '^feat(\(.*\))?:'` (17) y `…'^fix…'` (8).

### Qué invalida esta cifra como medida

- **Muestra mínima**: de 1 a 15 commits por mes. Un solo commit cambia el porcentaje entre 6 y 25 puntos; septiembre no tiene ninguno.
- **El prefijo es una convención, no un dato verificado.** Solo existe un hook `pre-push` en `.githooks/`; no he encontrado un `commitlint` que obligue al formato. Un cambio mal etiquetado altera la cifra en cualquier sentido.
- **No todo `fix` es retrabajo.** `4e03d1f` (dejar de publicar el correo del responsable) corrige un fallo de seguridad, y `5244a47` fija una dependencia; ninguno rehace lo que otro commit entregó. Y el retrabajo que se entrega como `refactor`, `docs` o dentro de otro `feat` no se ve.
- **Un `fix` no dice qué arregla**: no hay enlace al commit original. Un `fix` hecho en el mismo día que su `feat` es más un ajuste previo a entregar que un defecto escapado.
- **El tamaño no se pondera**: un `feat` de 1.449 líneas pesa como uno de 5.
- El historial mezcla commits de curso (`docs(sN)`, `LIDR Academy`) con trabajo de producto; los de curso caen en «otros» y no afectan al cociente, pero sí a cualquier lectura de «actividad».

## 3. Las cinco métricas DORA

DORA (*DevOps Research and Assessment*) ha publicado cuatro métricas de forma estable: frecuencia de despliegue, plazo de entrega de cambios, tasa de fallo de cambios y tiempo de recuperación. Como quinta, los informes de 2021–2023 usan la **fiabilidad** y el de 2024 la **tasa de retrabajo de despliegues** (despliegues no planificados por un incidente). Se recogen aquí las cuatro y la fiabilidad; la tasa de retrabajo de despliegues necesita los mismos datos que la tasa de fallo y queda anotada en esa fila.

**Resultado: ninguna se puede calcular con lo que hay en este repositorio.** El historial de git registra cuándo se escribió y se registró un cambio, pero no cuándo llegó a producción ni qué le pasó allí. No se ha rellenado ninguna con una estimación.

| Métrica | ¿Calculable con el repo? | Qué hay | Qué falta | Quién tendría que empezar a guardarlo |
|---|---|---|---|---|
| Frecuencia de despliegue | **No** | `0` tags, ningún fichero de releases. `ci.yml` dice que Railway despliega tras un push a `main` con CI en verde, pero ese despliegue no deja rastro en git. Solo hay 2 fusiones de PR (#1 y #2, ambas el 2026-10-28). | Una marca de tiempo y el SHA por cada despliegue a producción. Los commits a `main` no son despliegues (un push con CI en rojo no se despliega). | Quien administra Railway (el historial de despliegues del servicio `api`) o el pipeline, registrándolos como *Deployments* de GitHub o con un tag por despliegue. |
| Plazo de entrega de cambios | **No** | Fecha de autor y de commit de cada cambio (el inicio del plazo existe, pero es poco fiable: ver la reescritura del 2026-08-28). | La hora de despliegue en producción de cada commit; sin ella no hay fin del intervalo. | Igual que la anterior; además, mantener las fechas de autor sin reescribir al volver a registrar commits. |
| Tasa de fallo de cambios (y tasa de retrabajo de despliegues) | **No** | Un cociente de `fix` sobre `feat + fix` (apartado 2), que **no es** esta métrica: cuenta commits, no despliegues que degradaron el servicio. | Qué despliegue causó cada fallo, y cuántos despliegues hubo en total (denominador). | Quien atiende los incidentes (guardia o responsable del servicio) anotando el despliegue/SHA causante en el incidente. |
| Tiempo de recuperación | **No** | Un incidente, `docs/incidencias/INC-0412-tareas-que-no-salen.md`, **sin** hora de detección ni de cierre. Nada más. | Hora de inicio y de resolución de cada incidente, y la definición de «resuelto». | Quien atiende los incidentes, en una plantilla de incidente con esos dos campos obligatorios. |
| Fiabilidad | **No** (el objetivo existe, la medición no) | `docs/slo/api.md` define el indicador (peticiones a `/api/v1/tasks` con código < 500 y < 500 ms, 99 % en 28 días). El propio documento admite un volumen **supuesto** de 20.000 peticiones. | Los tramos de OpenTelemetry (`http.route`, `http.response.status_code`, duración) de producción, y un sitio donde se conserven 28 días. Nada de eso está en git. | Quien opere el colector (`otel-collector.yaml`) y su almacén de trazas, y el propietario del servicio para fijar el volumen real. |

### Qué invalidaría estas métricas el día que existan

- **Muestra**: con unas pocas fusiones al mes (hoy, 2 PR fusionados en toda la historia; las otras 3 fusiones son de ramas del curso), cualquier percentil o tasa se mueve con un solo evento; conviene informar de la muestra junto a cada cifra y no calcular tasas con menos de unas decenas de despliegues.
- **Definiciones sin fijar**: qué cuenta como «despliegue» (¿solo la API, también la infraestructura de `.railway/`?) y como «fallo» cambia el resultado tanto como el dato.
- **Historia reescrita**: al volver a registrar commits (como el 2026-08-28) se pierde el inicio fiable del plazo de entrega.
- **Lo que mide un entorno único**: hay un solo entorno de producción en Railway; un cambio de configuración de la plataforma no deja commit y quedaría sin medir.

## Resumen de lo que queda abierto

- Supervivencia y retrabajo: calculados, con las cifras de arriba y sus límites.
- DORA: 0 de 5 calculables hoy. Los datos que faltan son de operación (despliegues e incidentes) y pasan por quien administra Railway y quien atiende los incidentes; ninguno es del historial de git.
