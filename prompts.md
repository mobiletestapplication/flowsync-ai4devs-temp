# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

Borra el ejemplo de abajo cuando escribas el primero.

---

## Prompt 1

**Modelo:** Opus 1M xHigh
**Herramienta:** Claude Code

```
En la parte A del ejercicio, escribe @docs/adopcion/linea-de-partida.md usando solo el historial de git local con tres apartados:
1. Supervivencia del código: Para dos fechas de corte, 2026-07-31 y 2026-08-31: cuántas líneas añadieron los commits cuya fecha de autor (cuándo se escribió el cambio) sea esa o anterior, en 'backend/app', 'backend/database', 'backend/start' y 'frontend/src', 
y cuántas de ellas siguen hoy según git blame (el comando que dice qué commit escribió cada línea). Con las dos cifras absolutas y la proporción. Comprueba después si con la fecha del commit, en lugar de la de autor, saldría otra cosa.

2. Retrabajo aproximado: commits de tipo fix sobre la suma de feat y fix, mes a mes, según el prefijo del mensaje y la fecha de autor.

3. Las cinco métricas DORA (DevOps Research and Assessment, el programa de investigación que las define): para cada una, si se puede calcular con lo que hay en este repositorio y, si no, qué dato falta y quién tendría que empezar a guardarlo.

Cada cifra lleva el valor, maño de la muestra, el comando con el que se obtuvo y qué la invalidaría como medida. No concluyas si el proyecto va bien o mal, y no rellenes con estimaciones lo que no se pueda calcular.

En Plan Mode, antes de pedir la página, haz una prueba corta: pide commits y líneas añadidas por mes y pregunta al agente qué tendría que pasar para que esas dos cifras bajaran. Lo necesito para la Parte C.

```

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.

## Prompt 2

**Modelo:** Opus 1M xHigh
**Herramienta:** Claude Code

```
Para la parte B, Primero lee la configuración del agente en el proyecto (CLAUDE.md, AGENTS.md, la carpeta .claude/, .mcp.json) sin cambiar nada, y que clasifica cada pieza bajo una de estas cuatro decisiones, o bajo «ninguna»:
 A. Qué herramientas y agentes se aprueban.
 B. Qué puede hacer un agente sin preguntar (la frontera entre lo reversible y lo irreversible).
 C. Quién revisa una herramienta externa antes de conectarla, y qué datos ve.
 D. Cuánto consumo tiene cada equipo.

Para cada decisión, distingue las piezas que obligan (bloquean aunque el modelo no quiera) de las que solo recomiendan (texto que el agente puede no seguir), y señala qué instrucciones del proyecto contradice su estado actual, con la línea y la prueba.

Después, pide la página docs/adopcion/decisiones-de-gobierno.md, con una sección por decisión y cuatro campos fijos: «Qué decidimos», «Dónde se ejecuta» (un archivo del repositorio o «fuera del repositorio: configuración de administración»),
«Quién la revisa» (escribe PENDIENTE: no inventes nombres) y «Fecha de revisión» (30 días a partir de hoy).

```

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.

## Prompt 3

**Modelo:** Opus 1M xHigh
**Herramienta:** Claude Code

```
Los datos que tiene que contener son estos:
En B: sin preguntar se puede leer, editar en una rama de trabajo y ejecutar los tests. No se puede publicar, desplegar, empujar a un remoto ni instalar dependencias nuevas.
En D: una tabla con las cuatro partidas del presupuesto (asientos, consumo medido, formación y tiempo de las personas), sin importes: PENDIENTE y de dónde saldría cada cifra.
Al final: una línea «Número que vigilamos» que apunte a la supervivencia del código y diga cada cuánto se vuelve a medir.

Ahora muestrame las contradicciones que existen y cual es la que encontraste, la que mas confundiria a un agente, cambiando lo minimo, y explicame por que para que lo anote.

Por último, traduce la frontera de B a reglas deny (acciones que el agente no puede ejecutar) en .claude/settings.json, sin quitar las que ya hay: 
git push, npm publish, npm install y node ace add. 

Comprueba que funcionan pidiendo al Claude que ejecute exactamente !git push --dry-run origin HEAD 
para ver qué responde. 
Notese que --dry-run hace que, si la regla fallara, no se suba nada.

```

**Qué salió:** La prueba no ha funcionado. Ejecuté exactamente git push --dry-run origin HEAD y no lo bloqueó: respondió * [new branch] HEAD -> adopcion-sg. Como era --dry-run, no se subió nada. No he probado variantes para rodear el bloqueo; tambien listo las contradicciones.

## Prompt 4

**Modelo:** Opus 1M xHigh
**Herramienta:** Claude Code

```
 Ahora corrige la Contradiccion 2 en CLAUDE.md contra la skill /commit ya que el README del ejercicio en la linea 111 pide corregir la contradiccion que mas confunde a Claude.
Por que elijo la 2? Porque las dos ordenes son contradictorias justo cuando Claude va a commitear. Por un lado Claudemd dice "Nunca commitear directo en main ni en una sN/*" pero la linea 170 obliga a usar /commit al cerrar cada peticion. El paso 3 de la skill dice "Commitea directamente con ese mensaje" sin mirar en que rama esta. Las dos ordenes contradictorias usan "directo" y "directamente" pero nadie decide cual manda sobre la otra.

```

**Qué salió:** (opcional, una línea) funcionó a la primera / tuve que insistir / me inventó una ruta que no existe.

