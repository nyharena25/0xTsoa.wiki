<div align="center">
  <a href="https://0xtsoa.vercel.app">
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
3. **Dual Deployment Adaptation (`site.config.ts`)**: `resolveBasePath()` and `resolveSiteUrl()` automatically adapt internal links (`withBase()`) and canonical URLs between root deployments on Vercel (`https://0xtsoa.vercel.app`, `BASE_PATH = ""`) and subpath deployments on GitHub Pages (`https://nyharena25.github.io/0xTsoa/`, `BASE_PATH = "/0xTsoa"`).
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
        Pagefind --> Live["Vercel (0xtsoa.vercel.app) & GitHub Pages"]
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

## 4. Application Routes (`src/pages/`)

| File | Route | Description |
| :--- | :--- | :--- |
| `src/pages/index.astro` | `/` | Landing page with `Hero.astro`, `Spotlight.astro` (Top 5), Quick Explore bar, and `Manifesto.astro`. |
| `src/pages/catalogue.astro` | `/catalogue/` | Interactive registry browser with `FilterSidebar.astro`, live grep search, favorites filter, sort selector, and pagination (`10` per page). |
| `src/pages/configs/[author]/[slug].astro` | `/configs/<author>/<slug>/` | Detailed configuration specification page with `SpecSubNav.astro`, `Accordion.astro`, `ScreenshotGallery.astro`, upstream README, keybindings table, `.sh` script generator, and JSON-LD (`SoftwareSourceCode` + `BreadcrumbList`). |
| `src/pages/contribute.astro` | `/contribute/` | Contributor onboarding page displaying PR and Issue Form instructions, security rules, and `schema/example.config.json`. |
| `src/pages/contribuer.astro` | `/contribuer/` | Legacy French route that redirects to `/contribute/` (excluded from sitemap in `astro.config.mjs` and redirected in `vercel.json`). |
| `src/pages/index.json.ts` | `/index.json` | Static JSON endpoint exporting an array of `CatalogueItem` objects for all 173 configurations. |

---

**Previous**: [Showcase Submissions](Showcase-Submissions) | **Next**: [Local Development](Local-Development)
