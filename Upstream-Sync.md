<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Upstream Sync

How `scripts/sync-upstream.ts` and `.github/workflows/sync-upstream.yml` keep every configuration synchronized with its upstream Git repository.

---

## 1. Purpose

In 0xTsoa, every `configs/<author>/<slug>.json` requires `source.ref` to be a pinned 40-character commit SHA or version tag rather than a moving branch name like `main`. Without automation, authors would have to open a new pull request every time they push a commit or tag a release in their dotfiles repository.

`scripts/sync-upstream.ts` (`npm run sync-upstream`) solves this by polling all upstream repositories in parallel (concurrency pool size of `8`) and updating four pieces of metadata while preserving immutable reproducibility.

## 2. What `sync-upstream.ts` Updates

For every JSON file under `configs/<author>/<slug>.json`:

1. **`source.ref` (Latest Commit SHA)**:
   - Runs `git ls-remote <source.repo> HEAD` (with `GIT_TERMINAL_PROMPT=0` and a 60-second timeout).
   - If the returned `HEAD` is a valid 40-character hex SHA (`^[0-9a-f]{40}$`) and differs from the current `data.source.ref`, it updates `data.source.ref = head`.
2. **`updatedAt` (Last Commit Sync Date)**:
   - Whenever `source.ref` moves to a new commit SHA, `data.updatedAt` is updated to today's UTC date (`YYYY-MM-DD`).
3. **`version` (Latest Version Tag)**:
   - Runs `git ls-remote --tags --refs <source.repo>` to list all remote tag references.
   - Filters tags through `latestVersionTag(tags)`, which matches `VERSION_TAG = /^v?\d+(\.\d+)*$/` (ignoring pre-releases and non-version tags) and performs numeric version comparison (`v1.10.0 > v1.9.2`).
   - If a version tag is found, sets `data.version = version`. If the repository has no matching version tags, deletes `data.version`.
4. **Upstream Star Count (`src/generated/repo-stats.json`)**:
   - Calls `fetchStars(repoUrl)` against the appropriate forge REST API (15-second timeout):
     - **GitHub**: `https://api.github.com/repos/<owner>/<repo>` (`stargazers_count`, uses `Bearer ${GITHUB_TOKEN}` if set)
     - **Codeberg**: `https://codeberg.org/api/v1/repos/<owner>/<repo>` (`stars_count`)
     - **GitLab**: `https://gitlab.com/api/v4/projects/<url-encoded-owner-repo>` (`star_count`)
   - Writes all star counts sorted alphabetically by configuration ID into `src/generated/repo-stats.json`. These star counts power the **Most popular** (`sort=popular`) catalogue sort and break ties in the default **Most approved** (`sort=votes`) sort.

### What Stays Untouched
Screenshot URLs (`screenshots[].url`) and external install scripts (`install.script.url`) remain pinned to their own commit SHAs or tags so existing previews and verified SHA-256 script hashes never break when `source.ref` advances.

## 3. Schedule and Workflow (`.github/workflows/sync-upstream.yml`)

The workflow runs automatically on a nightly cron schedule and can also be triggered manually:

- **Schedule**: `cron: '23 2 * * *'` (`02:23 UTC` every night, running 54 minutes before the `03:17 UTC` nightly deployment in `deploy.yml`).
- **Manual Trigger**: `workflow_dispatch`.
- **Permissions**: `contents: write`.
- **Execution Steps**:
  1. Checks out the repository and sets up Node.js 22.
  2. Installs dependencies with `npm ci --ignore-scripts`.
  3. Runs `npm run sync-upstream` with `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`.
  4. Runs `npm run validate` to guarantee that every updated config still passes schema validation.
  5. If `git diff --quiet` detects changes, commits `configs` and `src/generated/repo-stats.json` as `github-actions[bot]` with message `chore: sync configs with upstream repositories` and pushes to `main`.

---

**Previous**: [Voting and Approval](Voting-and-Approval) | **Next**: [Showcase Submissions](Showcase-Submissions)
