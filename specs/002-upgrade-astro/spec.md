# Feature Specification: Upgrade Astro to Latest Release

**Feature Branch**: `002-upgrade-astro` (spec directory; the working branch is `wt-mxxj0y8i`)

**Created**: 2026-12-21

**Status**: Draft

**Input**: User description: "Upgrade the astro version"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Deck keeps working on the newer site framework (Priority: P1)

The maintainer moves the deck from the site framework version it uses today (7.4.7) to the latest published release (7.5.2 at time of writing). Audience members and the presenter see no difference: every slide renders, navigation and transitions behave as before.

**Why this priority**: The deck is the product. An upgrade that changes or breaks slides has no value, so "nothing visibly changes" is the core outcome.

**Independent Test**: Build the production site, preview it, and click through all slides; compare to the pre-upgrade build.

**Acceptance Scenarios**:

1. **Given** the upgraded dependency, **When** the production build runs, **Then** it completes with no errors and no new warnings.
2. **Given** the built site, **When** every slide URL is opened, **Then** each loads with the same text, images and layout as before the upgrade.
3. **Given** the built site, **When** the presenter uses keyboard and swipe navigation, **Then** movement between slides and the fade transition behave as before, stopping at first and last slide.

---

### User Story 2 - Deploys stay green and supported (Priority: P2)

The maintainer wants the hosting build and the local development workflow to keep working with the new version, including the required runtime version, so future merges are not blocked.

**Why this priority**: The constitution requires a green production build and a green deploy preview before merge.

**Independent Test**: Open the pull request and confirm the deploy preview succeeds; run the dev server locally and confirm slides reload live.

**Acceptance Scenarios**:

1. **Given** the upgrade branch, **When** the hosting deploy preview builds, **Then** it succeeds.
2. **Given** the new version's runtime requirements, **When** they differ from the pinned runtime version, **Then** the pinned version and project docs are updated to match.
3. **Given** the dev server, **When** a slide file is edited, **Then** the change appears without a manual restart.

---

### Edge Cases

- The new release raises its minimum runtime version: the project's pinned runtime and constitution wording must be updated together.
- The new release deprecates or removes a setting used in the project configuration: the build must be fixed, not silenced.
- Image optimisation output changes (sizes, formats): images must still respect the 1920px cap and display correctly.
- Lockfile drift: only the project's single lockfile may change.
- A newer release is published while the work is in progress: target the latest stable at the time of implementation; no pre-release versions.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The project MUST use the latest stable release of the site framework at implementation time (7.5.2 at the time of writing), pinned in the dependency manifest and lockfile.
- **FR-002**: The production build MUST succeed with no errors and no new warnings compared to the pre-upgrade build.
- **FR-003**: Every existing slide MUST render with identical content, images and styling after the upgrade.
- **FR-004**: Keyboard navigation, swipe navigation, first/last-slide stop behaviour and the 200ms fade transition MUST behave as before.
- **FR-005**: The `/` to first-slide redirect, security headers and cache rules MUST keep working.
- **FR-006**: Any configuration or code change required by the upgrade MUST be made, with the reason noted in the commit or PR description.
- **FR-007**: If the new release changes the minimum supported runtime version, the pinned runtime version and every document stating it (project guide, constitution) MUST be updated consistently.
- **FR-008**: Project documentation that states the framework version MUST reflect the new version.
- **FR-009**: The upgrade MUST NOT add new runtime dependencies.

### Key Entities

- **Framework version**: the pinned release in the dependency manifest and lockfile; the single thing being changed.
- **Runtime version pin**: minimum supported runtime required by the framework; must stay consistent across config and docs.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of slides load successfully after the upgrade (zero missing or broken slides, zero broken images).
- **SC-002**: The production build completes with zero errors and zero new warnings.
- **SC-003**: The hosting deploy preview for the upgrade branch is green before merge.
- **SC-004**: A full click-through of the deck shows no visual or navigation differences versus the pre-upgrade build.
- **SC-005**: Build time and total site size stay within 10% of the pre-upgrade values.

## Assumptions

- "Latest" means the latest stable release published, not a pre-release.
- Upgrade is within the current major version line (7.x), so breaking changes are expected to be minimal.
- Dependabot already tracks this dependency; this feature is a deliberate, verified upgrade rather than an automated bump.
- No slide content, layout or feature changes are in scope; only what the upgrade requires.
- Related integration packages released alongside the framework are upgraded only if needed for compatibility.
