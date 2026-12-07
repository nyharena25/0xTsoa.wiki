<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# GitHub Actions Workflows

Complete operational reference for all active GitHub Actions workflows in `.github/workflows/`.

---

## Summary Table

| Workflow File | Name | Triggers | Purpose |
| :--- | :--- | :--- | :--- |
| `validate.yml` | Validate Configurations & Code | `pull_request` and `push` to `main` / `dev` | Runs `typecheck`, `validate --scripts`, changed-config `--network`, `build`, Vitest, ShellCheck, AND `validate-cli` (`cargo test`, `cargo clippy -D warnings`, `zerotsoa validate --json`). |
| `compat-bot.yml` | Compatibility Detector Bot | `pull_request` to `dev` (`configs/**`, `registry/packages.json`) | Runs `zerotsoa registry compat-bot --markdown` across Arch, Fedora, Ubuntu, Debian, NixOS, and Void and upserts a sticky PR comment + Job Summary. |
| `pr-ownership-check.yml` | PR Ownership Check | `pull_request` to `dev` (`configs/**`) | Verifies whether the PR author owns `source.repo` (matching `issue-to-pr` ownership parity for `zerotsoa publish` PRs). |
| `main-gate.yml` | Main Branch Gate | `pull_request` to `main` | Enforces that PRs into `main` originate strictly from `nyharena25/0xTsoa:dev`. |
| `issue-to-pr.yml` | Convert Issue Form to Pull Request | `issues` (`opened`, `edited`) with label `new-config` | Parses `new-config.yml` submissions, computes SHA-256, validates, and opens a PR targeting `dev`. |
| `claim-to-pr.yml` | Author Claim Verification | `issues` (`opened`, `edited`) with claim label | Processes author ownership claim issues via `scripts/claim-entry.ts`. |
| `entry-change.yml` | Entry Edit / Removal | `issues` (`opened`, `edited`) with change label | Processes verified author edit/removal requests via `scripts/entry-change.ts`. |
| `sync-upstream.yml` | Sync Upstream Repositories | `schedule` (`23 2 * * *` UTC), `workflow_dispatch` | Updates pinned commit SHAs, version tags, and forge star counts. |
| `attest-installers.yml` | Attest Installers & Manifest | `push` to `main` / `workflow_dispatch` | Generates GitHub Build Provenance Attestations for static installers and `/api/v1/manifest.sha256`. |
| `cli-release.yml` | Release `zerotsoa` CLI (Static musl) | `push` tags `cli-v*`, `workflow_dispatch` | Compiles static `x86_64-unknown-linux-musl` & `aarch64-unknown-linux-musl` tarballs, generates `SHA256SUMS`, attests provenance, and creates the GitHub Release. |
| `deploy.yml` | Deploy Static Site | `push` to `main`, `schedule` (`17 3 * * *` UTC), `workflow_dispatch` | Ensures vote issues exist, builds static site + API v1 + Pagefind, and deploys. |
| `check-live.yml` | Check Live Site | Post-deploy / `workflow_dispatch` | Verifies canonical URLs, sitemaps, and redirects on `https://0xtsoa.dev`. |
| `release.yml` | Production Fast-Forward Release | `workflow_dispatch` / release flow | Promotes verified `main` releases cleanly to `production`. |

> [!NOTE]
> Workflows rely exclusively on the automatic `secrets.GITHUB_TOKEN` provided by GitHub Actions — no external third-party secrets are required.

---

## 1. `validate.yml` (Validate Configurations & Code)

- **File**: `.github/workflows/validate.yml`
- **Triggers**:
  - `pull_request` modifying `configs/**`, `schema/**`, `src/**`, `scripts/**`, or `package.json`.
  - `push` to `main` modifying `configs/**` or `schema/**`.
- **Node.js Version**: `22`
- **What It Does**:
  1. Checks out the repository (`actions/checkout@v4`) and installs dependencies (`npm ci --ignore-scripts`).
  2. Runs `npm run validate` (`scripts/validate-configs.ts`) to check all JSON configs against `src/lib/schema.ts`, verify slug and folder naming, and verify image hostnames.
  3. Runs `npm run test` (`vitest run`) to execute the unit test suite.
  4. Runs `npm run build` (with `GITHUB_TOKEN`) to verify that `fetch-votes.ts`, `astro build`, and `pagefind --site dist` succeed without errors.

---

## 2. `issue-to-pr.yml` (Convert Issue Form to Pull Request)

- **File**: `.github/workflows/issue-to-pr.yml`
- **Triggers**: `issues` with activity types `[opened, edited]`, gated by job condition `if: contains(github.event.issue.labels.*.name, 'new-config')`.
- **Permissions**: `contents: write`, `pull-requests: write`, `issues: write`.
- **Node.js Version**: `20`
- **What It Does**:
  1. Checks out the repository and installs dependencies (`npm ci --ignore-scripts`).
  2. Writes `github.event.issue.body` to `temp_issue_body.md` safely via the `ISSUE_BODY` environment variable.
  3. Executes `npm run issue-to-config -- temp_issue_body.md "$ISSUE_AUTHOR"` (where `ISSUE_AUTHOR` is `github.event.issue.user.login`) to generate `configs/<author>/<slug>.json` and compute any missing install script SHA-256 hash.
  4. Removes `temp_issue_body.md` and runs `npm run validate`.
  5. Uses `peter-evans/create-pull-request` (`v6.1.0`, pinned to commit `c5a7806660adbe173f04e3e038b0ccdcd758773c`) to create or update branch `config/issue-${{ github.event.issue.number }}` with labels `automated-pr, community-config`.
  6. Uses `actions/github-script@v7` to post a confirmation comment on the originating issue.

---

## 3. `ingest.yml` (Ingest Visual Assets & Documentation)

- **File**: `.github/workflows/ingest.yml`
- **Triggers**:
  - `push` to `main` touching `configs/**`, `scripts/ingest-configs.ts`, or `.github/workflows/ingest.yml`.
  - `pull_request` targeting `main` touching those same paths.
  - `workflow_dispatch`.
- **Permissions**: `contents: read`.
- **Node.js Version**: `20`
- **What It Does**:
  1. Checks out the repository and installs dependencies.
  2. Creates `dist/data` and `src/generated`.
  3. Runs `npm run ingest -- --out dist/data/unified-showcase.json` with `GITHUB_TOKEN` to pre-render upstream READMEs, auto-discover root screenshots, and process open `showcase-submission` issues.
  4. Copies `dist/data/unified-showcase.json` to `src/generated/unified-showcase.json`.
  5. Uploads `dist/data/unified-showcase.json` as a workflow artifact named `unified-showcase-data` (retained for 7 days) via `actions/upload-artifact@v4`.

---

## 4. `sync-upstream.yml` (Sync Upstream Repositories)

- **File**: `.github/workflows/sync-upstream.yml`
- **Triggers**:
  - `schedule`: `cron: '23 2 * * *'` (nightly at `02:23 UTC`).
  - `workflow_dispatch`.
- **Permissions**: `contents: write`.
- **Concurrency**: Group `sync-upstream` (`cancel-in-progress: false`).
- **Node.js Version**: `22`
- **What It Does**:
  1. Checks out the repository and installs dependencies.
  2. Runs `npm run sync-upstream` (`scripts/sync-upstream.ts`) with `GITHUB_TOKEN` to move each config's `source.ref` to its latest default-branch commit SHA, refresh `updatedAt` and `version`, and write star counts to `src/generated/repo-stats.json`.
  3. Runs `npm run validate` to ensure all updated files remain valid.
  4. Checks `git diff --quiet`; if files changed, commits `configs` and `src/generated/repo-stats.json` as `github-actions[bot]` with message `chore: sync configs with upstream repositories` and pushes to `main`.

---

## 5. `deploy.yml` (Deploy Static Site to GitHub Pages)

- **File**: `.github/workflows/deploy.yml`
- **Triggers**:
  - `push` to `main`.
  - `schedule`: `cron: '17 3 * * *'` (nightly at `03:17 UTC`, after `sync-upstream.yml`).
  - `workflow_dispatch`.
- **Permissions**: `contents: read`, `pages: write`, `id-token: write`, `issues: write`.
- **Concurrency**: Group `pages` (`cancel-in-progress: false`).
- **Node.js Version**: `22`
- **What It Does**:
  1. Checks out the repository and installs dependencies.
  2. Runs `npm run vote-issues` (`continue-on-error: true`, with `GITHUB_TOKEN`) so every configuration in `configs/` has an open `[0xTsoa] <author>/<slug>` vote issue.
  3. Runs `npm run build` (which triggers `prebuild` -> `scripts/fetch-votes.ts`, then `astro build`, then `pagefind --site dist`). Because `GITHUB_ACTIONS` is set, `site.config.ts` resolves `SITE_URL` to `https://nyharena25.github.io` and `BASE_PATH` to `/0xTsoa`.
  4. Configures GitHub Pages (`actions/configure-pages@v5`), uploads `./dist` (`actions/upload-pages-artifact@v3`), and deploys to GitHub Pages (`actions/deploy-pages@v4`).

---

**Previous**: [Local Development](Local-Development) | **Next**: [Design System](Design-System)
