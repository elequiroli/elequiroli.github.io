# Agent guidelines

Personal academic website of Eleonora Quiroli, a neuroscientist. Built with Quarto and hosted on GitHub Pages at <https://elequiroli.github.io>.

## Commands

- `quarto preview`: local preview with live reload
- `quarto render`: build the site into `_site/` (not committed)

## Structure

- `_quarto.yml`: site settings, menu, footer, theme
- `index.qmd`: homepage, including a listing of the 3 newest projects
- `projects/index.qmd`: list of all projects
- `projects/<name>/index.qmd`: one page per project; `date` controls the order
- `cv.qmd`: complete CV; `assets/cv.pdf` is the downloadable version
- `styles.scss`: shared fonts and layout; `dark.scss` (default) and `light.scss`: colours
- Profile links appear in both `index.qmd` and the footer in `_quarto.yml`; keep them in sync
- `assets/email.html`: builds the email address on click; never write the address as plain text elsewhere

## Rules

- Never invent facts about Eleonora or the research. Mark missing details as placeholders in square brackets, e.g. `[Your position]`.
- Do not publish contact details or unpublished results without explicit approval.
- Keep the site simple: prefer built-in Quarto features to custom code.
- Run `quarto render` and fix any warnings before committing.
- Do not push without approval. Pushes to `main` are intended to publish the live site.
