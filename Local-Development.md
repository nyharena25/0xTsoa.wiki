<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Local Development

How to clone 0xTsoa, configure environment variables from `.env.example`, run `npm` scripts, execute Vitest tests, and build the Pagefind search index locally.

---

## 1. Prerequisites

- **Node.js**: `>= 20` (specified in `package.json` `engines.node`; CI workflows use Node.js `22`).
- **Rust (`cargo` / `rustc` / `clippy`)**: Required if developing or testing the `cli/` workspace (`zerotsoa`).
- **ShellCheck** *(optional, run in CI)*: Validates `public/install.sh`, `src/lib/installer-runtime.sh`, and generated `install.sh` scripts.
- **Git**: Required for cloning and for running `scripts/sync-upstream.ts` (`git ls-remote`).
- **npm**: Standard Node package manager (lockfile: `package-lock.json`).

## 2. Cloning and Installing

```bash
git clone https://github.com/nyharena25/0xTsoa.git
cd 0xTsoa
npm install
```

## 3. Environment Variables (`.env.example`)

0xTsoa runs out of the box without a `.env` file, defaulting to `https://0xtsoa.dev` and `BASE_PATH=""` in local development (`site.config.ts`). If you want to customize repository targets or provide a GitHub token to avoid the 60 requests/hour anonymous API rate limit, copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

### Variables Defined in `.env.example` and `site.config.ts`

| Variable | Value in `.env.example` | Default in `site.config.ts` | Purpose |
| :--- | :--- | :--- | :--- |
| `REPO_OWNER` | `nyharena25` | `ghOwnerPart \|\| 'nyharena25'` | GitHub repository owner used for API queries and links. |
| `REPO_NAME` | `0xtsoa` | `ghRepoPart \|\| '0xTsoa'` | GitHub repository name. |
| `SITE_URL` | `https://nyharena.github.io` | `'https://0xtsoa.dev'` (or `https://<owner>.github.io` in GitHub Actions) | Public site origin used for canonical URLs, OpenGraph tags, and `sitemap-index.xml`. |
| `BASE_PATH` | `/0xtsoa` | `''` locally and on Vercel/Netlify/Cloudflare; `/${REPO_NAME}` in GitHub Actions | Base path prefix applied by `withBase()`. Leave unset or `""` when running `npm run dev` at `http://localhost:4321/`. |
| `GITHUB_TOKEN` | `# GITHUB_TOKEN=ghp_...` | `undefined` | Optional GitHub Personal Access Token. Increases GitHub API rate limits from 60 to 5,000 req/hr and is required to run `npm run vote-issues` or fetch `showcase-submission` reactions in `npm run votes`. |

## 4. Complete `npm` Scripts Reference (`package.json`)

| Command | Underlying Execution | When to Use |
| :--- | :--- | :--- |
| `npm run dev` | `astro dev` | Starts the local development server with hot module replacement at `http://localhost:4321/`. |
| `npm run prebuild` | `tsx scripts/fetch-votes.ts` | Automatically invoked by `npm` before `npm run build` to refresh `src/generated/votes.json`. |
| `npm run build` | `astro build && pagefind --site dist` | Compiles all static pages into `dist/` and builds the Pagefind search bundle in `dist/pagefind/`. |
| `npm run preview` | `astro preview` | Serves the compiled `dist/` directory locally so you can test the production build and Pagefind search. |
| `npm run check` | `astro check && vitest run` | Runs `@astrojs/check` TypeScript/Astro diagnostics followed by the full Vitest test suite. |
| `npm test` | `vitest run` | Runs all unit tests in `tests/` once. |
| `npm run validate` | `tsx scripts/validate-configs.ts` | Validates all 173 JSON files in `configs/<author>/<slug>.json`. Pass `-- --network` to also verify remote screenshot URLs, README URLs, and script SHA-256 checksums. |
| `npm run schema` | `tsx scripts/generate-schema.ts` | Regenerates `schema/config.schema.json` whenever `src/lib/schema.ts` is modified. |
| `npm run votes` | `tsx scripts/fetch-votes.ts` | Manually runs the vote counter script to update `src/generated/votes.json` and `featured.json`. |
| `npm run sync-upstream` | `tsx scripts/sync-upstream.ts` | Polls upstream repositories via `git ls-remote` and forge APIs to update `source.ref`, `updatedAt`, `version`, and `src/generated/repo-stats.json`. |
| `npm run vote-issues` | `tsx scripts/ensure-vote-issues.ts` | Ensures every config has a corresponding `[0xTsoa] <author>/<slug>` issue labeled `vote` (requires `GITHUB_TOKEN`). |
| `npm run ingest` | `tsx scripts/ingest-configs.ts` | Pre-renders READMEs and discovers root screenshots into `src/generated/unified-showcase.json`. |
| `npm run issue-to-config` | `tsx scripts/issue-to-config.ts` | CLI converter: `npm run issue-to-config -- <issue-body.md> <github-author>`. |

## 5. Building and Testing the Rust CLI (`cli/`)

```bash
# Run all Rust unit & TS/Rust parity fixture tests (23 tests)
cargo test --manifest-path cli/Cargo.toml

# Run Clippy with strict warnings-as-errors (same check as validate-cli in CI)
cargo clippy --manifest-path cli/Cargo.toml --all-targets -- -D warnings

# Build the local zerotsoa binary (./cli/target/debug/zerotsoa)
cargo build --manifest-path cli/Cargo.toml

# Test locally against your built dist/ registry
npm run build
./cli/target/debug/zerotsoa --registry "file://$PWD/dist"
./cli/target/debug/zerotsoa --registry "file://$PWD/dist" search
./cli/target/debug/zerotsoa validate --json
./cli/target/debug/zerotsoa registry compat-bot --markdown --only configs/yalter/niri-desktop.json
```

## 6. Running the Web Test Suite (`tests/`)

The repository uses **Vitest 5** (`vitest run`). The test suite in `tests/` covers every core module and script:

- `tests/schema.test.ts`: Tests `configSchema`, `isPinnedRef()`, `extractRawRef()`, `idFromPath()`, `readmeRawUrl()`, `rawToBlobUrl()`, validates `schema/example.config.json`, and checks that `schema/config.schema.json` matches `buildJsonSchema()`.
- `tests/filters.test.ts`: Tests `filterConfigs()`, `paginate()`, `parseQueryToFilters()`, and `filtersToQueryString()`.
- `tests/readme.test.ts`: Tests `parseGitHubRepo()`, `normalizeGitHubImageUrl()`, `normalizeGitHubLinkUrl()`, `extractScreenshotsFromReadme()`, and `getRenderedReadme()`.
- `tests/votes.test.ts`: Tests `votesFromIssues()`, `listVoteIssues()`, `getTop5Configs()`, and `getDiscussionUrlForConfig()`.
- `tests/sync-upstream.test.ts`: Tests `latestVersionTag()` sorting and filtering.
- `tests/issue-to-config.test.ts`: Tests `parseIssueBody()`, `parseCommands()`, `parseChecked()`, and `convertIssueToConfig()`.
- `tests/ingest-configs.test.ts`: Tests `parseShowcaseIssueBody()`, `calculatePopularityScore()`, `sortTopSetups()`, `fetchReadmeHtml()`, `fetchRootScreenshots()`, and `ingestConfig()`.

## 6. How Pagefind Indexing Works

Pagefind (`pagefind --site dist`) runs as the second half of `npm run build`:
- Each detail page (`src/pages/configs/[author]/[slug].astro`) marks its main specification container with `data-pagefind-body` and embeds hidden metadata spans:
  - `data-pagefind-meta="wm"`
  - `data-pagefind-meta="author"`
  - `data-pagefind-meta="distros"`
- The catalogue card list (`src/pages/catalogue.astro`) is marked with `data-pagefind-ignore` so search results point directly to canonical specification pages rather than duplicate catalogue cards.
- Note: Because Pagefind indexes the static HTML in `dist/`, Pagefind search assets (`/pagefind/pagefind.js`) are generated during `npm run build` and can be tested locally with `npm run build && npm run preview`.

---

**Previous**: [Architecture](Architecture) | **Next**: [GitHub Actions Workflows](GitHub-Actions-Workflows)
