# tadata123.github.io

Personal website for Erik Jan de Vries — AI & MLOps consultant.
Built with [Hugo](https://gohugo.io/) (extended), hosted on GitHub Pages.

## Prerequisites

- **Hugo extended** v0.162.0 or later — the extended edition is required for SCSS compilation via Hugo Pipes.

  ```sh
  # macOS
  brew install hugo

  # Linux (snap)
  snap install hugo

  # Windows
  winget install Hugo.Hugo.Extended
  ```

  Verify you have the extended edition:

  ```sh
  hugo version   # output should include "+extended"
  ```

## Local development

Start the dev server with draft content included:

```sh
hugo server -D
```

The site is then available at <http://localhost:1313> and live-reloads on every file change.

## Build

Produce a production build in `public/`:

```sh
hugo
```

The `public/` directory is gitignored. GitHub Actions handles the production build and deployment automatically on every push to `main`.

## Project structure

```
.
├── assets/css/        # SCSS source — compiled by Hugo Pipes
├── content/           # Markdown content (one subdirectory per section)
├── layouts/           # HTML templates
│   ├── _default/      # Base template and fallback list template
│   ├── partials/      # Reusable fragments (head, header, footer)
│   └── index.html     # Home page template
├── static/            # Copied verbatim into public/ (images, favicon, …)
├── hugo.toml          # Site configuration and menu definitions
└── CLAUDE.md          # Project brief and agent instructions
```

## Deployment

Pushes to `main` deploy automatically to GitHub Pages.
The live site is at **https://tadata123.github.io** (custom domain configured in repo settings).

To deploy a feature branch for review, open a pull request — GitHub Pages preview deployments are not configured, so testing happens locally.
