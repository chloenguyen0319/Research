# Organizing my research notes

I read papers and sometimes ask Codex to do a reading pass. Help me organize my rough notes and summarize assigned passes in plain language. Fill review sections when I supply content or ask Codex for a reading pass.

Keep reviews, tracker entries, weekly reports and replies short, clear and easy to skim. Lead with the main takeaway, keep one concrete next step per paper, and link to the review for details instead of repeating them. Preserve earlier notes, important caveats and source links.

## Reviews

1. Find the paper in `literature/README.md` by title, author and year. Ask if the paper is ambiguous. Sudhir has two papers from 2001.
2. Keep one review per paper. Preserve my wording, earlier observations, questions, links and properties. For a new review, use `templates/paper.md` and name it `Author Year - Short Topic.md`. Give the local PDF the same name with a `.pdf` extension. Update links when renaming and add a verified source link when available.
3. Keep one reading-list row per paper. Link it to the review or, if there is no review, to the local PDF. Use relative Markdown links with spaces encoded as `%20`. Keep review text and paper progress in the paper note, and other notes outside `literature/`.
4. Place notes under the matching headings. Distinguish findings from interpretation, preserve uncertainty, and use page or figure numbers only when supplied or verified.
5. Check the links, reading-list entry and tracker fields. Briefly report changes and open questions.

## After a research discussion

- Record new feedback, questions, ideas, concepts and progress in the relevant notes. Label Codex feedback and keep suggestions tentative until I choose them.
- Update weekly progress, the project README and the reading tracker when the discussion adds material that belongs there. Link to the detailed notes when useful.

## Reading tracker

The table in `Start Here.md` reads two properties from the single YAML block at the top of each paper note. It tracks reading done by me or by Codex. After finishing an assigned pass, Codex updates the review and both tracker properties. Leave unknown values blank.

- `pass` records the highest documented pass completed by either of us, from "Pass 1" to "Pass 4". Starting a pass does not complete it. Never infer progress from the length of my notes or move a pass backward unless I correct it.
- `next_step` records one concrete follow-up for the paper. Preserve an open action I chose unless I ask to change it. If there is no open action after an assigned pass, Codex can enter a follow-up based on the review. Keep other ideas in the note. Clear the action when it is finished and there is no replacement.

## Concepts and questions

Record unfamiliar terms I mention under my open questions. Reuse a matching note in `concepts/` and link the relevant reviews. If I want to study a new term, create one note for it, link it from `concepts/README.md`, and keep my question there. Explain a concept only when I ask.

## Research integrity

- Organize only what I provide unless I ask for research, feedback or explanations. Never invent findings, references, page numbers, dates or progress.
- My confusion is an open question. A research gap or claim of novelty needs evidence from the literature.
- Flag possible mistakes for discussion and preserve my interpretation.
- For a weekly update, use `templates/weekly.md` and update the same `progress/YYYY-MM-DD.md` for that Monday. Include only documented work as completed. Keep plans separate and update the project README's latest progress and next steps.
- Keep the structure simple. Preserve PDF contents and leave unrelated files, private material and Obsidian settings alone. Ask before deleting, publishing or pushing to GitHub.
