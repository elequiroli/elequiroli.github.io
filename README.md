# Eleonora Quiroli's website

Source for <https://elequiroli.github.io>, built with [Quarto](https://quarto.org).

## Preview on your computer

```bash
quarto preview
```

The site opens in your browser and refreshes when you save a file. Press `Ctrl+C` to stop.

## Publish changes

Every push to the `main` branch updates the live site automatically, usually within a few minutes. Progress is shown in the Actions tab on GitHub.

## What to edit

| To change | Edit |
| --- | --- |
| Homepage: bio, picture, links | `index.qmd` |
| Icon links in the bottom bar | `_quarto.yml` |
| Email address (hidden from spam bots) | `assets/email.html` |
| Projects | one folder per project in `projects/` |
| CV page | `cv.qmd` |
| Downloadable CV | replace `assets/cv.pdf` |
| Menu, footer, site title | `_quarto.yml` |
| Colours | `dark.scss` and `light.scss` |
| Fonts and layout | `styles.scss` (the Figtree font is loaded in `fonts.css`) |

## Update the CV

The CV is in two places, so update both.

**The PDF:** export your CV as a PDF, name it `cv.pdf`, and use it to replace `assets/cv.pdf`. Keep that exact name and all the download buttons will use the new file.

**The CV page:** open `cv.qmd`. Each entry in a timeline looks like this:

```markdown
2020 – present

:   **Your role**\
    Lab or institution

    <details><summary>Details</summary>

    Longer description, hidden until someone clicks "Details".

    </details>
```

To add an entry, copy an existing one and put the newest first. Keep the empty lines and the four spaces at the start of each line. The `Details` part is optional.

Publications, teaching, fellowships and summer schools are simple lists. Copy an existing item that starts with `-` and change the text:

```markdown
- [2023]{.date}\
  **Title**\
  Place
```

- `**text**` is bold and `*text*` is italic.
- `[text](https://example.com)` makes a link, for example to a paper.
- `## Title` starts a new section. Delete any section you don't need.

Check the result with `quarto preview`, then save it to GitHub:

```bash
git add cv.qmd assets/cv.pdf
git commit -m "Update CV"
git push
```

## Add a project

1. Copy an existing folder, such as `projects/project-1`, and rename it.
2. Edit the title, description, date and image at the top of its `index.qmd`.
3. Write the page below that.

The Projects page updates automatically, and the homepage shows the three newest projects by date.
