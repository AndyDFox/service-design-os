# Changelog

## v0.3 (9 December 2026)

- Added the Scenario entity for current and future state. One current scenario, any number of future ones.
- Future scenarios store only what changes, using `replaces` links.
- Future records can exist from day one, linked to evidence or an assumption. Assumption is now core.
- New common fields: `scenarios`, `replaces`, `introduced_by`.
- Added ID prefixes and folders for every entity type.

## v0.2 (7 December 2026)

- Records stored as Markdown files with YAML frontmatter, not JSON.
- Editing routes: app forms, AI, then editing files directly.
- One template per entity type.

## v0.1 (16 November 2026)

- First data model: evidence, frontstage, backstage and problem-to-response layers, 16 core and 7 optional entities, JSON storage.
