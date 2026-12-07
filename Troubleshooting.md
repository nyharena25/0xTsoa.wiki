<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Troubleshooting

Solutions for common validation errors, screenshot issues, script checksum mismatches, and local build failures.

---

## 1. Schema and Validator Errors (`npm run validate`)

### Error: `Folder author '<folder>' does not match author.github '<handle>'`
- **Cause**: `scripts/validate-configs.ts` checks `jsonRaw.author.github.toLowerCase() !== parsedPath.author.toLowerCase()`.
- **Fix**: Ensure the directory name under `configs/<author>/` matches `author.github` in the JSON file.

### Error: `Invalid slug '<slug>' in path. Must match ^[a-z0-9][a-z0-9-]{2,47}$`
- **Cause**: The JSON filename (without `.json`) contains uppercase letters, underscores, dots, or is shorter than 3 characters or longer than 48 characters.
- **Fix**: Rename the file using only lowercase letters (`a-z`), digits (`0-9`), and hyphens (`-`), starting with a letter or digit.

### Error: `[source.ref] source.ref must be a full commit SHA or a version tag`
- **Cause**: `source.ref` is set to a branch name like `main`, `master`, `dev`, `develop`, `HEAD`, `latest`, or `trunk`, or a truncated commit hash.
- **Fix**: Run `git ls-remote https://github.com/<owner>/<repo> HEAD` to get the full 40-character lowercase hex SHA, or use a version tag such as `v1.0.0`.

### Error: `[install.script.url] Script URL must be a raw file URL pinned to a full commit SHA or a version tag (no branch names)`
- **Cause**: `install.script.url` points to a HTML blob view (`/blob/`) instead of `/raw/`, or uses `main` / `refs/heads/main` in the path.
- **Fix**: Pin the raw URL to a 40-character commit SHA or version tag, for example:
  `https://raw.githubusercontent.com/<owner>/<repo>/<40-char-sha>/install.sh`

### Error: `SHA-256 hash mismatch! Declared: <expected>, Actual: <actual>`
- **Cause**: When running `npx tsx scripts/validate-configs.ts --network`, the downloaded script bytes at `install.script.url` produced a different SHA-256 digest than `install.script.sha256`.
- **Fix**: Replace `install.script.sha256` with the `Actual` 64-character lowercase hex hash printed by the validator, or compute it locally with:
  ```bash
  curl -fsSL "<install.script.url>" | sha256sum
  ```

### Error: `Screenshot hostname not in allowlist: <hostname>`
- **Cause**: A URL in `screenshots[].url` uses a host not listed in `ALLOWED_IMAGE_HOSTS` (`site.config.ts`).
- **Fix**: Host the image on one of the allowed domains: `raw.githubusercontent.com`, `user-images.githubusercontent.com`, `private-user-images.githubusercontent.com`, `github.com`, `i.imgur.com`, `i.redd.it`, `codeberg.org`, or `gitlab.com`.

### Error: `[install.steps] Each step id may appear only once`
- **Cause**: `install.steps` has two entries with the same `id` (for example, two `"deps"` steps).
- **Fix**: Merge commands of the same stage into a single step (`commands` array supports up to 30 commands per step), using at most one `"deps"`, one `"dotfiles"`, and one `"reload"` step.

---

## 2. Upstream README and Image Issues

### Images in Upstream README Are Broken on GitHub User Attachments
- **Cause**: GitHub's `private-user-images.githubusercontent.com/...?jwt=...` links expire after a few minutes when fetched via the GitHub HTML API.
- **How 0xTsoa Handles It**: Both `src/lib/readme.ts` (`normalizeGitHubImageUrl()`) and `scripts/ingest-configs.ts` extract the 36-character UUID from `private-user-images.githubusercontent.com` URLs and rewrite them to permanent `https://github.com/user-attachments/assets/<uuid>` URLs. If an cached README in `node_modules/.cache/0xtsoa-readme/` looks stale locally, delete the cache directory and rebuild:
  ```bash
  rm -rf node_modules/.cache/0xtsoa-readme
  npm run build
  ```

### Upstream README Section Does Not Appear on Detail Page
- **Cause**: `getRenderedReadme()` in `src/lib/readme.ts` could not find a README at `source.readme` (or any of the fallback paths `.github/README.md`, `README.md`, `readme.md`, `.github/readme.md`, `README.markdown`, `docs/README.md`) at the pinned `source.ref`. When `missing: true` is returned, `[slug].astro` cleanly omits the **Documentation** section rather than rendering an empty box.
- **Fix**: Check the exact path and casing of the README file in the upstream repository at `source.ref` and set `"readme": "path/to/README.md"` inside `source`.

---

## 3. Local Build and API Rate Limit Issues

### Warning: `GitHub API HTTP 403` or `60 req/hr` Rate Limit Reached
- **Cause**: Running `npm run ingest` or `npm run build` without `GITHUB_TOKEN` uses unauthenticated GitHub REST API requests (limited to 60 requests per hour per IP).
- **Fix**: Export a GitHub Personal Access Token (no special scopes needed for public repositories):
  ```bash
  export GITHUB_TOKEN=ghp_your_token_here
  npm run build
  ```

### Local Links Include `/0xtsoa/` Prefix Unexpectedly
- **Cause**: You copied `.env.example` to `.env` with `BASE_PATH=/0xtsoa` still set.
- **Fix**: Comment out or set `BASE_PATH=` (empty) in your local `.env` file when running `npm run dev` at `http://localhost:4321/`.

---

## 4. `zerotsoa` CLI & TUI Issues

### Warning: `Offline / remote registry unreachable` Banner
- **Cause**: Your machine is offline, or the target `--registry` URL could not be reached.
- **How `zerotsoa` Handles It**: Discovery commands (`ui`, `search`, `filter`, `compat`) fall back automatically to `~/.cache/0xtsoa/api-v1-index.json`, `./dist/api/v1/index.json`, or `./configs/*/*.json`. Local state commands (`installed`, `status`, `diff`, `rollback`, `uninstall`, `validate`) always work offline.

### Error: `zerotsoa: command not found` After Running `install.sh`
- **Cause**: `~/.local/bin` is not yet on your shell's `$PATH`.
- **Fix**: Add `export PATH="$HOME/.local/bin:$PATH"` to your `~/.bashrc` or `~/.zshrc` and reload your shell.

### Recovering an Interrupted Deployment Transaction
- **Cause**: A power loss or `SIGKILL` interrupted a deployment mid-write.
- **Fix**: Run `zerotsoa rollback --recover` to inspect incomplete write-ahead transaction logs (WAL) and restore every affected file from its BLAKE3 backup snapshot.

### Skipping the Launch Animation in Scripts or Minimal Terminals
- **Fix**: Pass `--no-anim` (or export `ZEROTSOA_NO_ANIM=1`). Output flags `--json` and `-q`/`--quiet` also suppress the animation automatically.

---

**Previous**: [FAQ](FAQ) | **Next**: [Glossary](Glossary)
