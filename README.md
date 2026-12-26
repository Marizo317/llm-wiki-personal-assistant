# MoWE: traceable memory for real work with AI

🇬🇧 English · [🇪🇸 Español](#-español)

**An AI handles a short conversation well. Real work also needs you to check a fact, correct it and go back. MoWE is built for that.**

> A six-month field study on a real job, from 29 November 2026 to the end of May 2027. Results are published here as the work goes on.

## The problem

A language model works with whatever it has in front of it, and that space has a limit. Anthropic describes it as *context rot*: the more text builds up, the less precisely a model retrieves what is in it, and it happens [in every model](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents).

In a real job, that means hundreds of emails, dozens of open matters and figures that change every day.

## "But doesn't an AI already remember everything?"

Someone close to me, an engineer twice over, was not impressed by this project. Her doubt is the one almost everyone has, and it is a good one.

With four emails and four things you have just talked about, yes, it remembers them. Over weeks of real work, this happens:

1. A wrong fact gets in.
2. The AI uses it in an answer.
3. That answer feeds the next one.
4. Nobody knows any more which fact was the right one.

It is a snowball, and there comes a point where you cannot stop it. In engineering, nobody accepts a part without knowing its batch, its tests and their dates. **The facts an AI works with deserve the same traceability.**

## The solution: stop the snowball

In MoWE every change is recorded, with its date. When something fails, you do not start again. You go back to the point where it was right.

```mermaid
flowchart LR
    A["Something is wrong"] --> B["Find when it got in"]
    B --> C["Go back to the right version"]
    C --> D["Correct the fact"]
    D --> E["Carry on working"]
```

**A real case, 24 December 2026.** A comparison made with only part of the data showed growth ten times higher than the real figure. It was caught before it went out and corrected, and the record shows what changed and when.

| | Relying on the conversation alone | With MoWE |
|---|---|---|
| **Where is the fact?** | Somewhere in the text | In its place, with its date |
| **What if it is wrong?** | It stays there, mixed with the right one | It is corrected, and the change is on record |
| **What changed, and when?** | You have to read it all again | It is in the history |
| **Can I go back?** | You start again | Yes, to any saved version |

## Results so far

### First milestone: MoWE

All of this comes from the two fields I work in: **context engineering** and **applied AI engineering**.

- **V1 · LLM Wiki (15 November 2026).** The starting point, following Andrej Karpathy's pattern.
- **V2 · Onyx (7 December).** I added my own improvements. It worked, but the more real work I gave it, the more it struggled.
- **V3 · MoWE (born on 10 December).** That limit made me rethink it, and the difference showed from day one.

I have kept improving it ever since. Today, 26 December, the progress is already tangible in my work: **over 60% less reading to get started than Onyx, and 42% fewer errors per hour than V1.**

It is the first version with which I can say the assistant works.

### The data

| Indicator | Result |
|---|---|
| Changes recorded since 10 December | More than 270 |
| Linked pages of memory | Almost 300, with no broken links at the last check |
| Reading needed before starting work | Over 60% less than in the previous version |
| Changes I had to ask for in the same kind of report | From 5 to 1, between 9 and 24 December |

*Preliminary data: one person, one job and few cases for the last indicator. The study continues to see whether it holds.*

## How it is measured

With the same criterion you would use for a person: **if I have to keep correcting it, it is not right. If I stop correcting it and keep using it, it has learned.**

The study answers six questions, frozen on 2 December 2026:

1. Does it learn a correction the first time?
2. Does it stay healthy on its own?
3. Does it really save time?
4. Does it improve quality and prevent errors?
5. How much does it cost to maintain?
6. How does it affect the person who uses it?

## Who is behind it

I study data science and my focus is **context engineering**: what an AI remembers, how that memory is kept up to date and how it is corrected.

I designed the engineering behind MoWE's brain. It comes from learning about AI continuously and testing it every day on real work done with AI. I build with AI; the design, the direction and the decisions are mine. The starting point is Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

**Everything here is real and traced.** Every step is kept on GitHub with its date. The working repository is private because it holds data from a real job; the progress and the results are published here.

## Progress

| Date | Progress |
|---|---|
| 26 Dec 2026 | The main measure of the study is set: how many times the assistant has to be corrected. |
| 25 Dec 2026 | 30 old tasks checked against the sources before closing them: 7 were still open. |
| 24 Dec 2026 | Version 3. 24.6 hours of work with the assistant this week, 11 % of them on maintenance. |
| 18 Dec 2026 | MoWE becomes the only system in use. In its first test it needed 54 % less reading to start. 8.6 hours. |
| 11 Dec 2026 | Version 2, focused on reliability. Two corrections came up again and the rules were tightened. 12.4 hours. |
| 4 Dec 2026 | Seven errors caught before they went out. |
| 29 Nov 2026 | System running. Measurement begins. |

*Hours run up to the day of each entry.*

## Next steps

**First, a short demonstration.** The same question to the same AI, with and without this memory.

**February 2027: the first big test. The same memory, with a different AI.**

If the memory is well built, it should not depend on the AI that reads it. To find out, I will move my real work to ChatGPT, with GPT-6.3 Astra or whatever version is the latest by then, on a higher-priced plan.

| | |
|---|---|
| **What stays the same** | The job, the memory and the way of measuring |
| **What changes** | The AI and the plan |
| **What is measured** | How many times I have to correct it |

It may do better, the same or worse. Whatever happens, it will be recorded and published here.

Follow the repository to see the results.

<sub>All work data is private. This page was rewritten on 26 December 2026; the six questions are the same, in fewer words.</sub>

---

## 🇪🇸 Español

# MoWE: memoria trazable para trabajar de verdad con IA

**Una IA se maneja bien en una conversación corta. Un trabajo real necesita, además, poder comprobar un dato, corregirlo y volver atrás. MoWE está hecho para eso.**

> Estudio de campo de seis meses en un trabajo real, del 29 de noviembre de 2026 a finales de mayo de 2027. Los resultados se publican aquí conforme avanza.

## El problema

Un modelo de lenguaje trabaja con lo que tiene delante, y ese espacio tiene un límite. Anthropic lo llama *context rot*: cuanto más texto se acumula, con menos precisión recupera el modelo lo que hay en él, y pasa [en todos los modelos](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents).

En un trabajo real, eso son cientos de correos, decenas de temas abiertos y cifras que cambian cada día.

## «¿Pero una IA no lo recuerda ya todo?»

A una persona cercana a mí, ingeniera por partida doble, este proyecto no le impresionaba. Su duda es la de casi todo el mundo, y es buena.

Con cuatro correos y cuatro cosas que acabas de hablar, sí, lo recuerda. En semanas de trabajo real, pasa esto:

1. Entra un dato equivocado.
2. La IA lo usa en una respuesta.
3. Esa respuesta alimenta la siguiente.
4. Ya nadie sabe cuál era el dato bueno.

Es una bola de nieve, y llega un punto en el que no puedes pararla. En ingeniería nadie acepta una pieza sin conocer su lote, sus ensayos y sus fechas. **Los datos con los que trabaja una IA merecen la misma trazabilidad.**

## La solución: parar la bola de nieve

En MoWE cada cambio queda registrado, con su fecha. Cuando algo falla, no se empieza de cero. Se vuelve al punto en el que estaba bien.

```mermaid
flowchart LR
    A["Algo está mal"] --> B["Localizar cuándo entró"]
    B --> C["Volver a la versión buena"]
    C --> D["Corregir el dato"]
    D --> E["Seguir trabajando"]
```

**Un caso real, 24 de diciembre de 2026.** Una comparación hecha con solo una parte de los datos daba un crecimiento diez veces mayor que el real. Se detectó antes de salir y se corrigió, y en el registro consta qué cambió y cuándo.

| | Solo con la conversación | Con MoWE |
|---|---|---|
| **¿Dónde está el dato?** | En alguna parte del texto | En su sitio, con su fecha |
| **¿Y si está mal?** | Se queda ahí, mezclado con el bueno | Se corrige y el cambio queda registrado |
| **¿Qué cambió y cuándo?** | Hay que releerlo todo | Está en el historial |
| **¿Puedo volver atrás?** | Se empieza de nuevo | Sí, a cualquier versión guardada |

## Resultados hasta hoy

### Primer hito: MoWE

Todo esto nace en las dos ramas en las que trabajo: la **ingeniería de contexto** y la **ingeniería aplicada de la inteligencia artificial**.

- **V1 · LLM Wiki (15 de noviembre de 2026).** El punto de partida, con el patrón de Andrej Karpathy.
- **V2 · Onyx (7 de diciembre).** Le añadí mis propias mejoras. Funcionaba, pero cuanto más trabajo real le daba, más le costaba.
- **V3 · MoWE (nace el 10 de diciembre).** Ese límite me obligó a replantearlo, y el cambio se notó desde el primer día.

Desde entonces no he dejado de mejorarlo. Hoy, 26 de diciembre, el avance ya es tangible en mi trabajo: **más de un 60 % menos de lectura para arrancar que Onyx y un 42 % menos de fallos por hora que la V1.**

Es la primera versión con la que puedo decir que el asistente funciona.

### Los datos

| Indicador | Resultado |
|---|---|
| Cambios registrados desde el 10 de diciembre | Más de 270 |
| Páginas de memoria enlazadas | Casi 300, sin enlaces rotos en la última revisión |
| Lectura necesaria antes de empezar a trabajar | Más de un 60 % menos que en la versión anterior |
| Cambios que tuve que pedir en un mismo tipo de informe | De 5 a 1, entre el 9 y el 24 de diciembre |

*Datos preliminares: una persona, un trabajo y pocos casos en el último indicador. El estudio sigue para ver si se mantiene.*

## Cómo se mide

Con el mismo criterio que usarías con una persona: **si tengo que corregirle todo el rato, no está bien. Si dejo de corregirle y lo sigo usando, ha aprendido.**

El estudio responde a seis preguntas, fijadas el 2 de diciembre de 2026:

1. ¿Aprende una corrección a la primera?
2. ¿Se mantiene sano por sí solo?
3. ¿Ahorra tiempo de verdad?
4. ¿Mejora la calidad y evita errores?
5. ¿Cuánto cuesta mantenerlo?
6. ¿Cómo afecta a la persona que lo usa?

## Quién está detrás

Estudio ciencia de datos y me centro en la **ingeniería de contexto**: qué recuerda una IA, cómo se mantiene al día esa memoria y cómo se corrige.

La ingeniería que hay en el cerebro de MoWE la he ideado yo. Sale de aprender inteligencia artificial de forma continua y de probarla cada día en un trabajo real hecho con IA. Construyo con IA; el diseño, la dirección y las decisiones son mías. El punto de partida es el [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) de Andrej Karpathy.

**Todo lo que hay aquí es real y está trazado.** Cada paso queda en GitHub con su fecha. El repositorio de trabajo es privado, porque lleva datos de un trabajo real; los avances y los resultados se publican aquí.

## Avances

| Fecha | Avance |
|---|---|
| 26 dic 2026 | Se fija la medida principal del estudio: cuántas veces hay que corregir al asistente. |
| 25 dic 2026 | 30 tareas antiguas revisadas contra las fuentes antes de cerrarlas: 7 seguían abiertas. |
| 24 dic 2026 | Versión 3. 24,6 horas de trabajo con el asistente en la semana, un 11 % en mantenimiento. |
| 18 dic 2026 | MoWE pasa a ser el único sistema en uso. En su primera prueba necesitó un 54 % menos de lectura para arrancar. 8,6 horas. |
| 11 dic 2026 | Versión 2, centrada en la fiabilidad. Dos correcciones se repitieron y se reforzaron las reglas. 12,4 horas. |
| 4 dic 2026 | Siete errores detectados antes de salir. |
| 29 nov 2026 | Sistema en marcha. Empieza la medición. |

*Las horas llegan hasta el día de cada entrada.*

## Próximos pasos

**Primero, una demostración corta.** La misma pregunta a la misma IA, con esta memoria y sin ella.

**Febrero de 2027: la primera gran prueba. La misma memoria, con otra IA.**

Si la memoria está bien hecha, no debería depender de la IA que la lee. Para comprobarlo, pasaré mi trabajo real a ChatGPT, con GPT-6.3 Astra o la versión más reciente que haya entonces, en un plan de pago superior.

| | |
|---|---|
| **Qué se mantiene** | El trabajo, la memoria y la forma de medir |
| **Qué cambia** | La IA y el plan |
| **Qué se mide** | Cuántas veces tengo que corregirle |

Puede ir mejor, igual o peor. Pase lo que pase, quedará registrado y se publicará aquí.

Sigue el repositorio para ver los resultados.

<sub>Todos los datos del trabajo son privados. Esta página se reescribió el 26 de diciembre de 2026; las seis preguntas son las mismas, con menos palabras.</sub>
