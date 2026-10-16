<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Maintainers Guide

Operational handbook for 0xTsoa maintainers covering issue triage, repository labels, pull request review, merging, upstream synchronization, and moderation.

---

## 1. Repository Labels Reference

The workflows and scripts in `0xTsoa` rely on specific GitHub labels. Never rename or delete these system labels:

| Label | Used By | Purpose |
| :--- | :--- | :--- |
| `new-config` | `.github/ISSUE_TEMPLATE/new-config.yml` and `.github/workflows/issue-to-pr.yml` | Triggers the `issue-to-pr` job when an issue is opened or edited. |
| `automated-pr` | `.github/workflows/issue-to-pr.yml` | Applied automatically to pull requests created by `peter-evans/create-pull-request`. |
| `community-config` | `.github/workflows/issue-to-pr.yml` | Marks pull requests containing community-submitted configurations. |
| `showcase-submission` | `.github/ISSUE_TEMPLATE/submit-showcase.yml`, `scripts/ingest-configs.ts`, `scripts/fetch-votes.ts` | Identifies open showcase issues scanned for reactions and ingestion. |
| `vote` | `site.config.ts` (`VOTE_LABEL`), `scripts/ensure-vote-issues.ts`, `src/lib/votes.ts` | Identifies `[0xTsoa] <author>/<slug>` sign-off issues. |

## 2. Triaging New Configuration Submissions

### Case A: Submission via `new-config.yml` Issue Form
1. When a user opens a `[Config]: ...` issue with label `new-config`, `.github/workflows/issue-to-pr.yml` runs automatically.
2. **If `issue-to-pr.yml` succeeds**:
   - A pull request titled `[Config Submission]: <issue title> (#<number>)` is opened from branch `config/issue-<number>`.
   - Review the generated `configs/<author>/<slug>.json` file in the pull request using the checklist in Section 3 below.
   - Note: `scripts/issue-to-config.ts` sets `author.github` to the GitHub login of the issue creator. If the issue creator submitted a third-party project authored by someone else, edit the PR branch to move the file to `configs/<upstream-author>/<slug>.json` and update `author.name` and `author.github` to match the upstream owner.
3. **If `issue-to-pr.yml` fails**:
   - Inspect the failed workflow run logs under the **Actions** tab (`Convert Issue Form to Pull Request`).
   - Common causes are a branch name in `Git Ref` (`main`), a screenshot URL on an unallowed host, or a slug shorter than 3 characters.
   - Reply on the issue asking the author to edit their issue body. Because `issue-to-pr.yml` triggers on `issues: [opened, edited]`, editing the issue automatically re-runs the bot and opens or updates the pull request.

### Case B: Direct Pull Request
1. Verify that `.github/workflows/validate.yml` and `.github/workflows/ingest.yml` pass on the PR.
2. Run remote network verification locally against the PR branch before merging (see Section 3).

## 3. Maintainer Review and Security Checklist

Before merging any pull request that adds or modifies `configs/<author>/<slug>.json`:

1. **Run Remote Network Validation**:
   Because `validate.yml` runs `npm run validate` without `--network`, run the network check locally to verify screenshot URLs, README reachability, and `install.script` SHA-256 integrity:
   ```bash
   npx tsx scripts/validate-configs.ts --network
   ```
2. **Audit `install.steps` and `install.script`**:
   - Read every command in `install.steps[].commands`.
   - Reject any submission that pipes unpinned remote scripts into `sh`/`bash`/`sudo`, downloads unverified binary executables, runs obfuscated base64/hex payloads, or modifies unrelated system files.
   - If `install.script` is set, open `install.script.url` in your browser and read the entire shell script.
3. **Verify Taxonomy and Tags**:
   - Confirm `category` accurately matches the project (`dotfiles`, `wm`, `bar`, `widgets`, `launcher`, `notifications`, `dock`, `icons`, `cursors`, `gtk-theme`, `colorscheme`, `login`, `lockscreen`, `boot`, `extension`, `tool`, `resource`).
   - Confirm `wm` is `"any"` if the project is not specific to a single window manager.
   - Confirm `tags` do not duplicate `wm`, `distros`, `displayServer`, or `themeStyle`.
4. **Verify Upstream Attribution**:
   - Confirm `license` matches the SPDX license declared in `source.repo`.
   - Confirm `author.github` and the parent folder name match the owner of `source.repo`.

## 4. Merging and Post-Merge Lifecycle

1. **Squash and Merge**: Use Conventional Commit format:
   `feat(config): add <author>/<slug>`
2. **Close Linked Issue**: If the PR came from `config/issue-<number>`, close issue `#<number>` once the PR is merged.
3. **Automatic Post-Merge Actions**:
   - Pushing to `main` triggers `.github/workflows/deploy.yml` (and Vercel's automatic Git deployment).
   - `deploy.yml` runs `npm run vote-issues` (`scripts/ensure-vote-issues.ts`), which creates the `[0xTsoa] <author>/<slug>` issue labeled `vote`.
   - `deploy.yml` then runs `npm run build` (`fetch-votes.ts` -> `astro build` -> `pagefind --site dist`) and deploys to GitHub Pages.
4. **Featuring Setups (`featured.json`)**:
   - `featured.json` holds `{ "pinned": [...] }` (up to 5 config IDs).
   - Note that `scripts/fetch-votes.ts` and `scripts/ingest-configs.ts` overwrite `featured.json` with the top 5 voted configurations whenever any configuration has `votes > 0`.

## 5. Schema Changes and Releases

If you modify `src/lib/schema.ts`:
1. Run `npm run schema` (`scripts/generate-schema.ts`) to update `schema/config.schema.json`.
2. Run `npm run check` and `npm run validate` (`tests/schema.test.ts` asserts that `schema/config.schema.json` is in sync with `src/lib/schema.ts`).
3. Commit both `src/lib/schema.ts` and `schema/config.schema.json` in the same pull request.

## 6. Moderation Guidelines

- **Vote Issues (`label:vote`)**: Keep comments on `[0xTsoa] <author>/<slug>` issues focused on constructive feedback and compatibility reports for that specific configuration. Hide or delete off-topic spam.
- **Archived Upstream Repositories**: If an upstream repository is archived by its author but remains a valuable reference setup, keep the entry and add `"archived"` to its `tags` array (currently 16 entries use the `archived` tag).
- **Deleted or Malicious Upstream Repositories**: If an upstream repository is deleted or turns malicious, remove `configs/<author>/<slug>.json` immediately via a commit to `main` and close its corresponding `[0xTsoa] <author>/<slug>` vote issue.

---

**Previous**: [Roadmap](Roadmap) | **Next**: [Community and Support](Community-and-Support)
