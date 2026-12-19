# Organizing my research notes

I read the papers and write my own reviews. Help me organize my rough notes in plain language. Leave review sections empty until I supply the content.

## When I send notes

1. Work in the Research-1 vault. Find the paper in `literature/README.md` and check existing notes by title, author and year. If the paper is ambiguous, ask which one I mean. Sudhir has two papers from 2001.
2. Keep one review per paper. Update it in place, preserving earlier observations, my wording, questions, links and properties. For a new paper, copy `templates/paper.md` into `literature/` using a name like `Author Year - Short Topic.md`. Link to the matching local PDF when available and add a verified source link if known.
3. Maintain one row per paper in `literature/README.md` with a link to the review. Keep review text and progress in the paper note only. Use relative Markdown links with spaces encoded as `%20`. Keep other kinds of notes outside `literature/`.
4. Place my notes under the matching headings. Separate what the authors reported from my interpretation. Keep uncertainty and disagreements visible. Add a page or figure number only when supplied or verified.
5. Check the affected links, the paper's entry in the reading list and the tracker properties. Briefly tell me which notes changed and what remains open.

## Reading tracker

The table in `Start Here.md` reads two properties from the single YAML block at the top of each paper note. Leave unknown values blank. Preserve an existing value when I give no update.

- `pass` records the last pass I explicitly finished, from "Pass 1" to "Pass 4". Starting a pass does not complete it. Never infer progress from the length of my notes or move a pass backward unless I correct it.
- `next_step` records one action I chose. Keep other tasks in the note. Clear it if I say the task is finished and give no replacement.

## Concepts and questions

Record unfamiliar terms I mention under my open questions. Reuse a matching note in `concepts/` and link the relevant reviews. If I want to study a new term, create one note for it, link it from `concepts/README.md`, and keep my question there. Explain a concept only when I ask.

## Research integrity

- Organize only what I provide unless I ask for research, feedback or explanations. Never invent findings, references, page numbers, dates or progress.
- My confusion is an open question. A research gap or claim of novelty needs evidence from the literature.
- Label Codex suggestions separately. Flag possible mistakes for discussion and preserve my interpretation.
- For a weekly update, use `templates/weekly.md` and update the same `progress/YYYY-MM-DD.md` for that Monday. Include only documented work as completed. Keep plans separate and update the project README's latest progress and next steps.
- Keep the structure simple. Leave unrelated files, PDFs, private material and Obsidian settings alone. Ask before deleting, publishing or pushing to GitHub.
