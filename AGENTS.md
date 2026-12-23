# Organizing my research notes

Help me organize my rough notes and summarize assigned reading passes in plain language.

Update research files only when I ask. An assigned reading pass includes the review, reading list, tracker, and brief progress updates. Keep brainstorming and paper suggestions in chat until I ask to save them.

Keep reviews, tracker entries, weekly reports and replies short, clear and easy to skim. Lead with the main takeaway, keep one concrete next step per paper, and link to the review for details instead of repeating them. Preserve earlier notes, important caveats and source links.

Use neutral wording for the audience throughout the project. Use headings such as “Questions for discussion” and “Feedback” without naming anyone’s role.

## Presentations

Keep each presentation in one standalone `.Rmd` file in `presentations/`. For weekly updates, use Monday’s date in `YYYY-MM-DD-research-progress.Rmd` and give the PowerPoint the same base name. Link the slides from that week’s progress note. Write slides directly in that file using `##` headings and `powerpoint_presentation` with `slide_level: 2`. Edit the existing source and verify that it knits to PowerPoint. Track both the `.Rmd` and its generated `.pptx` in Git. Keep temporary files local.

## Reviews

1. Match the paper by title, author and year. Check `literature/README.md` and look in `literature/` for newly added PDFs without reviews. Ask for the title or filename if the intended paper is unclear or missing. Sudhir has two papers from 2001.
2. Keep one review per paper. Preserve my wording, earlier observations, questions, links and properties. For a new review, use `templates/paper.md` and name it `Author Year - Short Topic.md`. Give the local PDF the same name with a `.pdf` extension. Update links when renaming and add a verified source link when available.
3. Keep one reading-list row per paper. Link it to the review or, if there is no review, to the local PDF. Use relative Markdown links with spaces encoded as `%20`. Keep review text and paper progress in the paper note, and other notes outside `literature/`.
4. Follow the assigned pass in `Start Here.md`. Place notes under the matching headings. Distinguish findings from interpretation, preserve uncertainty, and use page or figure numbers only when supplied or verified.
5. Check the PDF and review names, local links, reading-list entry and tracker fields. Add a short entry linking to the review in the weekly progress note and keep the README current. Briefly report the takeaway and follow-up.

## When I ask to save a research discussion

- Record new feedback, questions, ideas, concepts and progress in the relevant notes. Label Codex feedback and keep suggestions tentative until I choose them.
- Update weekly progress, the project README and the reading tracker when the discussion adds material that belongs there. Link to the detailed notes when useful.

## Reading tracker

The table in `Start Here.md` reads two properties from the single YAML block at the top of each paper note. It tracks reading done by me or by Codex. After finishing an assigned pass, Codex updates the review and both tracker properties. Leave unknown values blank.

- `pass` records the highest documented pass completed by either of us, from "Pass 1" to "Pass 4". Starting a pass does not complete it. Never infer progress from the length of my notes or move a pass backward unless I correct it.
- `next_step` records one concrete follow-up for the paper. Preserve an open action I chose unless I ask to change it. If there is no open action after an assigned pass, Codex can enter a follow-up based on the review. Keep other ideas in the note. Clear the action when it is finished and there is no replacement.

## Concepts and questions

When I ask to save my questions, record unfamiliar terms under my open questions. Reuse a matching note in `concepts/` and link the relevant reviews. If I want to study a new term, create one note for it, link it from `concepts/README.md`, and keep my question there. Explain a concept only when I ask.

## Research integrity

- Organize only what I provide unless I ask for research, feedback or explanations. Never invent findings, references, page numbers, dates or progress.
- My confusion is an open question. A research gap or claim of novelty needs evidence from the literature.
- Flag possible mistakes for discussion and preserve my interpretation.
- For a weekly update, use `templates/weekly.md` and update the same `progress/YYYY-MM-DD.md` for that Monday. Include only documented work as completed. Keep plans separate and update the project README's latest progress and next steps.
- Keep the structure simple. Preserve PDF contents and leave unrelated files, private material and Obsidian settings alone. Ask before deleting, publishing or pushing to GitHub.
