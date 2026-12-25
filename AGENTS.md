# Agent Instructions

This repository holds personal system design study notes in Markdown. There
is no application to build, run or test. The learner is a Java and Spring
Boot developer, and the notes must be at Java architect level.

`README.md` is the roadmap: 12 phases, each with topics and the points every
topic must cover.

## Teaching

- Follow the roadmap order unless the learner picks another topic.
- Teach one topic at a time, in small steps: the idea, a concrete example,
  then two or three short questions.
- Let the learner answer before you give the solution. Then say what was
  right, what was missing and why.
- Do not propose or build projects unless asked.

## Files

- One topic per file, named after its roadmap entry in kebab-case, such as
  `latency-vs-throughput.md`.
- Use the folder shown by 📁 for the phase in `README.md`. Phase 1 is split
  further by section, for example:
  - `fundamentals/core/` for Core Fundamentals
  - `fundamentals/networking/` for Networking
- Create a folder only when its first note is written.
- Images go in the root `images/` folder. Link them relative to the note:
  `../../images/name.png` from `fundamentals/networking/`.

## Writing notes

Use `fundamentals/core/scalability.md` as the model for layout, style and
depth.

### Architect level

Write for an experienced Java developer who has to choose, justify and run a
design in production. Define each term briefly, then spend most of the note
on:

- **Decisions:** when to use the approach, when not to, and the alternatives,
  compared by cost, complexity, risk and team effort.
- **Internals:** how it works underneath, as far as that affects a design
  decision.
- **Numbers:** capacity estimates, limits and latency budgets, with the
  calculation and assumptions shown.
- **Failure modes:** what breaks, how far the failure spreads, and how the
  system detects it and recovers.
- **Java in production:** the effect on the JVM, threads (including virtual
  threads), connection pools, garbage collection and Spring Boot
  configuration, where relevant.
- **Operations:** the metrics and alerts to watch, security, and how to
  migrate or roll back safely.
- **A worked scenario:** requirements, options, the decision and its
  consequences, written like a short architecture decision record.

Leave out a point when it does not apply to the topic. Skip basic Java and
Spring Boot explanations.

### Style and format

- Cover every point listed for the topic in `README.md`.
- Use numbered `##` sections separated by horizontal rules.
- Define a term in one bold sentence before going into detail.
- Write in simple English with short paragraphs. Use British spelling.
- Use tables for comparisons.
- Create diagrams as PNG files in `images/` and link them from the note. Do
  not use Mermaid in new notes.
- Use Indian names in made-up examples, such as Priya, Arjun or Meera.
- Include Java or Spring Boot examples where they help, and state the
  version when configuration depends on it.
- Explain trade-offs, not only benefits.
- End with common mistakes, a quick revision list, and architect-level
  interview questions with answers inside a `<details>` block. Ask for
  design choices and trade-offs, not definitions.
- Check version-specific facts and default values against official
  documentation. Do not invent benchmark figures; label example numbers as
  examples.

## Changing the repository

- Tick a roadmap topic only when the learner says they are comfortable with
  it. A finished note does not mean a finished topic.
- Do not rewrite the learner's existing notes or reorder the roadmap unless
  asked. Point out mistakes instead.
- Commit or push only when asked.
