# Quickstart: Validate the Astro Upgrade

Prerequisites: Node 22.23.4 (`.tool-versions`), yarn.

1. **Baseline (before upgrading)**: `yarn install --frozen-lockfile && yarn clean && yarn build`. Note build time, `du -sh dist`, `find dist -type f | sort > baseline.txt` (outside the repo).
2. **Upgrade**: `yarn upgrade astro@^7.5.2` (or edit `package.json` then `yarn install`). Confirm only `package.json` and `yarn.lock` changed and `yarn why astro` shows 7.5.2.
3. **Build**: `yarn clean && yarn build`. Expect exit 0, no errors, no new warnings (SC-002). Compare file list and `dist` size to baseline (SC-005, within 10%).
4. **Preview**: `yarn serve`, open http://localhost:8000. Check `/` redirects to `/1`; click through all slides: text, images, layout (SC-001, SC-004).
5. **Navigation**: Right/Enter/Space forward, Left back, stops at first/last; swipe on touch; 200ms fade (FR-004).
6. **Dev server**: `yarn develop`, edit a slide, confirm live reload (US2).
7. **Docs**: grep for stale version text: `grep -rn "7\.4" CLAUDE.md .specify/memory`.
8. **CI**: push branch, confirm Netlify deploy preview is green (SC-003).
