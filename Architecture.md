<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Architecture

Technical overview of 0xTsoa's zero-database static architecture, build pipeline, routing, and data flow.

---

## 1. Architectural Principles

0xTsoa is designed around four engineering constraints:

1. **Zero Database**: All configuration specifications are plain JSON files in `configs/<author>/<slug>.json`. Community votes and showcase submissions live in GitHub Issues and are snapshotted into `src/generated/*.json` at build time.
2. **Single Schema Source of Truth**: `src/lib/schema.ts` defines the Zod 4 schema (`configSchema`) shared across Astro Content Collections (`src/content.config.ts`), CI validation (`scripts/validate-configs.ts`), the issue-to-config bot (`scripts/issue-to-config.ts`), and the exported Draft-07 JSON Schema (`schema/config.schema.json`).
3. **Dual Deployment Adaptation (`site.config.ts`)**: `resolveBasePath()` and `resolveSiteUrl()` automatically adapt internal links (`withBase()`) and canonical URLs between root deployments on Vercel (`https://0xtsoa.dev`, `BASE_PATH = ""`) and subpath deployments on GitHub Pages (`https://nyharena25.github.io/0xTsoa/`, `BASE_PATH = "/0xTsoa"`).
4. **Static HTML + Offline Search**: Astro pre-renders every route at build time (`output: 'static'` in `astro.config.mjs`), and Pagefind indexes the generated `dist/` directory for client-side full-text search.

## 2. End-to-End Data Flow Diagram

```mermaid
flowchart TD
    subgraph Submission["1. Configuration Submission"]
        IF["Issue Form (new-config.yml)"] -->|issue-to-pr.yml| ITC["scripts/issue-to-config.ts"]
        ITC -->|Creates branch config/issue-N| PR["Pull Request"]
        Direct["Contributor Fork"] -->|"configs/author/slug.json"| PR
    end

    subgraph Validation["2. CI Validation (validate.yml)"]
        PR --> VC["scripts/validate-configs.ts"]
        VC --> VT["Vitest Suite (npm test)"]
        VT --> DryBuild["Dry-Run Build (npm run build)"]
    end

    subgraph Nightly["3. Nightly Maintenance"]
        DryBuild -->|"Maintainer Merge"| Main["main branch (configs/*/*.json)"]
        CronSync["sync-upstream.yml (02:23 UTC)"] -->|"git ls-remote + Forge APIs"| Main
        CronSync -->|Updates star counts| Stats["src/generated/repo-stats.json"]
    end

    subgraph BuildDeploy["4. Build & Deploy (deploy.yml / Vercel)"]
        Main --> EVI["scripts/ensure-vote-issues.ts"]
        EVI -->|Creates missing label:vote issues| GHIssues["GitHub Issues (vote & showcase-submission)"]
        GHIssues -->|"scripts/fetch-votes.ts (prebuild)"| Votes["src/generated/votes.json & featured.json"]
        Main --> AstroBuild["astro build"]
        Stats --> AstroBuild
        Votes --> AstroBuild
        AstroBuild -->|"Fetches & sanitizes upstream READMEs"| Dist["dist/ Static HTML + /index.json"]
        Dist --> Pagefind["pagefind --site dist"]
        Pagefind --> Live["Vercel (0xtsoa.dev) & GitHub Pages"]
    end
```

## 3. Upstream README Rendering Pipeline (`src/lib/readme.ts`)

When `astro build` renders `/configs/<author>/<slug>/` (`src/pages/configs/[author]/[slug].astro`), it calls `getRenderedReadme(entry.id, data.source)`:

```mermaid
flowchart LR
    Start["getRenderedReadme(id, source)"] --> Local{"configs/<id>.md exists?"}
    Local -->|Yes| Render["renderMarkdownToGithubHtml()"]
    Local -->|No| Cache{"node_modules/.cache/0xtsoa-readme/<id>-<ref>.html?"}
    Cache -->|Yes| Sanitize["sanitizeAndRewriteHtml()"]
    Cache -->|No| RawFetch["Fetch Raw Candidates (README.md, .github/README.md, docs/README.md)"]
    RawFetch -->|200 OK| Render
    RawFetch -->|All Failed| ApiFallback["GitHub API /repos/{owner}/{repo}/readme?ref={ref}"]
    ApiFallback -->|200 OK| Sanitize
    ApiFallback -->|Failed| Missing["Return { html: '', missing: true }"]
    Render --> Sanitize
    Sanitize --> WriteCache["Write Disk Cache & Return HTML"]
```

During rendering and sanitization:
- **Heading Normalization**: In `src/pages/configs/[author]/[slug].astro`, `<h1>` through `<h5>` tags in the upstream README are shifted down (`h3` to `h6`) so they do not conflict with the page's own `<h1>` and `<h2>` document hierarchy.
- **Image URL Normalization (`normalizeGitHubImageUrl`)**:
  - Rewrites expiring `private-user-images.githubusercontent.com` URLs or `/assets/<uuid>` paths to permanent `https://github.com/user-attachments/assets/<uuid>`.
  - Resolves root-relative (`/path`) and directory-relative (`./path` or `path`) image sources against the pinned raw repository URL (`https://raw.githubusercontent.com/<owner>/<repo>/<ref>/...`).
- **README Screenshot Extraction (`extractScreenshotsFromReadme`)**: Extracts content images from the rendered README (filtering out `shields.io`, `starchart.cc`, `badgen.net`, `avatars.githubusercontent.com`, CI badges, and icon SVGs) and merges them into the page's `ScreenshotGallery.astro` component.

## 4. Application Routes & Static Registry API v1 (`src/pages/`)

| File | Route | Description |
| :--- | :--- | :--- |
| `src/pages/index.astro` | `/` | Landing page with `Hero.astro`, `Spotlight.astro` (Top 5), Quick Explore bar, and `Manifesto.astro`. |
| `src/pages/catalogue.astro` | `/catalogue/` | Interactive registry browser with `FilterSidebar.astro`, live grep search, favorites filter, sort selector, and pagination (`10` per page). |
| `src/pages/docs/index.astro` | `/docs/` | Guides and topic hub featuring **Start here** editorial guides (`What is ricing?`, `ZeroTsoa CLI`, `Install safely`, `Match GTK & Qt`) and categorized topic pages. |
| `src/pages/docs/[guide].astro` | `/docs/<guide>/` | Hand-written MDX guides from `guides/*.mdx` (including `/docs/zerotsoa-cli/` and `/docs/ricing/`) with sticky TOC, `TechArticle` + `FAQPage` JSON-LD, and copyable code blocks. |
| `src/pages/docs/[topic].astro` | `/docs/<topic>/` | Auto-generated comparison pages for every live WM, compositor, desktop part, and palette. |
| `src/pages/cli.astro` | `/cli/` | Pure-Rust `zerotsoa` CLI & Guided TUI installation and command overview. |
| `src/pages/configs/[author]/[slug].astro` | `/configs/<author>/<slug>/` | Detailed configuration page with Option A (manual steps), Option B (attested `install.sh`), Option C (`zerotsoa` CLI), screenshots, sanitized README (with copy buttons on every code block), and keybindings. |
| `src/pages/configs/[author]/[slug]/config.json.ts` | `/configs/<author>/<slug>/config.json` | Canonical Schema v1.1 JSON consumed and SHA-256 verified by `zerotsoa`. |
| `src/pages/api/v1/index.json.ts` | `/api/v1/index.json` | Static Registry API v1 index consumed by `zerotsoa` CLI, compact search, and TUI. |
| `src/pages/api/v1/packages.json.ts` | `/api/v1/packages.json` | Cross-distro package translation map (`registry/packages.json`, 48 curated packages). |
| `src/pages/api/v1/manifest.sha256.ts` | `/api/v1/manifest.sha256` | SHA-256 integrity manifest covering all 175 static API v1 and config endpoints. |
| `public/install.sh` | `/install.sh` | POSIX `sh` bootstrapper downloading static musl `zerotsoa` binaries and verifying `SHA256SUMS`. |
| `src/pages/contribute.astro` | `/contribute/` | Contributor onboarding page displaying `zerotsoa publish`, Issue Form, and PR instructions. |
| `src/pages/index.json.ts` | `/index.json` | Legacy lightweight JSON catalogue array. |

## 5. Pure-Rust CLI Monorepo Workspace (`cli/`)

`cli/` is a Cargo workspace sharing exact validation and classification rules with TypeScript via `tests/fixtures/*.json`:

- **`cli/crates/zerotsoa-core`**: Schema v1.1 validation, install-step linting, command classification, cross-distro package translation, HTTP/TLS registry client (`ureq` + `rustls`) with offline fallback and custom taps merging, verified tarball extraction, transactional Tier 1 & Tier 2/3 deployment (`deploy.rs`, `executor.rs`), BLAKE3 CAS backups, WAL rollback, `lock.toml`, Compatibility Detector Bot (`compat.rs`), and GitHub OAuth / PR publishing (`github.rs`, `publish.rs`).
- **`cli/crates/zerotsoa-cli`**: Clap CLI entrypoint (`main.rs`), BD-Brick launch animation (`banner.rs`), compact inline search (`search_ui.rs`), full guided 3-step TUI (`tui.rs`), and universal light/dark theme palette (`theme.rs`).

## 6. Branch & Release Promotion Flow

All frontend, CLI, and registry PRs target **`dev`**. Releases promote strictly via **`dev` → `main`** (enforced by `.github/workflows/main-gate.yml`) → **`production`** (`https://0xtsoa.dev`). Static CLI releases trigger on `cli-v*` tags via `.github/workflows/cli-release.yml`.

---

**Previous**: [Showcase Submissions](Showcase-Submissions) | **Next**: [Local Development](Local-Development)
