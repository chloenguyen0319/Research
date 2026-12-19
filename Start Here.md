# My research

[Project overview](README.md) · [Reading list](literature/README.md) · [Concepts](concepts/README.md) · [Codex instructions](AGENTS.md)

## Reading tracker

Open a paper by name, then choose **Local PDF** to read it. The two progress columns stay blank until you record a completed pass or a next step. Read in any order.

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
    displayName: Last completed pass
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

## After reading

Write in the paper note or send rough notes to Codex in **Research-1**. You can use this prompt and skip any parts that don't apply.

> Organize my notes on [paper title]. I finished [pass]. My notes are [rough thoughts]. I'm still unsure about [question]. Next I want to [action].

Review the updated note to make sure it reflects your thinking. For a weekly summary, ask Codex to update your progress report.

## Four reading passes

| Pass | What to read                                                                    |
| ---- | ------------------------------------------------------------------------------- |
| 1    | Scan the title, abstract and figures. Decide whether to continue.               |
| 2    | Read the introduction and conclusion. Study the figures and skim the rest.      |
| 3    | Read the paper while skimming the math. Explain the approach in your own words. |
| 4    | Read closely. Mark confusing sections to revisit later.                         |

**Questions for my notes**

- What did the authors want to find out?
- How did they study it, and what did they find?
- What could I use in my own research?
- Which references or questions should I follow up on?

For a paper central to your project, try deriving one equation or running the authors’ code. Record where you get stuck.
