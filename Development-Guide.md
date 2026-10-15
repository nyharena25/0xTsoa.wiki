# 🛠️ Development Guide

## Prerequisites

- Node.js 20+
- npm

## Commands

```bash
git clone https://github.com/nyharena25/0xtsoa.git
cd 0xtsoa
npm install
```
|Command	|What it does|
|---|---|
|npm run dev	|Starts the local dev server|
|npm run validate	|Checks every config against the schema|
|npm test	|Runs the Vitest suites|
|npm run check	|Runs Astro type checks and the tests|
|npm run schema	|Regenerates config.schema.json from the Zod schema|
|npm run votes	|Syncs vote counts|
|npm run build	|Builds the production site and the Pagefind index|
|npm run preview	|Serves the production build locally|

## Contribution flow
Branch off main.

Keep pull requests focused, one concern each.

Make sure npm run check passes.

Open a pull request with a clear description and screenshots for any UI change.