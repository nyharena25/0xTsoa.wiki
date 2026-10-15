# 📤 Submitting a Setup

## Option A: Issue form (recommended)

1. Open the **New configuration form**.
2. Fill in the name, slug, summary, WM, display server, distros, screenshots, source repo and a pinned ref.
3. Submit. The issue-to-config bot turns your answers into JSON, validates it and opens a pull request for you.
4. A maintainer reviews it and merges. 🎉

## Option B: Direct pull request

1. Fork the repo.
2. Create `configs/<your-github-username>/<slug>.json`.
3. Run `npm run validate && npm test`.
4. Open a pull request using the template.

## ✅ Submission checklist

- `source.ref` is a commit SHA or a tag, not `main` or `master`
- Any install script has a real SHA-256 checksum
- Screenshots come from approved hosts and use clean 1080p or 1440p captures
- Every screenshot has a meaningful alt text
- The slug is 3–48 characters long, using lowercase letters, digits and hyphens only