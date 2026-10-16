<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Showcase Submissions

How community showcase issues (`submit-showcase.yml`) are submitted, scored, and ingested by `scripts/ingest-configs.ts`.

---

## 1. Showcase Issue Template (`.github/ISSUE_TEMPLATE/submit-showcase.yml`)

In addition to full JSON registry specifications (`new-config.yml`), 0xTsoa provides a lightweight **Submit Linux Showcase Setup** form ([open form](https://github.com/nyharena25/0xTsoa/issues/new?template=submit-showcase.yml)) that applies the `showcase-submission` label and titles the issue `[Showcase]: <title>`.

### Form Fields
1. **Project Name** (`project_name`, required): Human-readable name of the desktop setup.
2. **Author GitHub Username** (`author_github`, required): GitHub username without `@`.
3. **Repository URL** (`repo_url`, required): Public GitHub repository URL (`https://github.com/...`).
4. **Linux Distribution** (`distribution`, required): `Arch`, `Ubuntu`, `Fedora`, `Debian`, `Gentoo`, or `Other`.
5. **Window Manager / Desktop Environment** (`wm`, required): `Hyprland`, `i3wm`, `GNOME`, `KDE Plasma`, `Sway`, `XFCE`, or `Other`.
6. **Short Description** (`short_description`, required): Brief overview of the desktop workflow, philosophy, and components.

## 2. How `scripts/ingest-configs.ts` Processes Showcase Issues

When `npm run ingest` runs (locally or via `.github/workflows/ingest.yml`):

1. **Local Config Ingestion (`ingestConfig`)**:
   - Scans all JSON files in `configs/<author>/<slug>.json` via `findConfigFiles()`.
   - For each config with a GitHub `source.repo`, runs two concurrent operations:
     - `fetchReadmeHtml()`: Calls `GET /repos/{owner}/{repo}/readme?ref={ref}` with header `Accept: application/vnd.github.html` (rewriting any `private-user-images.githubusercontent.com` UUIDs to `https://github.com/user-attachments/assets/<uuid>`), or falls back to raw markdown candidates (`README.md`, `.github/README.md`, `readme.md`, `README.markdown`, `docs/README.md`) rendered with `marked` and `sanitize-html`.
     - `fetchRootScreenshots()`: Calls `GET /repos/{owner}/{repo}/contents?ref={ref}` and discovers root-level `.png`, `.jpg`, `.jpeg`, and `.webp` files, merging new URLs into the entry's screenshot list.
2. **Showcase Issue Scanning (`fetchShowcaseIssues` and `processShowcaseIssue`)**:
   - Queries `GET /repos/{owner}/{repo}/issues?labels=showcase-submission&state=open&per_page=100` (filtering out pull requests).
   - Parses the markdown body with `parseShowcaseIssueBody()`.
   - Fetches issue reactions from `GET /repos/{owner}/{repo}/issues/{issue_number}/reactions` (`fetchIssueReactions()`) and counts `+1`, `heart`, and `hooray` reactions via `calculatePopularityScore()`.
3. **Matching or Creating Unified Entries**:
   - If the showcase issue matches an existing configuration in `configs/` (by `id` or by `owner/repo` from `source.repo`), its reaction score is added to `existing.popularityScore` and `existing.issueNumber` is recorded.
   - If the showcase issue represents a new setup not yet in `configs/`, `processShowcaseIssue()` synthesizes a `UserSubmittedConfig` object, runs `ingestConfig()` to fetch its README and root screenshots, and appends it to the unified list.
4. **Updating `featured.json`, `votes.json`, and `unified-showcase.json`**:
   - Incorporates existing vote counts from `src/generated/votes.json`.
   - Sorts the top 5 setups via `sortTopSetups(unifiedList, 5)` (by `popularityScore` descending, then `id` alphabetically) and writes them to `featured.json`.
   - Synchronizes updated popularity scores back to `src/generated/votes.json`.
   - Writes the enriched array to `src/generated/unified-showcase.json` (or the path passed via `--out`).

## 3. CLI Options for `scripts/ingest-configs.ts`

```bash
# Ingest all configs and open showcase issues into src/generated/unified-showcase.json
npm run ingest

# Write output to a custom file path (used by .github/workflows/ingest.yml)
npm run ingest -- --out dist/data/unified-showcase.json

# Ingest a single configuration file for testing
npm run ingest -- --file configs/end-4/dots-hyprland.json
```

---

**Previous**: [Upstream Sync](Upstream-Sync) | **Next**: [Architecture](Architecture)
