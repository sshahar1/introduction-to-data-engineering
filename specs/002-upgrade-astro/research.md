# Research: Upgrade Astro

Source: Astro `packages/astro/CHANGELOG.md` (7.4.8 to 7.5.2), `npm view astro@7.5.2`.

## Decision 1: Target version
- **Decision**: Latest stable 7.5.2, caret range `^7.5.2`, same major line as now (7.4.7).
- **Rationale**: Minor bump, no breaking changes per changelog; matches spec FR-001.
- **Alternatives**: Stay on 7.4.14 (latest 7.4.x) - smaller delta but not "latest"; rely on Dependabot - slower, unverified.

## Decision 2: Breaking-change impact
- 7.4.14: `image.domains`/`remotePatterns` protocol default, HTML escaping of non-strings, Solid preset, host-header validation (7.4.11). **Not used here**: no remote images, no Solid, static output, no SSR.
- 7.5.0: `file()` loader fails on parse errors. **Not used**: custom loader in `src/content.config.js`.
- 7.5.0: experimental `collectionMetadata`/`collectionStorageDrivers`: opt-in, not enabled.
- **Impact**: none expected. Deprecations: none.

## Decision 3: Runtime requirement
- `astro@7.5.2` engines: `node >=22.23.4`. Same as current pin, so no change to `.tool-versions`, `netlify.toml`, `package.json` engines, constitution. FR-007 satisfied by no-op.

## Decision 4: Behaviour worth verifying
- `ClientRouter` history/scroll handling changed in 7.5.0 -> manual navigation check.
- Image endpoint error codes and CSS-loading fixes -> compare built output.

## Decision 5: Docs
- `CLAUDE.md` says `^7.4.2` (stale); ADR-007 and the combined `adr.md` say "currently 7.4.x". Update to 7.5.x.
- Constitution wording "Astro 7.4 minimum" stays accurate (minimum Node is unchanged); leave as is.

## Open items
None. (Changelog read covered the first 100k chars; the relevant 7.5.x/7.4.x sections were in range.)
