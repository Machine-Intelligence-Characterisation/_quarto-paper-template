# quarto-paper(vibe writing🫣🤖)-template

Quarto is a Markdown-first, lightweight approach to scientific writing that avoids the heaviness of LaTeX for most day-to-day papers. You can render in real time inside a Markdown editor or use HTML preview to stay focused instead of fussing over Word-style formatting. It works well with LLM helpers such as GitHub Copilot, OpenAI models, or other LLM APIs connected to VS Code or Cursor. When you need to collaborate with colleagues who don’t use LaTeX, you can export cleanly to DOCX while keeping captions, cross-references, and citations intact.

A minimal, batteries-included template for writing papers in **Quarto** with captions, cross-references, citations, and export to **HTML / Word / PDF**.

## Features

- Clean YAML front matter with common options (bibliography, CSL, figure/table settings)
- Working examples of **figures**, **tables**, **equations**, and **cross-references**
- Ready to render to **DOCX** (for collaborators) and **PDF** (camera-ready)
- Optional VS Code setup tips, Git versioning, and AI-assistant notes

---

## Quick start

```bash
manuscript-template# 1) Install Quarto (https://quarto.org)
# 2) Clone this repo
git clone https://github.com/Machine-Intelligence-Characterisation/_quarto-paper-template.git
cd quarto-paper-template

# 3) Render (HTML by default)
quarto render

# 4) Render specific formats
quarto render --to html
quarto render --to docx
quarto render --to pdf   # needs a LaTeX distribution installed

# Open manuscript
code manuscript-template.qmd   # or open in VS Code with Quarto extension
```

---

## Project structure

```markdown
.
├─ Figures/
│  └─ myplot.png              # sample figure
├─ _my_bib.bib                # your bibliography
├─ elsevier-with-titles.csl   # sample CSL style
├─ manuscript-template.qmd    # main document (start here)
└─ README.md
```

---

## Authoring basics

### YAML front matter (in `manuscript.qmd`)

```yaml
---
title: "Demo Manuscript"
format:
  # docx:                           # enable when exporting to Word
  #   reference-doc: custom.docx.   # enable when exporting to Word
  html: default          # live preview while drafting
  # pdf: default         # uncomment to use; needs LaTeX
editor: source
bibliography: _my_bib.bib
csl: elsevier-with-titles.csl
fig-align: center
fig-cap-location: bottom
crossref:
  fig-title: "Fig."
  fig-prefix: "Fig."
  tbl-title: "Table"
  tbl-prefix: "Table"
  title-delim: ":"
  ref-hyperlink: true
link-citations: true
reference-section-title: "References"
---
```

> **Tip:** Draft with `format: html` for instant preview; switch to `docx` or `pdf` when exporting.
> **Note:** Indentation in YAML matters—keep `docx`, `html`, and `pdf` aligned under `format:`.

---

### Citations

* Put entries in `_my_bib.bib` (BibTeX).
* Cite with `@citekey`, e.g. `... as shown by @doe2024`.

---

### Figures (captions + cross-refs)

```markdown
See @fig-01-myplot for the example figure.

![A whimsical example image used for demonstration.](Figures/myplot.png){#fig-01-myplot width=70%}
```

**Rules:**

* Caption text goes **inside** `![ ... ]`.
* Put attributes **directly** after `)` with **no space/newline**.
* Cross-reference with `@fig-01-myplot`.

---

### Tables (captions + cross-refs)

```markdown
See @tbl-fruits for the fruit count.

: A playful example showing the count of selected fruits. {#tbl-fruits}
| Item  | Value |
|------:|------:|
| Kiwi  |    17 |
| Mango |     9 |
```

**Rules:**

* Caption line starts with `:` and sits **immediately above** the table.
* Give the caption an ID `{#tbl-...}` and use `@tbl-...` to reference.

---

### Equations

Inline: `... like $E = mc^2$.`

Display:

```markdown
$$
\int_{0}^{1} x^2 \, dx = \tfrac{1}{3}
$$
```

---

## Rendering

* **HTML (drafting):** `quarto render --to html`
* **Word (collab):** `quarto render --to docx`

  Optional: use a Word template via YAML:

  ```yaml
  format:
    docx:
      reference-doc: custom.docx
  ```
* **PDF (submission-ready):** `quarto render --to pdf`
  Requires a LaTeX distribution (TinyTeX / MiKTeX / TeX Live).

---

## VS Code tips (optional)

* Install **Quarto** extension for preview and linting.
* Keyboard shortcuts:

  * *Preview*: `Ctrl/Cmd+Shift+P` → “Quarto: Preview”
  * *Render*: `quarto render` in terminal

---

## Version control (recommended)

Use **Git/GitHub** to track changes, branch experiments, and safely try edits (including AI-assisted rewrites).

---

## AI assistants (optional)

Helpful for outlining and editing, but keep **you** in control:

* Never let an assistant invent citations; verify all references.
* Use Git to review diffs before committing changes.

---

## Troubleshooting

* **Figure caption missing in Word/PDF:** Ensure the caption is in `![ ... ]` and attributes are attached like `...png){#fig-id}` with **no space/newline**.
* **Table caption not applied:** The `: caption {#tbl-id}` line must be **immediately above** the table.
* **Duplicate labels (“Fig. Fig. 1”):** Don’t set both `crossref.*` and `language.en.*` figure/table titles at the same time.
* **PDF fails to build:** Install a LaTeX distribution and try again.

---

## Acknowledgements

Thanks to the Quarto team and the wider community of tutorials and examples that inspired this template.

---

### Next steps when starting your own paper

* Replace `Figures/myplot.png` with your own images.
* Point `bibliography:` to your `.bib`.
* Adjust `csl:` to your journal’s style.
* Render to DOCX for collaborator review; keep Quarto as your source of truth.
