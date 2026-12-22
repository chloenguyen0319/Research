# My research

[Project overview](README.md) · [Reading list](literature/README.md) · [Concepts](concepts/README.md) · [Codex instructions](AGENTS.md)

## Reading tracker

Each paper shows the highest pass either of us completed and one follow-up. Open the review to find its **Local PDF**.

[Weekly progress](progress/2026-12-21.md)

```base
filters:
  and:
    - 'file.inFolder("literature")'
    - 'file.ext == "md"'
    - 'file.path != "literature/README.md"'
properties:
  file.name:
    displayName: Paper
  note.pass:
    displayName: Highest completed pass
  note.next_step:
    displayName: Next step
views:
  - type: table
    name: Papers
    order:
      - file.name
      - note.pass
      - note.next_step
```

## Updating the tracker

Write in the review or send your notes to Codex. For a new paper, add the PDF to `literature/` and ask for a pass. You can also name a paper and the pass number.

> Organize my notes on [paper title]. I finished [pass]. My notes are [rough thoughts]. I'm still unsure about [question]. Next I want to [action].

> Do Pass 1 for the new article.

## Four reading passes

| Pass | What to read                                                                    |
| ---- | ------------------------------------------------------------------------------- |
| 1    | Scan the title, abstract and figures. Decide whether to continue.               |
| 2    | Read the introduction and conclusion. Study the figures and skim the rest.      |
| 3    | Read the paper while skimming the math. Explain the approach in your own words. |
| 4    | Read closely. Mark confusing sections to revisit later.                         |

For a paper central to your project, try deriving one equation or running the authors’ code. Record where you get stuck.
