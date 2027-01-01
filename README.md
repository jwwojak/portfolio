## Technical Writing Portfolio

Source repository for my writing portfolio and resume. It is built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). 

[Zensical](https://zensical.org/) migration at some point.

**Live site:** https://jwwojak.github.io/portfolio/

## Repository Structure

- **`docs/`** — Markdown source for my resume, writing samples (hardware, software, field service excerpts, AdTech), and AI-assisted documentation workflows.
- **`overrides/partials/`** — Custom theme partial overrides.
- **`mkdocs.yml`** — Site configuration, navigation, and theme settings.
- **`.github/workflows/publish.yml`** — Automated build and deployment to GitHub Pages on push to `main`.

## Local Preview

```bash
pip install -r requirements.txt
mkdocs serve
