# Karpathy's LLM Wiki as a Personal Assistant: Design, Implementation and a Six-Month Field Study

🇬🇧 English · [🇪🇸 Español](#-español)

> **Status:** research in progress (29 Nov 2026 to the end of May 2027). Progress and aggregate data are published here as the work goes, every week.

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

## Exploratory questions
Approved on **7 Dec 2026**, earlier than planned, after a field review of recent research and of forums where people use the LLM Wiki. They do not replace the six frozen questions above: they target what research and long-term users leave open, and they are answered with data from real work as the study goes. Behind all of them: benchmarks miss the scattered, implicit dependencies of each user's real long-term use ([ContextWeave, Aug 2026](https://www.alphaxiv.org/abs/2608.04830)). **Question numbers are never reused:** a retired question keeps its number and its reason.

### Active (11)
| Question | Why | Open question it answers | Status · latest aggregate data |
|---|---|---|---|
| **P3 · Drift:** how much does the wiki deteriorate in six months, and what keeps it healthy? | The failure long-term users report most: silent contradictions, stale and orphan pages, a log that never reaches the pages | How to keep memory up to date ([Anthropic, Nov 2026](https://anthropic.com/engineering/components-of-agent-memory)); selective forgetting ([MemoryAgentBench, ICLR 2026](https://arxiv.org/abs/2507.05257)); a stale wiki reads as confident misinformation (Nate Jones, 2026) | In progress since late Nov · 24 Dec check: 0 broken links, 0 orphan pages |
| **P4 · Source and contradictions:** does recording source and date, and keeping both versions instead of overwriting, prevent errors? | In forum reports, overwriting a contradiction erased the earlier reasoning | Record how you learned that something is true ([Anthropic, Nov 2026](https://anthropic.com/engineering/components-of-agent-memory)) | Planned · no data yet |
| **P5 · Rules that get followed:** when a rule keeps being broken, what works best: trimming it, moving it into a skill, or turning it into an automatic check? | Compliance drops as rules pile up; practitioners trim rules or turn them into checks | How many instructions can a model follow? ([IFScale, NeurIPS 2025](https://arxiv.org/abs/2507.11538)) | In progress (size of the always-loaded file tracked since 6 Dec) · 11 Dec: 4,067 characters, just above the 4,000 target; 24 Dec (new architecture): 1,367, plus 6,812 for the light router read at every start |
| **P6 · Do big reorganisations lose detail?** | Rewriting everything at once loses detail; in forums, a migration lost a field | Context collapse ([ACE, ICLR 2026](https://arxiv.org/abs/2510.04618)) | Planned · first case: the 7 Dec merge of all checks; the three reviews afterwards found 3 broken anchors and 2 rule nuances that had been left out, all fixed (fixed-fact test not run yet) |
| **P7 · Skills built with the person or by the agent alone?** | Here every skill is built with the user | Curated skills add +16.2 points on average, self-generated ones −1.3 ([SkillsBench, 2026](https://arxiv.org/abs/2602.12670)) | Planned · no data yet |
| **P9 · Sycophancy and judgement:** does memory make the assistant agree more, and does the wiki hold the person's judgement or the AI's interpretation? | Memory increases the tendency to agree; does the reader get your understanding or the AI's? | [CHI 2026](https://arxiv.org/abs/2509.12517); [Writer, Jun 2026](https://arxiv.org/abs/2606.10949); Nate Jones (2026) | Planned · no data yet |
| **P10 · Is a wiki fed by emails and messages safe?** | Memory poisoning only needs to get in once. Defences: raw sources untouched, only what the person says is saved, the person approves every push | [Memory poisoning attacks, Jun 2026](https://arxiv.org/abs/2606.04329) | Planned (one controlled test with a fake example message, no real data) |
| **P11 · Delegating as a scaffold or as a substitute?** | Refines frozen question 6 | Autonomous vs. dependent delegation ([Frontiers in Psychology, 2026](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2026.1878629/full)) | In progress (monthly test) · no data yet |
| **P12 · Scale:** what happens going from about 150 pages to more than 300? | The wiki is right at the size where others say the index stops working | The index breaks down around 100–200 pages (comments on [Karpathy's gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)) | In progress · baseline 6 Dec: 137 pages, 643 links; 24 Dec: 275 pages (224 without raw sources) and 1,534 links; growth warning fired |
| **P13 · Real cost:** how much does it cost to maintain, in tokens and in the user's minutes, and is it worth it? | Cost does not disappear: it moves to every maintenance session and grows | "The cost moves" (DEV community, 2026) | In progress (computed every Friday) · week of 30 Nov: 22.1 h with the assistant, 29 % on wiki and study; week of 7 Dec (to Friday evening): 12.4 h, 47 %; week of 14 Dec (to Friday evening): 8.6 h, 19 %; week of 21 Dec (to Thursday evening): 24.6 h, 11 % |
| **P14 · Does a growing wiki make things up more?** | Nobody has answered it well | Comments on [Karpathy's gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Planned · no data yet |

### Retired (kept for the record)
- **P1 · Does compiling knowledge beat searching for it every time?** Retired 7 Dec: it needs a fixed test (the same questions in two conditions) that is not being run for now.
- **P2 · Does the system become an "experienced colleague"?** Retired 7 Dec: same reason as P1.
- **P8 · Does the "brain" still work if the agent changes?** Retired 7 Dec: the assistant is already agentic, so the agent matters less; it needed the same fixed test.

### How the questions emerged
- **2 Dec:** the six questions above are frozen; further questions would be added later as *exploratory*, each with its date.
- **7 Dec, morning:** a field review of the latest agent-memory research gives a first set of 11 exploratory questions (P1–P11). The idea of a monthly exam to measure three of them is parked.
- **7 Dec, midday:** after reviewing forums and long-term user reports (the hard part is keeping the wiki healthy: drift, contradictions, scale, cost, rules ignored, and almost nobody publishes long-term data from real use), P1, P2 and P8 are retired, P3, P4, P5 and P9 are reworded and P12, P13 and P14 are added: 11 active. The same day it is decided to publish as the work goes and to measure time every Friday.
- **Reformulating without deleting**, with the reason written down and the trace kept in Git, is itself a result of the study: the questions adapt as new information arrives.

## Implementation
- **Three layers (Karpathy):** raw sources → wiki pages maintained by the LLM → a schema file with the rules.
- **Git as memory and undo:** every change is versioned and reversible.
- **Instructions in three levels (since 2 Dec 2026):** a very short schema file loaded in every conversation (one line per rule); a separate file with the full text of every rule, read only when needed; and *skills* with step-by-step processes, loaded only when a task needs them. The always-loaded file went from about 14,700 to about 4,000 characters without losing any rule.
- **Repeated process → new skill:** the assistant spots processes that repeat and proposes them as skills; the user decides whether to save them.
- **All checks in a single evaluations skill (since 7 Dec 2026):** checks that used to live in five overlapping places were merged into one skill, ordered by frequency (on every save, at the end of every session, weekly, on the 1st and 15th of each month, and a weekly improvement scan of the web, forums and well-rated GitHub repositories). Each check states what it looks at and what it does not; if a new check comes in, another one goes out or is merged. They only flag: nothing changes unless the user decides.
- **Automatic check at the end of every session:** a read-only script looks for broken links, orphan pages, overdue tasks, a task open in one place and closed in another, the size of the always-loaded file and growth (+15 pages or +15 % links brings the coherence review forward). It shows only the top three doubts, ranked by urgency.
- **Version 2, "Onyx" (7 Dec 2026), the reliability version:** marked only after three reviews with different methods (exact links and references, a cold start, a rule-by-rule audit). Our version of the LLM Wiki is this managed layer around Karpathy's pattern.
- **Light start (since 9 Dec 2026):** the wiki was branched so that a new conversation reads less: a live task list plus archived branches, folders split by area with an index each, long pages summarised with a link to the detail, and the log summarised by stages with the full log archived untouched. Reading at startup went from 63 KB to 45 KB (−29 %).
- **Weekly review of past conversations (since 9 Dec 2026):** every seven days the assistant looks for extra rounds, repeated corrections and slow spots, and proposes two to four workflow improvements with the real example behind each one; it applies none of them on its own.
- **Mix of wiki experts, "MoWE" (only working wiki since 15 Dec 2026):** a light router reads first and decides which expert handles the task and which supporting experts and pages open with it; each expert has its own load list and opens nothing else without saying so. If two experts clash, the user's latest word wins. Tested against version 2 with the same tasks before the switch; version 2 is paused, identical and untouched. Since 21 Dec it is **version 3**: the skills were migrated into the experts and now only launch them. Since 23 Dec there are seven experts, one of them only for closing open threads.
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
- **Coherence review (1st and 15th of each month, or earlier if the wiki grows fast):** reads for contradictions, duplicated or outdated rules, figures that do not match, growth of the rules and of the log, and whether the skills still match the wiki. It only warns: for each problem it gives the positives and the risks of changing it, and whether it is worth it; the user decides.
- **Save checklist (since 7 Dec):** before saving anything, read the source, search the whole wiki for the same fact and update every copy (marking what is superseded), check dates and numbers against the source, and check that it fits the existing rules.
- **Context hygiene (since 9 Dec):** models tend to overwrite and blend concepts when they move a lot at once, so big changes are made step by step, text is moved verbatim (a summary links to the untouched detail), counts are taken before and after to show nothing was lost, nothing is deleted or closed without confirmation, and the result is reviewed twice with different methods.
- **False alarms as clues:** when a check flags something that turns out to be fine, the confusing wording that triggered it is rewritten so it does not snowball later.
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
- **Time, measured and perceived:** computed by the assistant every Friday with the same script, from the timestamps of Git commits and log entries (a lower-bound estimate), including the share spent on the wiki and the study itself; compared with the user's own estimate whenever he gives one.
- **Before and after every major change** to the system (for example, the short schema file and skills of 2 Dec): the two weeks before are compared with the two weeks after.
- **Published as the work goes, not at the end:** every week (Friday evening) the progress and the aggregate data are added here, until the six-month mark (end of May 2027); anonymised weekly figures, not only conclusions.
- **Limitations stated up front:** a single user, no control group; measured time misses work done outside the conversation, and perceived time is self-reported.

## Expected outputs
- An honest case study with the results, including what did not work.
- If the results are good and there is interest: an **open-source release** of the starter file, templates and lessons learned, fully anonymised (no work, company or personal data).

Follow the repository to see the progress.

## Progress log
Updated weekly (Friday evenings). Only method and aggregate results; no work data.

| Week | Update |
|---|---|
| Week 4 · 24 Dec 2026 | *(Published one day early because of Christmas.)* Method: the working wiki became version 3 on 21 Dec, once the four existing skills had been migrated into its experts in five short, checked phases; each skill is now only a launcher that opens its expert, so there are no longer two versions of the same process. The leftovers of the old two-wiki setup were removed (still in the Git history). A seventh expert was added on 23 Dec, only for closing open threads: something counts as closed when both the user and the assistant confirm it, not when it is merely done. Rules and memory: a coherence review requested by the user made the live task list lighter by moving text verbatim (90 open tasks before and after). The short preferences memory is now almost full, with repeated or superseded rules, and will be condensed with the user step by step. Metrics: the weekly table is still not filled; the evidence log has 3 entries, all from the last day, so they are not a weekly total: one assistant error (a comparison drawn from only part of the data) caught before it went out, because the user supplied a second view of the data, and two texts that needed about five versions each, mostly because of tone or a request not pinned down first. Time: 24.6 h with the assistant in 16 sessions (week incomplete, up to Thursday evening), of which ≈ 2.7 h (11 %) on the wiki and the study, the lowest share so far (previous week, up to Friday evening: 8.6 h, 19 %). |
| Week 3 · 18 Dec 2026 | Method: the architecture changed. A "mix of wiki experts" (MoWE), tested from 10 Dec, became the only working wiki on 15 Dec at the user's choice: a light router decides which expert opens, and each expert loads only the pages it needs. In the tests, the startup read was 54 % smaller than version 2 ("Onyx") and each task loaded 13–33 % less with no rule lost; one topic had no place on the map yet. Onyx is paused, kept identical and untouched. Rules and memory: a new rule was corrected the same day from "above the rest" to "extra care, but not above the rest", a targeted edit rather than a rewrite; scheduled tasks that still pointed to the paused wiki lost access and were rebuilt pointing only to the new one. Metrics: no new entries in the evidence log this week and the weekly table is still not filled. Time: 8.6 h with the assistant in 8 sessions (week incomplete, up to Friday evening; first week measured on the new wiki), of which ≈ 1.6 h (19 %) on the wiki and the study (previous week: 12.4 h, 47 %). |
| Week 2 · 11 Dec 2026 | Method: all checks merged into a single evaluations skill with a read-only automatic check at the end of every session and a growth warning; version 2 ("Onyx", the reliability version) marked on 7 Dec after three independent reviews; a lighter start on 9 Dec (wiki branched, log summarised with the full log archived untouched: −29 % read at startup); and 11 exploratory questions approved, published here as the work goes. Rules and memory: two repeated corrections on 6 Dec (a file and analyses nobody had asked for) became firmer rules (nothing without the user's approval), plus a save checklist (find and update every copy of a fact) and context hygiene for big changes (step by step, text moved verbatim, counts before and after). Provisional metrics from the evidence log (the weekly table is still not filled): no deliverable logged as right the first time, one needed about six versions because the request had not been pinned down first, 2 repeated corrections, 1 assistant error caught by the user, 3 broken anchors and 2 omitted rule nuances caught by the triple review, 0 tasks slipped (2 warnings: slower cold start, one context mix-up); time: 12.4 h with the assistant in 12 sessions (week incomplete, up to Friday evening), of which ≈ 5.8 h (47 %) on the wiki and the study (previous week: 22.1 h, 29 %). |
| Week 1 · 4 Dec 2026 | Method: new three-level architecture (very short schema file + full rules file + skills that load only when needed; the always-loaded file shrank from ~14,700 to ~4,000 characters and is already just over its 4,000 target), plus a weekly improvement scan that only suggests and a coherence guardrail every two weeks that only warns. Rules and memory: every copy of a rule now changes together and, in a clash, the user's latest word wins; research questions expanded to six and frozen on 2 Dec, with time now measured from Git and log timestamps as well as perceived. Provisional metrics from the evidence log (the weekly table closes on Sunday): 7 errors caught before going out, 0 repeated corrections logged, 1 assistant error caught by the user, deliverables with corrections took 2–4 rounds; first time measurement ≈ 22.5 h with the assistant from 15 Nov to 1 Dec (lower bound). |
| Week 0 · 29 Nov 2026 | Month 1 closed: system designed and implemented. In place: new rules and new ways of correcting memory (two layers corrected together, context vs. fixed rule, rule hierarchy and contradiction sweeps, formats fixed from approved examples, gradual review with concrete questions), per-area "what matters" pages, metrics folder and starter file in place. Baseline: a full report used to take several hours. Measurement starts now. |

---

## 🇪🇸 Español

# El LLM Wiki de Karpathy como asistente personal: diseño, implementación y un estudio de campo de seis meses

> **Estado:** investigación en curso (del 29-11-26 a finales de mayo de 2027). El avance y los datos agregados se publican aquí conforme se trabaja, cada semana.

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

## Preguntas exploratorias
Aprobadas el **07-12-26**, antes de lo previsto, tras una revisión a fondo de la investigación reciente y de los foros de quienes usan el LLM Wiki. No sustituyen a las seis preguntas congeladas de arriba: van a lo que la investigación y quienes lo usan a largo plazo dejan abierto, y se contestan con datos de un trabajo real conforme avanza el estudio. Detrás de todas: las pruebas repetidas no recogen las dependencias dispersas e implícitas del uso real a largo plazo de cada usuario ([ContextWeave, ago 2026](https://www.alphaxiv.org/abs/2608.04830)). **Los números de pregunta no se reutilizan:** una pregunta retirada conserva su número y su motivo.

### Activas (11)
| Pregunta | Por qué | Pregunta abierta que contesta | Estado · último dato agregado |
|---|---|---|---|
| **P3 · Deriva:** ¿cuánto se deteriora la wiki en seis meses y qué la mantiene sana? | Es el fallo que más cuentan quienes la usan a largo plazo: contradicciones silenciosas, páginas viejas y sueltas, un registro que no llega a las páginas | Cómo mantener la memoria al día ([Anthropic, nov 2026](https://anthropic.com/engineering/components-of-agent-memory)); olvido selectivo ([MemoryAgentBench, ICLR 2026](https://arxiv.org/abs/2507.05257)); una wiki vieja se lee como desinformación segura de sí misma (Nate Jones, 2026) | En marcha desde finales de nov · chequeo del 24-12: 0 enlaces rotos, 0 páginas sueltas |
| **P4 · Fuente y contradicciones:** ¿apuntar fuente y fecha, y guardar las dos versiones en vez de sobrescribir, evita errores? | En los foros, sobrescribir una contradicción borró el razonamiento anterior | Guardar cómo se supo que algo es cierto ([Anthropic, nov 2026](https://anthropic.com/engineering/components-of-agent-memory)) | Planteada · aún sin datos |
| **P5 · Reglas que se cumplen:** con una regla que se incumple, ¿qué funciona mejor: recortarla, pasarla a una skill o convertirla en comprobación automática? | Con muchas reglas el cumplimiento cae; quienes lo usan recortan reglas o las convierten en comprobaciones | ¿Cuántas instrucciones aguanta un modelo? ([IFScale, NeurIPS 2025](https://arxiv.org/abs/2507.11538)) | En marcha (tamaño del archivo que se carga siempre, medido desde el 06-12) · 11-12: 4.067 caracteres, justo por encima del objetivo de 4.000; 24-12 (arquitectura nueva): 1.367, más 6.812 del cerebro ligero que se lee en cada arranque |
| **P6 · ¿Las reorganizaciones grandes pierden detalle?** | Reescribir todo de golpe pierde detalle; en los foros, una migración perdió un campo | Colapso del contexto ([ACE, ICLR 2026](https://arxiv.org/abs/2510.04618)) | Planteada · primer caso: la unión de todas las comprobaciones del 07-12; las tres revisiones de después encontraron 3 anclas rotas y 2 matices de reglas que se habían quedado fuera, todo corregido (falta la prueba de datos fijos) |
| **P7 · ¿Skills hechas con la persona o por el agente solo?** | Aquí todas las skills se hacen con el usuario | Las curadas suman +16,2 puntos de media y las autogeneradas restan 1,3 ([SkillsBench, 2026](https://arxiv.org/abs/2602.12670)) | Planteada · aún sin datos |
| **P9 · Complacencia y criterio:** ¿la memoria hace que el asistente dé más la razón, y la wiki recoge el criterio de la persona o la interpretación de la IA? | La memoria aumenta la tendencia a dar la razón; ¿el lector recibe tu forma de entender o la de la IA? | [CHI 2026](https://arxiv.org/abs/2509.12517); [Writer, jun 2026](https://arxiv.org/abs/2606.10949); Nate Jones (2026) | Planteada · aún sin datos |
| **P10 · ¿Es segura una wiki que se alimenta de correos y mensajes?** | El envenenamiento de memoria solo necesita colarse una vez. Defensas: las fuentes en bruto no se tocan, solo se guarda lo que dice la persona y ella aprueba cada subida | [Ataques de envenenamiento de memoria, jun 2026](https://arxiv.org/abs/2606.04329) | Planteada (una prueba controlada con un mensaje falso de ejemplo, sin datos reales) |
| **P11 · ¿Se delega como andamio o como sustituto?** | Afina la pregunta 6 congelada | Delegación autónoma frente a dependiente ([Frontiers in Psychology, 2026](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2026.1878629/full)) | En marcha (prueba mensual) · aún sin datos |
| **P12 · Escala:** ¿qué pasa al pasar de unas 150 páginas a más de 300? | La wiki está justo en el tamaño en el que otros dicen que el índice deja de funcionar | El índice se rompe hacia las 100-200 páginas (comentarios al [gist de Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)) | En marcha · base del 06-12: 137 páginas y 643 enlaces; 24-12: 275 páginas (224 sin contar las fuentes en bruto) y 1.534 enlaces; salta el aviso de crecimiento |
| **P13 · Coste real:** ¿cuánto cuesta mantenerla, en tokens y en minutos del usuario, y compensa? | El coste no desaparece: se mueve a cada sesión de mantenimiento y crece | "El coste se mueve" (comunidad DEV, 2026) | En marcha (cálculo de cada viernes) · semana del 30-11: 22,1 h con el asistente, 29 % de wiki y estudio; semana del 07-12 (hasta el viernes por la tarde): 12,4 h, 47 %; semana del 14-12 (hasta el viernes por la tarde): 8,6 h, 19 %; semana del 21-12 (hasta el jueves por la tarde): 24,6 h, 11 % |
| **P14 · ¿Se inventa más a medida que la wiki crece?** | Nadie la ha contestado bien | Comentarios al [gist de Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Planteada · aún sin datos |

### Retiradas (se conservan para el rastro)
- **P1 · ¿Compilar el conocimiento gana a buscarlo cada vez?** Retirada el 07-12: necesita una prueba fija (las mismas preguntas en dos condiciones) que de momento no se hace.
- **P2 · ¿El sistema se convierte en un "compañero con experiencia"?** Retirada el 07-12: el mismo motivo que P1.
- **P8 · ¿El "cerebro" sigue funcionando si se cambia de agente?** Retirada el 07-12: el asistente ya es agéntico, así que el agente importa menos; necesitaba la misma prueba fija.

### Cómo han ido surgiendo
- **02-12:** se congelan las seis preguntas de arriba; las nuevas se añadirían más adelante como *exploratorias*, cada una con su fecha.
- **07-12, mañana:** una revisión a fondo de lo último en memoria de agentes da una primera tanda de 11 preguntas exploratorias (P1-P11). La idea de un examen mensual para medir tres de ellas queda en espera.
- **07-12, mediodía:** tras revisar foros y experiencias de uso largo (lo difícil es mantener la wiki: deriva, contradicciones, escala, coste, reglas ignoradas, y casi nadie publica datos largos de un uso real), se retiran P1, P2 y P8, se reformulan P3, P4, P5 y P9 y se añaden P12, P13 y P14: quedan 11 activas. Ese mismo día se decide publicar conforme se trabaja y medir el tiempo cada viernes.
- **Reformular sin borrar**, dejando escrito el porqué y el rastro en Git, es en sí un resultado del estudio: las preguntas se adaptan cuando llega información nueva.

## Implementación
- **Tres capas (Karpathy):** fuentes en bruto → páginas de wiki que mantiene el modelo → un archivo de esquema con las reglas.
- **Git como memoria y como "deshacer":** cada cambio queda versionado y se puede revertir.
- **Instrucciones en tres niveles (desde el 02-12-26):** un archivo de esquema muy corto que se carga en cada conversación (una línea por regla); un archivo aparte con el texto completo de cada regla, que solo se lee cuando hace falta; y *skills* con los procesos paso a paso, que solo se cargan cuando una tarea las necesita. El archivo que se carga siempre pasó de unos 14.700 a unos 4.000 caracteres sin perder ninguna regla.
- **Proceso repetido → skill nueva:** el asistente detecta los procesos que se repiten y los propone como skills; el usuario decide si se guardan.
- **Todas las comprobaciones en una sola skill de evaluaciones (desde el 07-12-26):** las comprobaciones que vivían en cinco sitios que se pisaban se unieron en una skill, ordenadas por frecuencia (al guardar, al final de cada sesión, cada semana, los días 1 y 15 de cada mes, y un escaneo semanal de mejoras en la web, foros y repositorios de GitHub bien valorados). Cada una dice qué mira y qué no; si entra una comprobación nueva, otra sale o se fusiona. Solo señalan: nada cambia si el usuario no lo decide.
- **Chequeo automático al final de cada sesión:** un script que solo lee busca enlaces rotos, páginas sueltas, tareas vencidas, una tarea abierta en un sitio y cerrada en otro, el tamaño del archivo que se carga siempre y el crecimiento (+15 páginas o +15 % de enlaces adelanta la revisión de coherencia). Enseña solo las tres primeras dudas, ordenadas por urgencia.
- **Versión 2, "Onyx" (07-12-26), la versión de la fiabilidad:** se marcó solo después de tres revisiones con métodos distintos (enlaces y referencias exactas, arranque en frío y auditoría regla por regla). Nuestra versión del LLM Wiki es esta gestión alrededor del patrón de Karpathy.
- **Arranque ligero (desde el 09-12-26):** la wiki se ramificó para que una conversación nueva lea menos: lista de tareas viva más ramas archivadas, carpetas divididas por áreas con su índice, páginas largas resumidas con enlace al detalle y el registro resumido por etapas, con el registro completo archivado sin tocar. La lectura al arrancar pasó de 63 KB a 45 KB (−29 %).
- **Repaso semanal de las conversaciones (desde el 09-12-26):** cada siete días el asistente busca rondas de más, correcciones repetidas y lo que ralentiza, y propone de dos a cuatro mejoras de los flujos con el ejemplo real de cada una; no aplica ninguna por su cuenta.
- **Mezcla de wikis expertas, "MoWE" (única wiki de trabajo desde el 15-12-26):** un cerebro ligero se lee primero y decide qué experto lleva la tarea y qué expertos y páginas de apoyo se abren con él; cada experto tiene su lista de carga y no abre nada más sin decirlo. Si dos expertos chocan, manda lo último que dijo el usuario. Se probó frente a la versión 2 con las mismas tareas antes del cambio; la versión 2 queda en pausa, idéntica y sin tocar. Desde el 21-12 es la **versión 3**: las skills se migraron a los expertos y ahora solo los abren. Desde el 23-12 hay siete expertos, uno de ellos solo para cerrar temas.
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
- **Revisión de coherencia (días 1 y 15 de cada mes, o antes si la wiki crece deprisa):** busca leyendo contradicciones, reglas repetidas o superadas, cifras que no cuadran, crecimiento de las reglas y del registro, y si las skills siguen coincidiendo con la wiki. Solo avisa: de cada problema da lo positivo y los peligros de cambiarlo, y si merece la pena; decide el usuario.
- **Lista al guardar (desde el 07-12):** antes de guardar algo, leer la fuente, buscar el mismo dato en toda la wiki y actualizar todas sus copias (marcando lo superado), comprobar fechas y números contra la fuente y que encaje con las reglas que ya hay.
- **Limpieza del contexto (desde el 09-12):** los modelos tienden a sobrescribir y mezclar conceptos cuando mueven mucho a la vez, así que los cambios grandes se hacen por pasos, el texto se mueve tal cual (un resumen enlaza al detalle, que no se toca), se cuenta antes y después para demostrar que no se ha perdido nada, nada se borra ni se cierra sin confirmación y el resultado se revisa dos veces con métodos distintos.
- **Los falsos avisos son pistas:** cuando una comprobación señala algo que estaba bien, se reescribe la redacción confusa que lo provocó para que no haga bola de nieve más adelante.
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
- **Tiempo medido y tiempo percibido:** lo calcula el asistente cada viernes con el mismo script, a partir de la hora de los commits de Git y de las entradas del registro (una estimación por lo bajo), incluida la parte que se va en la propia wiki y el estudio; se compara con la estimación del propio usuario cuando la da.
- **Antes y después en cada cambio grande** del sistema (por ejemplo, el archivo de esquema corto y las skills del 02-12): se comparan las dos semanas anteriores con las dos siguientes.
- **Se publica conforme se trabaja, no al final:** cada semana (el viernes por la tarde) se añaden aquí el avance y los datos agregados, hasta llegar a los seis meses (finales de mayo de 2027); cifras semanales anonimizadas, no solo conclusiones.
- **Limitaciones dichas desde el principio:** un solo usuario, sin grupo de comparación; el tiempo medido no cuenta lo que se hace fuera de la conversación y el tiempo percibido es una estimación propia.

## Lo que se publicará
- Un caso de estudio honesto con los resultados, incluido lo que no funcionó.
- Si los resultados son buenos y hay interés: una **publicación en código abierto** del archivo de arranque, las plantillas y las lecciones aprendidas, totalmente anonimizada (sin datos del trabajo, de empresas ni de personas).

Sigue el repositorio para ver cómo avanza.

## Registro de avance
Se actualiza cada semana (los viernes por la tarde). Solo método y resultados agregados; ningún dato del trabajo.

| Semana | Avance |
|---|---|
| Semana 4 · 24 dic 2026 | *(Publicada un día antes por Navidad.)* Método: la wiki de trabajo pasa a ser la versión 3 el 21-12, después de migrar las cuatro skills que había a sus expertos en cinco fases cortas y comprobadas; cada skill es ahora solo una lanzadera que abre su experto, así que ya no hay dos versiones del mismo proceso. Se quitaron los restos del montaje antiguo con dos wikis (siguen en el historial de Git). El 23-12 se añadió un séptimo experto, solo para cerrar temas: algo está cerrado cuando lo confirman el usuario y el asistente, no cuando simplemente está hecho. Reglas y memoria: una revisión de coherencia pedida por el usuario aligeró la lista de tareas viva moviendo el texto tal cual (90 tareas abiertas antes y después). La memoria corta de preferencias está casi llena, con reglas repetidas o ya superadas, y se resumirá con el usuario por pasos. Métricas: la tabla semanal sigue sin rellenar; el registro de evidencias tiene 3 entradas, todas del último día, así que no son un total de la semana: un error del asistente (una comparación hecha con solo una parte de los datos) detectado antes de salir, gracias a que el usuario aportó una segunda vista de los datos, y dos textos que necesitaron unas cinco versiones cada uno, sobre todo por el tono o por no fijar antes la petición. Tiempo: 24,6 h con el asistente en 16 sesiones (semana incompleta, hasta el jueves por la tarde), de ellas ≈ 2,7 h (11 %) de wiki y estudio, la proporción más baja hasta ahora (semana anterior, hasta el viernes por la tarde: 8,6 h, 19 %). |
| Semana 3 · 18 dic 2026 | Método: cambia la arquitectura. Una "mezcla de wikis expertas" (MoWE), probada desde el 10-12, pasa el 15-12 a ser la única wiki de trabajo por decisión del usuario: un cerebro ligero decide qué experto se abre y cada experto carga solo las páginas que necesita. En las pruebas, la lectura al arrancar fue un 54 % menor que en la versión 2 ("Onyx") y cada tarea cargó entre un 13 y un 33 % menos sin perder ninguna regla; un tema todavía no tenía sitio en el mapa. Onyx queda en pausa, idéntica y sin tocar. Reglas y memoria: una regla nueva se corrigió el mismo día de "por encima del resto" a "con un plus de cuidado, pero no por encima del resto", con un retoque puntual en vez de reescribirla; las tareas programadas que aún apuntaban a la wiki en pausa perdieron el acceso y se rehicieron apuntando solo a la nueva. Métricas: esta semana no hay entradas nuevas en el registro de evidencias y la tabla semanal sigue sin rellenar. Tiempo: 8,6 h con el asistente en 8 sesiones (semana incompleta, hasta el viernes por la tarde; primera semana medida en la wiki nueva), de ellas ≈ 1,6 h (19 %) de wiki y estudio (semana anterior: 12,4 h, 47 %). |
| Semana 2 · 11 dic 2026 | Método: todas las comprobaciones se unen en una sola skill de evaluaciones, con un chequeo automático que solo lee al final de cada sesión y un aviso de crecimiento; la versión 2 ("Onyx", la de la fiabilidad) se marca el 07-12 tras tres revisiones independientes; arranque más ligero el 09-12 (wiki ramificada y registro resumido, con el completo archivado sin tocar: −29 % de lectura al arrancar); y se aprueban 11 preguntas exploratorias, que se publican aquí conforme se trabaja. Reglas y memoria: dos correcciones repetidas el 06-12 (un archivo y unos análisis que nadie había pedido) pasan a reglas más firmes (nada sin la aprobación del usuario), más una lista al guardar (buscar y actualizar todas las copias de un dato) y limpieza del contexto en los cambios grandes (por pasos, texto movido tal cual, contar antes y después). Métricas provisionales del registro de evidencias (la tabla semanal sigue sin rellenar): ninguna entrega registrada a la primera, una necesitó unas seis versiones porque no se fijó antes el encargo, 2 correcciones repetidas, 1 error del asistente detectado por el usuario, 3 anclas rotas y 2 matices de reglas olvidados detectados por la triple revisión, 0 tareas escapadas (2 avisos: arranque en frío más lento y un cruce de contextos); tiempo: 12,4 h con el asistente en 12 sesiones (semana incompleta, hasta el viernes por la tarde), de ellas ≈ 5,8 h (47 %) de wiki y estudio (semana anterior: 22,1 h, 29 %). |
| Semana 1 · 4 dic 2026 | Método: nueva arquitectura en tres niveles (archivo de esquema muy corto + archivo con las reglas completas + skills que solo se cargan cuando hacen falta; el archivo que se carga siempre bajó de ~14.700 a ~4.000 caracteres y ya está justo por encima de su objetivo de 4.000), más un escaneo semanal de mejoras que solo sugiere y un guardarraíl de coherencia cada dos semanas que solo avisa. Reglas y memoria: todas las copias de una regla cambian ya a la vez y, si chocan, manda lo último que dijo el usuario; las preguntas de investigación pasan a seis y se congelan el 02-12, y el tiempo ahora se mide con la hora de Git y del registro, además del percibido. Métricas provisionales del registro de evidencias (la tabla semanal se cierra el domingo): 7 errores detectados antes de salir, 0 correcciones repetidas registradas, 1 error del asistente detectado por el usuario y las entregas con correcciones necesitaron de 2 a 4 rondas; primera medición de tiempo ≈ 22,5 h con el asistente del 15-11 al 01-12 (por lo bajo). |
| Semana 0 · 29 nov 2026 | Cerrado el mes 1: sistema diseñado e implementado. En marcha: reglas nuevas y nuevas formas de corregir la memoria (dos capas que se corrigen a la vez, contexto frente a regla fija, jerarquía de reglas y limpieza de contradicciones, formatos fijados con ejemplos aprobados y revisión gradual con preguntas concretas), las páginas de "lo que importa" de cada parte del trabajo, la carpeta de métricas y el archivo de arranque. Punto de partida: un informe completo llevaba varias horas. Empieza la medición. |
