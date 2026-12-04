# Karpathy's LLM Wiki as a Personal Assistant: Design, Implementation and a Six-Month Field Study

🇬🇧 English · [🇪🇸 Español](#-español)

> **Status:** research in progress. No files published yet. This page describes the study and what will be released.

**This project comes from a data science student applying the scientific method to his own assistant: questions set in advance, weekly metrics and six months of measurement on a real job with real data.**

## Abstract
This is an applied research project on **Andrej Karpathy's *LLM Wiki* pattern**: a large language model that builds and maintains its own knowledge base as plain Markdown files, instead of rediscovering everything in every conversation. The question is whether this pattern, extended with a gradual learning loop, can work as a **personal work assistant** in a real job, and how much it actually helps.

**About the author and the audience:** I do program (I study it at university), but the assistant is designed so that **people who do not program can also use it**: it is set up and maintained by talking to the AI, not by writing code.

**Why this study:** the idea came up on **11 November 2026**: a "digital backup" of work for an AI, a library where everything is saved and kept up to date, so that nothing is lost and you don't need new skills or prompts every time. Most people are **not yet aware of the long-term impact** of giving an AI a memory like this, nor of how important it is to **measure it with a real study** instead of judging it by first impressions.

Since then I designed and implemented the system with Claude. For the next five months I will use it every day in a real job, **measuring and correcting it**, to complete half a year of work. All work data is private; only the method and the results will be shared.

## What makes this study different
Other people have already used Karpathy's LLM Wiki in real settings and written about it, but almost always as **programmers** or as **technical benchmarks**. This study is aimed at a **general audience**: the key is that it can also be used by **someone who does not program**, in an ordinary job. That opens it to many more people and many more niches, not only those who work in technology, and helps bring AI to a wider public. That is why it is measured in a common, everyday job, over six months announced in advance.

- **Fully auditable:** the whole process is versioned in Git, with dates (every change to rules, skills and pages), and all the data are kept, so the study can be audited and re-analysed later with new questions. This is what gives it credibility.

## Research questions
Version 2, **frozen on 2 Dec 2026** so they do not change halfway through the study. In months 3 and 6 the full record will be checked for further *exploratory* questions (each with its date), without changing these six.
1. **Does memory learn once?** Do repeated corrections and the use of outdated rules go down over time?
2. **Does the system keep itself healthy?** Do the guardrails (weekly improvement scan and coherence check) catch real problems and useful improvements without breaking what already works?
3. **Does it really save time?** Measured time compared with the time the user believes it saves.
4. **Does it improve quality and prevent errors?** Deliverables right the first time, rounds of correction, errors caught before going out, tasks that slipped.
5. **How much does it cost to maintain?** Does the share of time spent on the system itself go down compared with useful work?
6. **What happens to the person?** Pressure, mood, learning and dependence (personal data stay private; at most, anonymous trends are published).

## Implementation
- **Three layers (Karpathy):** raw sources → wiki pages maintained by the LLM → a schema file with the rules.
- **Git as memory and undo:** every change is versioned and reversible.
- **Instructions in three levels (since 2 Dec 2026):** a very short schema file loaded in every conversation (one line per rule); a separate file with the full text of every rule, read only when needed; and *skills* with step-by-step processes, loaded only when a task needs them. The always-loaded file went from about 14,700 to about 4,000 characters without losing any rule.
- **Repeated process → new skill:** the assistant spots processes that repeat and proposes them as skills; the user decides whether to save them.
- **Two automatic guardrails that never change anything on their own:** a weekly scan for improvements (web, forums, well-rated GitHub repositories) that only suggests, saying what improves, what gets worse and what changes; and a coherence check every two weeks that only warns (see below).
- **Extensions added in this project:**
  - gradual review of the knowledge base through concrete questions inside normal work;
  - "context is not a rule": only the user turns context into fixed rules;
  - the human stays in charge: nothing is sent on the user's behalf, company tools are read-only, analyses are defined by the user;
  - a separate page of "what matters" for each part of the work, learned over time;
  - a single **starter file** that lets an LLM interview a new user and build their own assistant from scratch.

## Rules and how memory gets corrected
One of the main lines of the project: an assistant is only useful long-term if a correction made once is not needed again. These are the mechanisms being tested:
- **Two memory layers, corrected together:** a short memory of preferences and a detailed wiki. When the user corrects something, the change goes into both and, if it is a rule, into the schema file.
- **Rules have an explicit status:** what the user explains is *context*; it only becomes a *fixed rule* when the user says so. Each rule is dated and says where it came from.
- **A rule hierarchy and contradiction sweeps:** the requirements of whoever sets them go first and override the rest; when a new rule arrives, older pages that contradict it are fixed, not left side by side.
- **What others expect vs. how others work:** the assistant learns what other people ask of the user, without copying their own style or habits.
- **Formats fixed from an approved example**, not from a description: once the user approves a real deliverable, it becomes the template.
- **Targeted edits:** when a text needs a change, only that small part is rewritten and the rest is kept, checking that the whole still makes sense, as a person would do, instead of redoing everything.
- **Gradual review inside normal work:** after each task that touches the wiki, one or two concrete questions about a precise point, so that wrong or outdated knowledge is corrected little by little.
- **One rule, all its copies changed together:** when a rule changes, its line in the short file, its full text and any skill or template that uses it are updated at once; if a skill and the wiki disagree, the last thing the user said wins, and the assistant warns and fixes both.
- **Coherence guardrail (every two weeks):** checks for contradictions, duplicated or outdated rules, growth of the always-loaded file and broken links. It only warns: for each problem it gives the positives and the risks of changing it, and whether it is worth it; the user decides.
- **Measured directly:** the weekly *repeated corrections* metric (the same thing corrected twice) and the uses of outdated rules show whether these mechanisms work.

## Method (six months)
The study design follows data-science logic: hypothesis → metrics → measurement → review.
- **Month 1 (done):** design, implementation, first formats and rules. Baseline.
- **Months 2–6:** daily use in a real job, with weekly metrics:
  - deliverables right the first time and rounds of correction per deliverable;
  - repeated corrections and uses of outdated rules (memory failures);
  - errors caught in time and tasks that slipped;
  - guardrail warnings and suggestions, how many the user accepts and how many changes had to be undone;
  - size of what is loaded in every conversation and number of skills;
  - time with the assistant.
- **Time, measured and perceived:** measured from the timestamps of Git commits and log entries (a lower-bound estimate), always compared with the user's own estimate.
- **Before and after every major change** to the system (for example, the short schema file and skills of 2 Dec): the two weeks before are compared with the two weeks after.
- **Aggregate data published at the end:** anonymised weekly tables, not only conclusions.
- **Limitations stated up front:** a single user, no control group; measured time misses work done outside the conversation, and perceived time is self-reported.

## Expected outputs
- An honest case study with the results, including what did not work.
- If the results are good and there is interest: an **open-source release** of the starter file, templates and lessons learned, fully anonymised (no work, company or personal data).

Follow the repository to see the progress.

## Progress log
Updated weekly (Friday evenings). Only method and aggregate results; no work data.

| Week | Update |
|---|---|
| Week 1 · 4 Dec 2026 | Method: new three-level architecture (very short schema file + full rules file + skills that load only when needed; the always-loaded file shrank from ~14,700 to ~4,000 characters and is already just over its 4,000 target), plus a weekly improvement scan that only suggests and a coherence guardrail every two weeks that only warns. Rules and memory: every copy of a rule now changes together and, in a clash, the user's latest word wins; research questions expanded to six and frozen on 2 Dec, with time now measured from Git and log timestamps as well as perceived. Provisional metrics from the evidence log (the weekly table closes on Sunday): 7 errors caught before going out, 0 repeated corrections logged, 1 assistant error caught by the user, deliverables with corrections took 2–4 rounds; first time measurement ≈ 22.5 h with the assistant from 15 Nov to 1 Dec (lower bound). |
| Week 0 · 29 Nov 2026 | Month 1 closed: system designed and implemented. In place: new rules and new ways of correcting memory (two layers corrected together, context vs. fixed rule, rule hierarchy and contradiction sweeps, formats fixed from approved examples, gradual review with concrete questions), per-area "what matters" pages, metrics folder and starter file in place. Baseline: a full report used to take several hours. Measurement starts now. |

---

## 🇪🇸 Español

# El LLM Wiki de Karpathy como asistente personal: diseño, implementación y un estudio de campo de seis meses

> **Estado:** investigación en curso. Todavía no hay archivos publicados. Esta página describe el estudio y lo que se publicará.

**Este proyecto nace desde el perfil de un estudiante de ciencia de datos que aplica el método científico a su propio asistente: preguntas fijadas de antemano, métricas semanales y seis meses de medición sobre un trabajo real con datos reales.**

## Resumen
Este es un proyecto de investigación aplicada sobre el **patrón *LLM Wiki* de Andrej Karpathy**: un modelo de lenguaje que construye y mantiene su propia base de conocimiento en archivos de texto (Markdown), en vez de redescubrirlo todo en cada conversación. La pregunta es si este patrón, ampliado con un ciclo de aprendizaje gradual, puede funcionar como **asistente personal de trabajo** en un trabajo real, y cuánto ayuda de verdad.

**Sobre el autor y para quién es:** sí programo (lo estudio en la universidad), pero el asistente está pensado para que **también lo pueda usar alguien que no programa**: se monta y se mantiene hablando con la IA, no escribiendo código.

**Por qué este estudio:** la idea surgió el **11 de noviembre de 2026**: un "respaldo digital" del trabajo para una IA, una biblioteca donde todo queda guardado y al día, para que no se pierda nada y no haga falta crear skills ni prompts nuevos cada vez. La mayoría de la gente **todavía no es consciente del impacto a largo plazo** de darle a una IA una memoria así, ni de lo importante que es **medirlo con un estudio real** en vez de juzgarlo por la primera impresión.

Desde entonces he diseñado e implementado el sistema con Claude. Durante los próximos cinco meses lo usaré cada día en un trabajo real, **midiéndolo y corrigiéndolo**, hasta completar medio año. Todos los datos del trabajo son privados; solo se compartirán el método y los resultados.

## En qué se diferencia este estudio
Otras personas ya han usado el LLM Wiki de Karpathy en contextos reales y lo han contado, pero casi siempre como **programadores** o como **pruebas técnicas**. Este estudio está pensado para un **público más generalista**: la clave es que lo pueda usar también **una persona que no programa**, en un trabajo corriente. Así llega a muchas más personas y a muchos más nichos, no solo a quienes se dedican a la tecnología, y ayuda a llevar la IA a un público mayor. Por eso se mide en un trabajo común, del día a día, durante seis meses anunciados desde el principio.

- **Se puede auditar:** todo el proceso queda versionado en Git, con fecha (cada cambio de reglas, skills y páginas), y se conservan todos los datos, así que el estudio se puede auditar y volver a analizar más adelante con preguntas nuevas. Esto es lo que le da credibilidad.

## Preguntas de investigación
Versión 2, **congeladas el 02-12-26** para que no cambien a mitad del estudio. En los meses 3 y 6 se revisará todo el registro para añadir preguntas *exploratorias* (cada una con su fecha), sin cambiar estas seis.
1. **¿La memoria aprende de una vez?** ¿Bajan con el tiempo las correcciones repetidas y el uso de reglas ya superadas?
2. **¿El sistema se mantiene sano solo?** ¿Los guardarraíles (escaneo semanal de mejoras y revisión de coherencia) detectan problemas reales y mejoras útiles sin romper lo que ya funciona?
3. **¿Ahorra tiempo de verdad?** Tiempo medido frente al tiempo que el usuario cree que ahorra.
4. **¿Mejora la calidad y evita errores?** Entregas a la primera, rondas de corrección, errores detectados antes de salir, tareas que se escapan.
5. **¿Cuánto cuesta mantenerlo?** ¿Baja la parte del tiempo que se va en el propio sistema frente al trabajo útil?
6. **¿Qué le pasa a la persona?** Presión, ánimo, aprendizaje y dependencia (los datos personales son privados; como mucho se publican tendencias anónimas).

## Implementación
- **Tres capas (Karpathy):** fuentes en bruto → páginas de wiki que mantiene el modelo → un archivo de esquema con las reglas.
- **Git como memoria y como "deshacer":** cada cambio queda versionado y se puede revertir.
- **Instrucciones en tres niveles (desde el 02-12-26):** un archivo de esquema muy corto que se carga en cada conversación (una línea por regla); un archivo aparte con el texto completo de cada regla, que solo se lee cuando hace falta; y *skills* con los procesos paso a paso, que solo se cargan cuando una tarea las necesita. El archivo que se carga siempre pasó de unos 14.700 a unos 4.000 caracteres sin perder ninguna regla.
- **Proceso repetido → skill nueva:** el asistente detecta los procesos que se repiten y los propone como skills; el usuario decide si se guardan.
- **Dos guardarraíles automáticos que nunca cambian nada por su cuenta:** un escaneo semanal de mejoras (web, foros y repositorios de GitHub bien valorados) que solo sugiere, diciendo qué mejora, qué empeora y qué cambia; y una revisión de coherencia cada dos semanas que solo avisa (ver abajo).
- **Ampliaciones de este proyecto:**
  - revisión gradual de la base de conocimiento con preguntas concretas dentro del trabajo normal;
  - "el contexto no es una regla": solo el usuario convierte el contexto en reglas fijas;
  - la persona manda: nada se envía en su nombre, las herramientas de la empresa son solo de lectura y los análisis los define el usuario;
  - una página de "lo que importa" para cada parte del trabajo, aprendida con el tiempo;
  - un único **archivo de arranque** que permite a un modelo entrevistar a un usuario nuevo y montarle su propio asistente desde cero.

## Las reglas y cómo se corrige la memoria
Una de las líneas principales del proyecto: un asistente solo sirve a largo plazo si una corrección hecha una vez no hace falta repetirla. Estos son los mecanismos que se prueban:
- **Dos capas de memoria que se corrigen a la vez:** una memoria corta de preferencias y una wiki detallada. Cuando el usuario corrige algo, el cambio va a las dos y, si es una regla, al archivo de esquema.
- **Las reglas tienen un estado claro:** lo que el usuario explica es *contexto*; solo pasa a ser *regla fija* cuando él lo dice. Cada regla lleva fecha y de dónde sale.
- **Jerarquía de reglas y limpieza de contradicciones:** las exigencias de quien las marca van primero y mandan sobre el resto; cuando llega una regla nueva, se corrigen las páginas antiguas que la contradicen, en vez de dejarlas convivir.
- **Lo que otros esperan frente a cómo trabajan otros:** el asistente aprende lo que otras personas piden al usuario, sin copiar su estilo ni sus costumbres.
- **Formatos fijados a partir de un ejemplo aprobado**, no de una descripción: cuando el usuario da por buena una entrega real, esa pasa a ser la plantilla.
- **Retoques precisos:** cuando un texto necesita un cambio, se reescribe solo esa pequeña parte y se mantiene el resto, comprobando que todo siga teniendo sentido, como lo haría una persona, en vez de rehacerlo entero.
- **Revisión gradual dentro del trabajo normal:** después de cada tarea que toca la wiki, una o dos preguntas concretas sobre un punto preciso, para corregir poco a poco lo que esté mal o desactualizado.
- **Una regla, todas sus copias a la vez:** cuando cambia una regla, se actualizan a la vez su línea en el archivo corto, su texto completo y cualquier skill o plantilla que la use; si una skill y la wiki no coinciden, manda lo último que dijo el usuario, y el asistente avisa y corrige las dos.
- **Guardarraíl de coherencia (cada dos semanas):** busca contradicciones, reglas repetidas o superadas, crecimiento del archivo que se carga siempre y enlaces rotos. Solo avisa: de cada problema da lo positivo y los peligros de cambiarlo, y si merece la pena; decide el usuario.
- **Se mide directamente:** la métrica semanal de *correcciones repetidas* (corregir dos veces lo mismo) y el uso de reglas superadas dicen si estos mecanismos funcionan.

## Método (seis meses)
El diseño del estudio sigue la lógica de la ciencia de datos: hipótesis → métricas → medición → revisión.
- **Mes 1 (hecho):** diseño, implementación, primeros formatos y reglas. Punto de partida.
- **Meses 2 a 6:** uso diario en un trabajo real, con métricas semanales:
  - entregas que salen a la primera y rondas de corrección por entrega;
  - correcciones repetidas y uso de reglas superadas (fallos de memoria);
  - errores detectados a tiempo y tareas que se escapan;
  - avisos y sugerencias de los guardarraíles, cuántas acepta el usuario y cuántos cambios hubo que deshacer;
  - tamaño de lo que se carga en cada conversación y número de skills;
  - tiempo con el asistente.
- **Tiempo medido y tiempo percibido:** se mide con la hora de los commits de Git y de las entradas del registro (una estimación por lo bajo) y siempre se compara con la estimación del propio usuario.
- **Antes y después en cada cambio grande** del sistema (por ejemplo, el archivo de esquema corto y las skills del 02-12): se comparan las dos semanas anteriores con las dos siguientes.
- **Datos agregados publicados al final:** tablas semanales anonimizadas, no solo conclusiones.
- **Limitaciones dichas desde el principio:** un solo usuario, sin grupo de comparación; el tiempo medido no cuenta lo que se hace fuera de la conversación y el tiempo percibido es una estimación propia.

## Lo que se publicará
- Un caso de estudio honesto con los resultados, incluido lo que no funcionó.
- Si los resultados son buenos y hay interés: una **publicación en código abierto** del archivo de arranque, las plantillas y las lecciones aprendidas, totalmente anonimizada (sin datos del trabajo, de empresas ni de personas).

Sigue el repositorio para ver cómo avanza.

## Registro de avance
Se actualiza cada semana (los viernes por la tarde). Solo método y resultados agregados; ningún dato del trabajo.

| Semana | Avance |
|---|---|
| Semana 1 · 4 dic 2026 | Método: nueva arquitectura en tres niveles (archivo de esquema muy corto + archivo con las reglas completas + skills que solo se cargan cuando hacen falta; el archivo que se carga siempre bajó de ~14.700 a ~4.000 caracteres y ya está justo por encima de su objetivo de 4.000), más un escaneo semanal de mejoras que solo sugiere y un guardarraíl de coherencia cada dos semanas que solo avisa. Reglas y memoria: todas las copias de una regla cambian ya a la vez y, si chocan, manda lo último que dijo el usuario; las preguntas de investigación pasan a seis y se congelan el 02-12, y el tiempo ahora se mide con la hora de Git y del registro, además del percibido. Métricas provisionales del registro de evidencias (la tabla semanal se cierra el domingo): 7 errores detectados antes de salir, 0 correcciones repetidas registradas, 1 error del asistente detectado por el usuario y las entregas con correcciones necesitaron de 2 a 4 rondas; primera medición de tiempo ≈ 22,5 h con el asistente del 15-11 al 01-12 (por lo bajo). |
| Semana 0 · 29 nov 2026 | Cerrado el mes 1: sistema diseñado e implementado. En marcha: reglas nuevas y nuevas formas de corregir la memoria (dos capas que se corrigen a la vez, contexto frente a regla fija, jerarquía de reglas y limpieza de contradicciones, formatos fijados con ejemplos aprobados y revisión gradual con preguntas concretas), las páginas de "lo que importa" de cada parte del trabajo, la carpeta de métricas y el archivo de arranque. Punto de partida: un informe completo llevaba varias horas. Empieza la medición. |
