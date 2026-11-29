# Karpathy's LLM Wiki as a Personal Assistant: Design, Implementation and a Six-Month Field Study

🇬🇧 English · [🇪🇸 Español](#-español)

> **Status:** research in progress. No files published yet. This page describes the study and what will be released.

## Abstract
This is an applied research project on **Andrej Karpathy's *LLM Wiki* pattern**: a large language model that builds and maintains its own knowledge base as plain Markdown files, instead of rediscovering everything in every conversation. The question is whether this pattern, extended with a gradual learning loop, can work as a **personal work assistant** in a real job, and how much it actually helps.

**About the author and the audience:** I do program (I study it at university), but the assistant is designed so that **people who do not program can also use it**: it is set up and maintained by talking to the AI, not by writing code.

**Why this study:** the idea came up on **11 November 2026**: a "digital backup" of work for an AI, a library where everything is saved and kept up to date, so that nothing is lost and you don't need new skills or prompts every time. Most people are **not yet aware of the long-term impact** of giving an AI a memory like this, nor of how important it is to **measure it with a real study** instead of judging it by first impressions.

Since then I designed and implemented the system with Claude. For the next five months I will use it every day in a real job, **measuring and correcting it**, to complete half a year of work. All work data is private; only the method and the results will be shared.

## What makes this study different
Other people have already used Karpathy's LLM Wiki in real settings and written about it, but almost always as **programmers** or as **technical benchmarks**. This study is aimed at a **general audience**: the key is that it can also be used by **someone who does not program**, in an ordinary job. That opens it to many more people and many more niches, not only those who work in technology, and helps bring AI to a wider public. That is why it is measured in a common, everyday job, over six months announced in advance.

## Research questions
1. Can the LLM Wiki pattern serve as long-term memory for a personal work assistant, in a way that works both for people who program and for people who do not?
2. Does a **gradual learning loop** (the assistant asks one or two concrete questions after each task, and treats what it is told as context unless the user declares it a fixed rule) reduce corrections over time?
3. How much does it change the quality and the time of real deliverables?

## Implementation
- **Three layers (Karpathy):** raw sources → wiki pages maintained by the LLM → a schema file with the rules.
- **Git as memory and undo:** every change is versioned and reversible.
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
- **Measured directly:** the weekly *repeated corrections* metric (the same thing corrected twice) shows whether these mechanisms work.

## Method (six months)
- **Month 1 (done):** design, implementation, first formats and rules. Baseline.
- **Months 2–6:** daily use in a real job, with weekly metrics:
  - deliverables right the first time;
  - rounds of correction per deliverable;
  - repeated corrections (memory failures);
  - errors caught in time;
  - tasks that slipped;
  - time per task, before vs. after (user estimate).
- **Limitations stated up front:** a single user, no control group, time figures are self-reported.

## Expected outputs
- An honest case study with the results, including what did not work.
- If the results are good and there is interest: an **open-source release** of the starter file, templates and lessons learned, fully anonymised (no work, company or personal data).

Follow the repository to see the progress.

## Progress log
Updated weekly (Friday evenings). Only method and aggregate results; no work data.

| Week | Update |
|---|---|
| Week 0 · 29 Nov 2026 | Month 1 closed: system designed and implemented. In place: new rules and new ways of correcting memory (two layers corrected together, context vs. fixed rule, rule hierarchy and contradiction sweeps, formats fixed from approved examples, gradual review with concrete questions), per-area "what matters" pages, metrics folder and starter file in place. Baseline: a full report used to take several hours. Measurement starts now. |

---

## 🇪🇸 Español

# El LLM Wiki de Karpathy como asistente personal: diseño, implementación y un estudio de campo de seis meses

> **Estado:** investigación en curso. Todavía no hay archivos publicados. Esta página describe el estudio y lo que se publicará.

## Resumen
Este es un proyecto de investigación aplicada sobre el **patrón *LLM Wiki* de Andrej Karpathy**: un modelo de lenguaje que construye y mantiene su propia base de conocimiento en archivos de texto (Markdown), en vez de redescubrirlo todo en cada conversación. La pregunta es si este patrón, ampliado con un ciclo de aprendizaje gradual, puede funcionar como **asistente personal de trabajo** en un trabajo real, y cuánto ayuda de verdad.

**Sobre el autor y para quién es:** sí programo (lo estudio en la universidad), pero el asistente está pensado para que **también lo pueda usar alguien que no programa**: se monta y se mantiene hablando con la IA, no escribiendo código.

**Por qué este estudio:** la idea surgió el **11 de noviembre de 2026**: un "respaldo digital" del trabajo para una IA, una biblioteca donde todo queda guardado y al día, para que no se pierda nada y no haga falta crear skills ni prompts nuevos cada vez. La mayoría de la gente **todavía no es consciente del impacto a largo plazo** de darle a una IA una memoria así, ni de lo importante que es **medirlo con un estudio real** en vez de juzgarlo por la primera impresión.

Desde entonces he diseñado e implementado el sistema con Claude. Durante los próximos cinco meses lo usaré cada día en un trabajo real, **midiéndolo y corrigiéndolo**, hasta completar medio año. Todos los datos del trabajo son privados; solo se compartirán el método y los resultados.

## En qué se diferencia este estudio
Otras personas ya han usado el LLM Wiki de Karpathy en contextos reales y lo han contado, pero casi siempre como **programadores** o como **pruebas técnicas**. Este estudio está pensado para un **público más generalista**: la clave es que lo pueda usar también **una persona que no programa**, en un trabajo corriente. Así llega a muchas más personas y a muchos más nichos, no solo a quienes se dedican a la tecnología, y ayuda a llevar la IA a un público mayor. Por eso se mide en un trabajo común, del día a día, durante seis meses anunciados desde el principio.

## Preguntas de investigación
1. ¿Puede el patrón LLM Wiki servir como memoria a largo plazo de un asistente personal de trabajo, de forma que funcione tanto para quien programa como para quien no programa?
2. ¿Un **ciclo de aprendizaje gradual** (el asistente hace una o dos preguntas concretas después de cada tarea y trata lo que se le cuenta como contexto, salvo que el usuario diga que es regla fija) reduce las correcciones con el tiempo?
3. ¿Cuánto cambia la calidad y el tiempo de las entregas reales?

## Implementación
- **Tres capas (Karpathy):** fuentes en bruto → páginas de wiki que mantiene el modelo → un archivo de esquema con las reglas.
- **Git como memoria y como "deshacer":** cada cambio queda versionado y se puede revertir.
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
- **Se mide directamente:** la métrica semanal de *correcciones repetidas* (corregir dos veces lo mismo) dice si estos mecanismos funcionan.

## Método (seis meses)
- **Mes 1 (hecho):** diseño, implementación, primeros formatos y reglas. Punto de partida.
- **Meses 2 a 6:** uso diario en un trabajo real, con métricas semanales:
  - entregas que salen a la primera;
  - rondas de corrección por entrega;
  - correcciones repetidas (fallos de memoria);
  - errores detectados a tiempo;
  - tareas que se escapan;
  - tiempo por tarea, antes frente a después (estimación del usuario).
- **Limitaciones dichas desde el principio:** un solo usuario, sin grupo de comparación, y los tiempos son estimaciones propias.

## Lo que se publicará
- Un caso de estudio honesto con los resultados, incluido lo que no funcionó.
- Si los resultados son buenos y hay interés: una **publicación en código abierto** del archivo de arranque, las plantillas y las lecciones aprendidas, totalmente anonimizada (sin datos del trabajo, de empresas ni de personas).

Sigue el repositorio para ver cómo avanza.

## Registro de avance
Se actualiza cada semana (los viernes por la tarde). Solo método y resultados agregados; ningún dato del trabajo.

| Semana | Avance |
|---|---|
| Semana 0 · 29 nov 2026 | Cerrado el mes 1: sistema diseñado e implementado. En marcha: reglas nuevas y nuevas formas de corregir la memoria (dos capas que se corrigen a la vez, contexto frente a regla fija, jerarquía de reglas y limpieza de contradicciones, formatos fijados con ejemplos aprobados y revisión gradual con preguntas concretas), las páginas de "lo que importa" de cada parte del trabajo, la carpeta de métricas y el archivo de arranque. Punto de partida: un informe completo llevaba varias horas. Empieza la medición. |
