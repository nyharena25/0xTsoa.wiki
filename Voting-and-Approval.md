<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Voting and Approval

How 0xTsoa collects community sign-offs via GitHub Issues and compiles vote counts at build time without a database.

---

## 1. Architecture of the Voting System

0xTsoa replaces traditional backend databases with GitHub Issues and REST API reaction counters (`site.config.ts`, `src/lib/votes.ts`, `scripts/ensure-vote-issues.ts`, and `scripts/fetch-votes.ts`).

### Key Constants (`site.config.ts`)
- **`VOTE_LABEL`**: `'vote'`
- **`voteIssueTitle(id)`**: `` `[0xTsoa] ${id}` `` (for example, `[0xTsoa] end-4/dots-hyprland`)
- **`POSITIVE_REACTIONS` (`src/lib/votes.ts`)**: `['+1', 'heart', 'hooray']`
- **`VOTE_TITLE_RE` (`src/lib/votes.ts`)**: `/^\[0xTsoa\]\s+([\w.-]+\/[\w.-]+)$/`

## 2. Automatic Creation of Vote Issues (`scripts/ensure-vote-issues.ts`)

When `.github/workflows/deploy.yml` runs on `main` (or when a maintainer runs `npm run vote-issues` with `GITHUB_TOKEN`):

1. `scripts/ensure-vote-issues.ts` scans every `configs/<author>/<slug>.json` to build the list of configuration IDs (`<author>/<slug>`).
2. It calls `listVoteIssues(owner, repo, token)` (`src/lib/votes.ts`), which paginates `GET /repos/{owner}/{repo}/issues?labels=vote&state=all&per_page=100`.
   - If the GitHub API returns an error status, `listVoteIssues()` throws an error immediately so the script never mistakes a failed listing for missing issues and never creates duplicates.
3. It ensures the `vote` label exists (`POST /repos/{owner}/{repo}/labels`, color `18181b`, description `"Community sign-off for a configuration"`).
4. For every config ID that does not yet have an issue titled `[0xTsoa] <id>`, it creates a new issue (`POST /repos/{owner}/{repo}/issues`) linking to `${SITE_URL}${withBase('/configs/' + id + '/')}` and inviting users to react to the issue body.

## 3. How Users Vote (Sign-Off)

Every configuration card (`src/components/ConfigCard.astro`) and detail sub-navigation bar (`src/components/SpecSubNav.astro`) renders a `VoteButton.astro` component (**Sign-Off**):

- Clicking **Sign-Off** opens the URL returned by `getDiscussionUrlForConfig(configId)` (`src/lib/votes.ts`).
- If `src/generated/votes.json` already contains the issue's `discussionUrl`, the button links directly to `https://github.com/nyharena25/0xTsoa/issues/<number>`.
- If the configuration was just added and its vote issue URL is not in `votes.json` yet, `getDiscussionUrlForConfig()` falls back to an exact-title GitHub Issues search URL:
  `https://github.com/nyharena25/0xTsoa/issues?q=is%3Aissue+label%3Avote+in%3Atitle+%22%5B0xTsoa%5D+<author>%2F<slug>%22`
- On the GitHub issue page, reacting to the top post with `+1` (thumbs up), `heart`, or `hooray` registers your vote.

## 4. Build-Time Vote Synchronization (`scripts/fetch-votes.ts`)

Because `"prebuild": "tsx scripts/fetch-votes.ts"` is configured in `package.json`, every `npm run build` (as well as `npm run votes`) refreshes `src/generated/votes.json`:

1. **Vote Issues (`votesFromIssues`)**: Calls `listVoteIssues(owner, repo, token)`. Because `nyharena25/0xTsoa` is a public repository, this step works even without a `GITHUB_TOKEN` (such as on anonymous Vercel builds). For each issue matching `VOTE_TITLE_RE`, it sums `issue.reactions['+1'] + issue.reactions['heart'] + issue.reactions['hooray']`.
2. **Showcase Submission Issues (when `GITHUB_TOKEN` is set)**: Scans open issues labeled `showcase-submission`, fetches their reactions via `fetchIssueReactions()`, computes `calculatePopularityScore()`, and adds those points to the matching `targetId` in `votesMap`.
3. **Resilient Fallback**: If the GitHub API is unreachable during step 1 and `src/generated/votes.json` already exists on disk, `fetch-votes.ts` logs a warning and keeps the existing `votes.json` so builds never fail offline.
4. **Updating `featured.json`**: If any configurations have `votes > 0`, `fetch-votes.ts` sorts them by votes descending and writes the top 5 IDs to `featured.json` (`{ "pinned": [...] }`).

## 5. How Votes Affect the Spotlight and Catalogue

- **Homepage Spotlight (`getTop5Configs` in `src/lib/votes.ts`)**: Places the IDs listed in `featured.json` (`pinned`) first in exact order, then fills any remaining slots (up to 5 total) with the highest-voted configurations from `src/generated/votes.json`.
- **Catalogue Default Sort (`src/pages/catalogue.astro` and `src/lib/filters.ts`)**: The default sort (`sort=votes`, labeled **Most approved**) orders configurations by `votes` descending and uses upstream repository `stars` (`src/generated/repo-stats.json`) to break ties.

---

**Previous**: [Security Model](Security-Model) | **Next**: [Upstream Sync](Upstream-Sync)
