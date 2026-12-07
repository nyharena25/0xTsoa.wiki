<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Security Model

Technical reference for 0xTsoa's security controls, pinned references, SHA-256 checksums, host allowlists, HTML sanitization, and vulnerability reporting.

---

## 1. Pinned Commit and Tag References (`source.ref`)

To prevent silent upstream tampering after a configuration is reviewed:

- `source.repo` must use `https://` and reside on `github.com`, `gitlab.com`, or `codeberg.org` (`SOURCE_HOSTS` in `src/lib/schema.ts`).
- `source.ref` is validated by `isPinnedRef(ref)` in `src/lib/schema.ts`:
  - Must match a 40-character lowercase hexadecimal SHA-1 (`^[0-9a-f]{40}$`) or a version tag (`^(v?\d+(\.\d+)*([-+._][0-9A-Za-z.-]+)?|release-[0-9A-Za-z.-]+)$`).
  - Explicitly rejects moving branch names in `MOVING_REFS`: `main`, `master`, `dev`, `develop`, `HEAD`, `latest`, and `trunk`.

## 2. Install Script Pinning and SHA-256 Verification (`install.script`)

When a configuration includes an external `install.script`:

1. **Pinned Raw URL (`pinnedRawUrl`)**: `extractRawRef(url)` in `src/lib/schema.ts` parses the URL and extracts the embedded Git reference, requiring it to pass `isPinnedRef()`. Supported raw URL formats are:
   - `https://raw.githubusercontent.com/<owner>/<repo>/<ref>/<path>` or `https://raw.githubusercontent.com/<owner>/<repo>/refs/tags/<tag>/<path>` (note: `refs/heads/*` returns `null` and is rejected).
   - `https://github.com/<owner>/<repo>/raw/<ref>/<path>`
   - `https://gitlab.com/<owner-or-group>/<repo>/-/raw/<ref>/<path>`
   - `https://codeberg.org/<owner>/<repo>/raw/commit/<sha>/<path>` or `https://codeberg.org/<owner>/<repo>/raw/tag/<tag>/<path>`
2. **Mandatory SHA-256 Digest**: `install.script.sha256` must be a 64-character lowercase hex string (`^[0-9a-f]{64}$`).
3. **Remote Hash and Size Check (`verifyScriptHash` in `scripts/validate-configs.ts`)**:
   - When `npx tsx scripts/validate-configs.ts --network` runs, it downloads `install.script.url` with a 10-second timeout (`AbortSignal.timeout(10000)`).
   - Enforces a strict **1 MiB** (`1024 * 1024` bytes) size limit.
   - Computes `crypto.createHash('sha256')` on the downloaded buffer and fails if it does not match `install.script.sha256`.

## 3. Screenshot Host Allowlist (`ALLOWED_IMAGE_HOSTS`)

To prevent tracking pixels, arbitrary third-party requests, and unverified image origins, both `src/lib/schema.ts`, `scripts/validate-configs.ts`, and `astro.config.mjs` (`image.domains`) restrict external screenshot URLs to `ALLOWED_IMAGE_HOSTS` defined in `site.config.ts`:

- `raw.githubusercontent.com`
- `user-images.githubusercontent.com`
- `private-user-images.githubusercontent.com`
- `github.com`
- `i.imgur.com`
- `i.redd.it`
- `codeberg.org`
- `gitlab.com`

Local screenshots under `public/` (starting with `/` or `./`) are verified by `scripts/validate-configs.ts` using `fs.existsSync()` to confirm the file exists on disk.

## 4. Upstream README Sanitization (`src/lib/readme.ts`)

Because configuration detail pages render markdown fetched from external repositories, `src/lib/readme.ts` sanitizes all HTML through `sanitize-html` (`sanitizeAndRewriteHtml()`):

- **Allowed Tags**: Only safe structural, typographic, table, media, and SVG tags (`h1` to `h6`, `blockquote`, `p`, `a`, `ul`, `ol`, `nl`, `li`, `b`, `i`, `strong`, `em`, `strike`, `del`, `s`, `code`, `hr`, `br`, `div`, `table`, `thead`, `caption`, `tbody`, `tfoot`, `tr`, `th`, `td`, `pre`, `img`, `details`, `summary`, `span`, `kbd`, `input`, `svg`, `path`, `g`, `picture`, `source`, `video`, `sub`, `sup`). All `<script>`, `<iframe>`, `<object>`, `<embed>`, and `<style>` tags are stripped.
- **Allowed Schemes**: `http`, `https`, `mailto`, `data` (`javascript:` and `vbscript:` URLs are stripped).
- **Safe Link Attributes**: Every non-anchor `<a>` tag is rewritten with `rel="noopener noreferrer nofollow"` and `target="_blank"`.

## 5. CI Path Traversal and Shell Injection Protections

- **Workflow Input Handling (`.github/workflows/issue-to-pr.yml`)**: Issue bodies (`github.event.issue.body`) and author logins (`github.event.issue.user.login`) are passed via environment variables (`ISSUE_BODY`, `ISSUE_AUTHOR`) rather than interpolated into `run:` shell blocks.
- **Filesystem Containment (`scripts/issue-to-config.ts`)**: `safeReadPath()`, `safeOutputDir()`, and `safeOutputFile()` sanitize usernames and slugs (`replace(/[^a-zA-Z0-9_-]/g, '')`) and verify with `fs.realpathSync()` that all file reads and writes remain inside the repository working directory or OS temporary directory.

## 6. HTTP Security Headers (`vercel.json`)

The Vercel deployment configuration applies these response headers across all routes (`/(.*)`):
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`
- `Strict-Transport-Security: max-age=63072000; includeSubDomains`

## 7. ZeroTsoa CLI & Supply-Chain Security Controls (`cli/`)

The pure-Rust `zerotsoa` client enforces defense-in-depth protections locally and in CI:

- **Zero C / OpenSSL Surface**: Uses `ureq` + `rustls` and pure-Rust `flate2`/`tar` so static musl releases (`x86_64`, `aarch64`) have no dynamic C library attack surface.
- **Canonical `$HOME` Path Jail (`resolve_safe_home_target`)**: Resolves ancestor directories via `fs::canonicalize`, blocks symlink escapes outside `$HOME`, rejects `..` traversal, and refuses to write to protected paths (`~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube`, `~/.pki`, `~/.password-store`, `~/.config/gh`, `~/.config/0xtsoa`, `~/.local/state/0xtsoa`).
- **Archive Extraction Guards (`archive.rs`)**: Enforces strict zip-slip and symlink-target containment when extracting pinned commit tarballs.
- **BLAKE3 CAS Backups & WAL Recovery**: Every overwritten file is hashed with BLAKE3, stored and verified before mutation, and logged to an atomic write-ahead transaction log (`zerotsoa rollback` / `zerotsoa rollback --recover`).
- **Credential & Root Hygiene**: Refuses to run installs as root (`EUID=0`) and stores GitHub OAuth credentials with `0600` file permissions.
- **Manifest & Binary Attestation**: Static API v1 ships `/api/v1/manifest.sha256` covering every config and index file; `public/install.sh` refuses to install `zerotsoa` unless the archive matches `SHA256SUMS`; and `.github/workflows/attest-installers.yml` & `.github/workflows/cli-release.yml` publish GitHub Build Provenance Attestations.

## 8. What Is and Is Not Checked Automatically

| Checked Automatically | Not Checked Automatically (Requires User / Maintainer Review) |
| :--- | :--- |
| JSON schema types, string lengths, and regex patterns (`npm run validate` & `zerotsoa validate`) | Semantic behavior of arbitrary upstream scripts inside `install.steps[].commands` |
| Install-step lint rules & shared TS/Rust parity fixtures (`tests/fixtures/*.json`) | Contents of remote repositories cloned during Tier 2/3 `install.steps` |
| Folder name matching `author.github`, valid slug format, and PR repository ownership (`pr-ownership-check.yml`) | Whether an upstream Git tag is force-moved by the repository owner after merge |
| Multi-distro OS & package compatibility audit (`compat-bot.yml` across 6 distros) | Visual inspection of external screenshots |
| `source.ref`, `install.script.url`, and `install.script` SHA-256 (verified via `--scripts` / `--network` in `validate.yml` on PRs) | Runtime behavior of third-party upstream binaries |

## 9. How to Report a Security Vulnerability

If you discover a security vulnerability in the 0xTsoa platform, `zerotsoa` CLI, workflows, or a malicious configuration in `configs/`:

1. **Do not open a public GitHub issue** if the vulnerability could be exploited before a fix is deployed.
2. Report privately via [GitHub Security Advisories](https://github.com/nyharena25/0xTsoa/security/advisories/new).
3. Include the affected file path (`configs/<author>/<slug>.json`, `cli/`, or script path), reproduction steps, and impact assessment.

---

**Previous**: [Configuration Schema Reference](Configuration-Schema-Reference) | **Next**: [Voting and Approval](Voting-and-Approval)
