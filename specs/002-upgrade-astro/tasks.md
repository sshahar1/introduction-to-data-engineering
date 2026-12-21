---

description: "Task list for upgrading Astro to the latest 7.x release"
---

# Tasks: Upgrade Astro to Latest Release

**Input**: Design documents from `/specs/002-upgrade-astro/`

**Prerequisites**: plan.md, spec.md, research.md, quickstart.md

**Tests**: No automated test suite exists (constitution). Verification = `yarn build`, manual click-through, Netlify deploy preview. Use Node 22.23.4 (`.tool-versions`) for all builds.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup (baseline)

- [X] T001 (done on Node 24.18.1, 22.23.4 not installed locally; Netlify preview covers 22.23.4) Confirm Node 22.23.4 is active (`node -v`; use `mise`/`asdf` per `.tool-versions`) and run `yarn install --frozen-lockfile` at repo root
- [X] T002 Record baseline on 7.4.7: `yarn clean && yarn build`, note build time, `du -sk dist`, and save `find dist -type f | sort` to `$TMPDIR/astro-baseline.txt` (outside the repo)

---

## Phase 3: User Story 1 - Deck keeps working on the newer framework (Priority: P1) MVP

**Goal**: Astro 7.5.2 installed; build and all slides render unchanged.

**Independent Test**: `yarn build` exits 0 with no new warnings; click through every slide in `yarn serve` with no differences.

- [X] T003 [US1] Re-check latest stable with `npm view astro version`; set `"astro"` to that version (`^7.5.2` today) in `package.json` and run `yarn install` to update `yarn.lock` (only these two files may change; no `package-lock.json`)
- [X] T004 [US1] Verify `yarn why astro` shows the new version and `git status` shows no new dependencies added
- [X] T005 [US1] Run `yarn clean && yarn build`; confirm exit 0, no errors, no warnings beyond baseline (fix cause in `astro.config.mjs` or `src/content.config.js` if the build demands it; do not silence)
- [X] T006 [US1] Compare to T002 baseline: file list diff, `dist` size and build time within 10%; confirm generated image widths stay <= 1920px in `dist/_astro/`
- [ ] T007 [US1] Run `yarn serve`; open http://localhost:8000, confirm `/` redirects to `/1` and click through all slides in `src/slides/` checking text, images, layout
- [ ] T008 [US1] In the preview, verify Right/Enter/Space forward, Left back, stop at first/last slide, swipe (devtools touch emulation), and 200ms fade (`src/scripts/navigation.js`, `src/layouts/Deck.astro`)

**Checkpoint**: US1 done = MVP; upgrade is safe to merge from a rendering standpoint.

---

## Phase 4: User Story 2 - Deploys stay green and supported (Priority: P2)

**Goal**: Dev workflow, runtime pin, docs and Netlify preview all consistent with new version.

**Independent Test**: Deploy preview green; dev server live-reloads; no stale version text.

- [X] T009 [US2] Check `npm view astro@<new version> engines.node`; if it is not `>=22.23.4`, update `.tool-versions`, `netlify.toml` (`NODE_VERSION`), `package.json` engines, and the runtime line in `.specify/memory/constitution.md` together; otherwise record "no change" in the PR description
- [X] T010 [P] [US2] Update the astro version line in `CLAUDE.md` (Key Dependencies, currently `^7.4.2`) to match `package.json`
- [X] T011 [P] [US2] Update "currently 7.4.x" to the new minor in `.specify/memory/adr.md` and `.specify/memory/adr/ADR-007.md`
- [ ] T012 [US2] Run `yarn develop`, edit a slide file in `src/slides/`, confirm live reload, then revert the edit
- [X] T013 [US2] Run `yarn format` and confirm no diff on files under `src/` or `*.mjs`
- [ ] T014 [US2] Commit (husky hook must pass, no `--no-verify`), push, open PR with dependency justification (none added) and runtime-pin note; confirm Netlify deploy preview is green

---

## Phase 5: Polish

- [X] T015 Run `grep -rn "7\.4" CLAUDE.md .specify/memory README.md` and fix any remaining stale framework version text
- [X] T016 Delete the baseline file from T002; confirm `git status` shows only the intended files

---

## Dependencies & Execution Order

- Setup (T001-T002) before everything; T002 must run before T003 (needs 7.4.7).
- US1 (T003-T008) sequential; blocks US2's T014.
- US2: T009 after T003; T010 and T011 parallel [P] (different files); T012-T013 after T003; T014 last.
- Polish after US2.

### Parallel Example

```text
T010 CLAUDE.md update  ||  T011 ADR updates
```

## Implementation Strategy

- **MVP**: Phases 1 + 3 (T001-T008).
- Then Phase 4 for docs, runtime-pin check and the green deploy preview required by constitution III before merge.
- Rollback: `git revert` the upgrade commit (only `package.json` and `yarn.lock` plus docs).
