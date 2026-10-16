<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Roadmap

Current capabilities implemented in the 0xTsoa codebase and planned future milestones.

---

## 1. Implemented in the Current Codebase (`v0.1.0`)

Everything listed below exists and runs in production today:

- **173 Validated Registry Entries (`configs/*/*.json`)**: Spanning 17 desktop categories (`dotfiles`, `wm`, `bar`, `widgets`, `launcher`, `notifications`, `dock`, `icons`, `cursors`, `gtk-theme`, `colorscheme`, `login`, `lockscreen`, `boot`, `extension`, `tool`, `resource`).
- **Zod 4 + Draft-07 JSON Schema (`src/lib/schema.ts` and `schema/config.schema.json`)**: Strict validation of pinned commit SHAs/tags, SHA-256 script hashes, SPDX licenses, and allowed screenshot hosts.
- **Automated Issue-to-PR Pipeline (`.github/workflows/issue-to-pr.yml` and `scripts/issue-to-config.ts`)**: Zero-code configuration submissions with automatic script SHA-256 calculation.
- **Automated Showcase Ingestion (`.github/workflows/ingest.yml` and `scripts/ingest-configs.ts`)**: Pre-renders upstream READMEs, discovers root repository screenshots, and ingests `showcase-submission` issues.
- **Nightly Upstream Sync (`.github/workflows/sync-upstream.yml` and `scripts/sync-upstream.ts`)**: Updates `source.ref`, `updatedAt`, `version`, and repository star counts (`src/generated/repo-stats.json`) every night at `02:23 UTC`.
- **GitHub Issues Voting Engine (`src/lib/votes.ts`, `scripts/ensure-vote-issues.ts`, `scripts/fetch-votes.ts`)**: One `[0xTsoa] <author>/<slug>` vote issue per config, counting `+1`, `heart`, and `hooray` reactions into `src/generated/votes.json` and `featured.json`.
- **Dual Vercel and GitHub Pages Deployment (`site.config.ts`, `vercel.json`, `.github/workflows/deploy.yml`)**: Automatic `BASE_PATH` and `SITE_URL` resolution, Pagefind static search index, sitemap generation, and `/index.json` public catalogue endpoint.

---

## 2. Open Catalog Gaps (Supported in `src/lib/schema.ts`, Awaiting First Entries)

The schema and catalogue filters already support these window managers, compositors, and theme styles, which currently have `0` entries in `configs/`:

- **Window Managers / Desktop Environments (`WMS`)**:
  - `river` (River Wayland compositor)
  - `xmonad` (XMonad X11 tiling window manager)
  - `herbstluftwm` (herbstluftwm X11 manual tiling window manager)
  - `xfce` (Xfce desktop environment)
  - `cinnamon` (Cinnamon desktop environment)
  - `cosmic` (System76 COSMIC Wayland desktop environment)
- **Theme Styles (`THEME_STYLES`)**:
  - `solarized` (Solarized Dark / Light palettes)

---

## 3. Future Roadmap (`TODO(maintainer)`)

No `TODO` comments or open roadmap milestones are currently hardcoded in `src/` or `scripts/`. Maintainers can define upcoming milestones below:

- `TODO(maintainer): Define whether --network validation (npx tsx scripts/validate-configs.ts --network) should be added as a required or scheduled check in .github/workflows/validate.yml.`
- `TODO(maintainer): Define localization roadmap (src/lib/schema.ts supports lang: 'en' | 'fr' and src/pages/contribuer.astro redirects to /contribute/; decide whether full multi-locale UI routing is planned).`
- `TODO(maintainer): Add upcoming CLI tooling, registry API extensions, or community event milestones here.`

---

**Previous**: [Glossary](Glossary) | **Next**: [Maintainers Guide](Maintainers-Guide)
