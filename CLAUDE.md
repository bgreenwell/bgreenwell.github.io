# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Personal CV and resume for Brandon M. Greenwell, served via GitHub Pages at **bgreenwell.github.io**. The site uses Jekyll's `jekyll-theme-minimal` (configured in `_config.yml`) — a GitHub Actions workflow builds the site and the PDF downloads from the Markdown files.

## Files

| File | Purpose |
|---|---|
| `cv.md` | Full academic CV — canonical source of truth for all professional content |
| `resume.md` | Condensed industry resume — a curated subset of `cv.md` |
| `README.md` | Landing page (served as the site index) |
| `_config.yml` | Jekyll theme and site metadata |
| `assets/css/style.scss` | Theme overrides (Download PDF button) |
| `.github/workflows/pages.yml` | Builds `cv.pdf`, `resume.pdf`, and the Jekyll site, then deploys to GitHub Pages |
| `archive/` | Gitignored. Old LaTeX source, compiled PDFs, cover letters, R project files. Do not version-control. |

## Editing guidelines

- **`cv.md` is the source of truth.** When adding new content (publications, roles, talks, packages), add to `cv.md` first, then decide whether to surface it in `resume.md`.
- **`resume.md` stays short** (~1.5–2 printed pages). Only the most recent/impactful content belongs there.
- Publications marked `(under review)` and books marked `(in progress)` are intentional — keep them.
- All URLs should be inline Markdown links `[text](url)`, never bare URLs.

## Deploying

Push to `main`: `.github/workflows/pages.yml` builds both PDFs with pandoc, builds the Jekyll site, and deploys everything to GitHub Pages. The Pages source must be set to GitHub Actions. The PDFs are gitignored; do not commit them.
