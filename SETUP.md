# SETUP — lasthope2007 / lasthope2007

Everything in this repository is upload-ready. This file documents the few
GitHub settings and personalization points behind the profile. Keep it in the
repository — it is the operating manual for the automation.

## 1. Repository layout

```
README.md                  the profile itself (rendered on the profile page)
SETUP.md                   this file
LICENSE                    MIT
.gitignore                 keeps build output out of the main branch
assets/                    9 original SVGs — 4 in dark/light pairs + 1 divider
.github/workflows/snake.yml      contribution snake generation
.github/workflows/validate.yml   continuous QA (SVG / YAML / asset references)
```

## 2. First upload

1. Upload every file and folder at the repository root of
   `lasthope2007/lasthope2007` (README.md, SETUP.md, LICENSE, .gitignore,
   `assets/`, `.github/`).
2. Keep the default branch named `main` — relative image paths and workflow
   triggers assume it.
3. On the first push, two workflows run automatically:
   - **PROFILE · asset & markup QA** — validates the repository (about 1 min).
   - **SNAKE · contribution grid** — generates the snake and creates the
     `output` branch (about 1–2 min).
4. After the snake run finishes, the two snake images in section
   `06 · CONTRIBUTION GRID` resolve. Until then they show as unloaded
   images — that is expected and self-heals.

## 3. Workflows

### snake.yml — contribution grid

- **Action:** `Platane/snk/svg-only@v3` (maintained, SVG-only — no extra deps).
- **Runs:** nightly at 03:17 UTC, on every push to `main`, and manually from
  the Actions tab (*Run workflow*).
- **Outputs:** `github-contribution-grid-snake.svg` (light) and
  `github-contribution-grid-snake-dark.svg?palette=github-dark` (dark).
- **Publishing:** `crazy-max/ghaction-github-pages@v4` force-pushes `dist/`
  to the orphan `output` branch — no history bloat, nothing committed to
  `main`.
- **Permissions:** `contents: write` only — the minimum required to create
  the `output` branch. Uses the built-in `GITHUB_TOKEN`; no secrets to add.

### validate.yml — continuous QA

- **Runs:** on pushes and pull requests to `main`, and manually.
- **Checks:** every SVG parses as XML; every workflow parses as YAML; every
  local asset referenced by `README.md` exists on disk.
- **Permissions:** `contents: read` only.

## 4. GitHub settings

- Actions are enabled by default — nothing to configure.
- If the snake job ever fails with a permission error (some organization
  policies override the workflow's explicit `permissions` block):
  **Settings → Actions → General → Workflow permissions → "Read and write
  permissions"**.
- No secrets, no third-party apps, no external tokens.

## 5. External services (optional)

- **github-readme-stats** (section `05 · TELEMETRY`) renders live statistic
  cards from the public GitHub API. It is the only external service used.
  To remove it, delete section 05 — everything else is fully
  self-contained.

## 6. Personalization points

- `02 · FOCUS` — plain markdown table rows.
- `03 · STACK` — entries are verified against current public repositories;
  update them when new repositories ship.
- `04 · SELECTED WORK` — same; add a new row per repository (link,
  one-line description, language, live URL).
- Snake file names live in two places that must stay in sync:
  `snake.yml` (`outputs:`) and `README.md` (section 06 image URLs).

## 7. Theme notes

- The four main visuals exist as dark/light pairs, wired with GitHub's
  `<picture>` + `prefers-color-scheme` syntax — deliberate treatments, not
  an inversion.
- All motion is native SVG (SMIL) — no JavaScript, no GIFs. If a renderer
  disables animation, every asset still shows its complete, finished
  composition.
