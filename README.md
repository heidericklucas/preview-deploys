# preview-deploys

[![Deploy](https://github.com/heidericklucas/preview-deploys/actions/workflows/deploy.yml/badge.svg)](https://github.com/heidericklucas/preview-deploys/actions/workflows/deploy.yml)
![License](https://img.shields.io/badge/license-MIT-blue)

**A self-contained demonstration of per-PR preview deploys.** Every pull request is built and
published to its own ephemeral URL, a bot comments the link on the PR, and the preview is torn
down automatically when the PR closes — using nothing but GitHub Actions and the built-in
`GITHUB_TOKEN` (no external service, no extra secrets).

The app itself is deliberately trivial — the **pipeline** is the point.

- **Production** → <https://heidericklucas.github.io/preview-deploys/> (deployed from `main`)
- **PR previews** → `…/preview-deploys/pr-preview/pr-<N>/` (one per open PR)

## How it works

Two workflows write to a single `gh-pages` branch that GitHub Pages serves:

| Workflow | Trigger | What it does |
| --- | --- | --- |
| [`deploy.yml`](.github/workflows/deploy.yml) | push to `main` | publishes `site/` to the root of `gh-pages` (keeping existing previews via `clean-exclude: pr-preview/`) |
| [`preview.yml`](.github/workflows/preview.yml) | `pull_request` opened / synchronized / reopened / **closed** | deploys `site/` to `gh-pages/pr-preview/pr-<N>/`, comments the URL on the PR, and removes it on close |

Each deploy stamps the short commit SHA and the ref into the page, so every preview visibly
serves its own commit.

```
push main ─▶ deploy.yml ─▶ gh-pages/            ─▶ Pages root
open PR  ─▶ preview.yml ─▶ gh-pages/pr-preview/pr-7/ ─▶ Pages preview + PR comment
close PR ─▶ preview.yml ─▶ removes pr-preview/pr-7/   ─▶ comment updated
```

## See it yourself

Open a pull request that changes anything under `site/`. Within a minute the **PR preview**
workflow comments a link to a live preview of your branch; close the PR and the preview (and
its files on `gh-pages`) are removed.

## Setup notes

GitHub Pages must be enabled for the repository with the source set to **Deploy from a branch
→ `gh-pages` / (root)**. The `deploy.yml` run on the first push to `main` creates that branch.

## Why this exists

Per-PR ephemeral previews are a high-value but fiddly piece of CI/CD. Isolating the pipeline
in its own small repo keeps it rock-solid and reusable, instead of bolting fragile preview
infrastructure onto a larger application.

## License

MIT
