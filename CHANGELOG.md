# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Documentation
- Documented the release process (dual remotes `origin` + `internal`, tagging, Forgejo API label/release, GitHub `gh` CLI label/release, version-from-CHANGELOG convention) in `docs/trmnlp-reference.md` § "Release process"; `AGENTS.md` scope discipline points to it.

## [v1.2.10] - 2026-12-08

### Fix
- API failures now render a proper error instead of a misleading empty state. Previously a 401 (expired/invalid token) made the views poll return Vikunja's error envelope, so Kanban View showed "No Kanban view is available for the selected project" and Task View showed "No tasks found". `src/transform.js` now detects error envelopes (`{code, message}`, code 11 = token missing/malformed/expired) and empty payloads (unreachable instance) in the polled `IDX_N` responses and returns `api_error`/`api_error_title`; all four frames in both view modes render a shared `api_error_block` (label--error chip + "Cannot load Vikunja" + actionable message, e.g. "update the Vikunja API Token in the plugin settings"). The token value is never rendered.

### Documentation
- Fixed stale cross-references between docs and code:
  - `AGENTS.md` View modes: Full portrait is now correctly described as horizontal Kanban (both orientations), matching the code since v1.2.3.
  - `docs/architecture.md` Display semantics: priority emphasis mapping updated to the 2-tier scheme used since v1.2.8 (priority 4–5 → `item--emphasis-3`, 2–3 → `item--emphasis-2`, 0–1 → none).
  - `docs/architecture.md` Kanban layout rules: Quadrant no longer grouped with the horizontal frames; it stacks vertically with Half Vertical.
  - `README.md`: `polling_url` example updated to the actual two-URL project-scoped format introduced in v1.2.9.
- Added an upstream-verification rule to `AGENTS.md` Technology rules: before implementing any change that uses a Liquid filter, a Framework 3.3 class, or a TRMNL runtime behavior, verify it against `usetrmnl/trmnl-liquid` and `usetrmnl/trmnl-framework` (via Context7 or raw GitHub source).
- Added `docs/trmnlp-reference.md` § "Choosing a reference source": a token/reach comparison of Context7 (low tokens, scoped snippets), raw GitHub source (higher tokens, full implementation), and web search (variable, prose guides), with a rule of thumb for when to use each.
- Documented the Docker smoke-test workflow as the standard interactive procedure: `docs/testing.md` §3 now covers starting the named `vikunja-trmnl-smoke` container (`trmnl/trmnlp:latest`, port 4567), verifying the API connection via `docker logs` (expect `— 200`, a `— 401` means the `.trmnlp.yml` token is invalid), restarting after edits (the server caches config/templates at startup), non-HTTP `lint`/`build` checks via `docker exec`, and stopping. `AGENTS.md` "Previewing the app" points to it; `bin/preview` remains the quick per-iteration check. Also removed a stale hardcoded home-directory path from the old §3 instructions.

## [v1.2.9] - 2026-10-11

### Fix
- Fixed "Transform timed out after 5s" in Kanban View. The transform previously made two sequential Vikunja API calls (project views, then bucket tasks) inside the 5s transform window, which could exceed the limit on slow responses. The project views endpoint is now fetched as a second polling URL, so it no longer counts against the transform budget; the transform reads it from `input.IDX_1` and makes only the single bucket-tasks call, now bounded by a 3s `AbortController` timeout.

### Change
- `src/settings.yml` polling URLs are now line-break separated: `/api/v1/projects/{id}/tasks` (task list) and `/api/v1/projects/{id}/views` (project views).
- `src/transform.js` normalizes input across single-URL (`input.data`) and multi-URL (`input.IDX_0.data`, `input.IDX_1`) polling shapes, so Task View is unaffected.
- `fetchJson` accepts an optional request timeout (default 3s).

### Documentation
- Updated `docs/architecture.md` data-flow diagram and request contract for the multi-polling-URL design.
- Updated `docs/filters.md` and `docs/user-stories.md` (US-006) to describe the pre-fetched views and bounded bucket fetch.

## [v1.2.8] - 2026-09-16

### Change
- Full Task View now uses `columns` with `data-overflow-cols="2"` to force exactly 2 columns instead of `data-overflow-max-cols` (best-fit) which collapsed to a single column on large frames. Uses the same relative due-date logic, compact card style, and layout approach as Half Horizontal.
- Removed `data-clamp="1"` from Half Horizontal and Half Vertical Task View titles — it conflicted with `text--wrap` by enforcing single-line truncation via `-webkit-line-clamp`. Long titles now wrap naturally.
- Updated priority emphasis mapping across all four Task View branches to handle Vikunja's 0–5 priority range: priorities 0–1 get no emphasis bar, 2–3 map to `item--emphasis-2`, and 4–5 map to `item--emphasis-3`. Uses range comparisons with string-to-number coercion instead of exact equality checks.

### Documentation
- Updated `src/shared.liquid` guidance to reflect the new emphasis mapping and removed obsolete `item--emphasis-1` reference.
- Updated `docs/ui-specifications.md` to describe the 0–5 priority range and the three-tier emphasis mapping (none / `item--emphasis-2` / `item--emphasis-3`).

## [v1.2.6] - 2026-09-14

### Fix
- Fixed priority-0 tasks displaying the flag icon and priority metadata across all views. The Liquid `{% if task.priority %}` and `{% if task.priority != "0" %}` conditions evaluated to `true` for numeric `0` because Liquid's `!=` does not coerce types (number `0` ≠ string `"0"`). Changed to `{% assign pnum = task.priority | default: 0 | plus: 0 %}{% if pnum > 0 %}` which properly coerces both number and string forms before comparison.

### Change
- Removed 8 redundant `{%- assign pnum = ... %}` lines across the four templates. Each task section now assigns `pnum` once and reuses it for the flag display gate.

### Documentation
- Updated `src/shared.liquid` guidance comments: corrected sort order (priority desc → due date asc), priority label (Highest 4, not Urgent 4), and quadrant description.
- Updated `src/transform.js` JSDoc to describe the actual sort order (priority desc → due date asc).

## [v1.2.5] - 2026-09-14

### Change
- Quadrant Kanban column titles and task metadata (due date, assignee, priority) are now hidden when the device is in landscape mode, recovering vertical space in this minimal 400×240 frame. Orientation is detected at runtime from `trmnl.device.{width,height}`; only the task title remains visible in landscape.
- Task sorting changed from `updated` descending to priority descending (highest first) then due date ascending (soonest first). Tasks without priority sort below prioritized tasks; tasks without a due date sort below dated tasks. This applies to both Task View and Kanban View across all frames.

### Documentation
- Updated `docs/view-behavior.md`, `docs/ui-specifications.md`, and `docs/testing.md` to describe the landscape-mode hiding behavior on the Quadrant frame.
- Updated `docs/user-stories.md`, `docs/architecture.md`, and `docs/filters.md` to describe the new sort order (priority desc → due date asc).

## [v1.2.4] - 2026-09-13

### Change
- Added a small inline SVG flag icon (`icon_flag`) followed by the priority number (1–5) in the metadata row, shown when the task has a non-zero priority. Defined as a capture in `src/shared.liquid` alongside the calendar and person icons.
- Refactored all metadata-row conditions to use a `show_meta` intermediate flag, avoiding Liquid `and`/`or` mixing that prevented the priority trigger from working when it was the only metadata field.
- Replaced the text prefix `due` with a small inline SVG calendar icon before every due-date label across all frames (Task View and Kanban View).
- Added a small inline SVG person icon before the first assignee name. In all views the assignee label sits next to the due-date label in a `flex gap--small` row instead of stacking vertically.
- Defined all SVG icons as Liquid capture variables (`icon_calendar`, `icon_person`, `icon_flag`) in `src/shared.liquid` so every view can reference them without duplication.
- Replaced the `bin/trmnlp` Docker wrapper (`docker run trmnl/trmnlp`) with a direct `trmnlp` gem invocation, since the project uses the local gem. Updated `AGENTS.md` "Running trmnlp" section to remove Docker references.
- Clarified that the assignee filter requires an exact match (no partial matches) in `src/settings.yml` help text and `docs/filters.md`.

### Documentation
- Updated `docs/ui-specifications.md` to describe the priority signal-bar icon, calendar icon, and person icon pattern, along with the inline metadata row.
- Documented the local preview server address as `http://127.0.0.1:4567/` (the `trmnlp serve` default port) in `README.md`, `docs/testing.md`, and `AGENTS.md`, including the `/render/*.html` route paths and short aliases.
- Noted that `trmnlp lint` must run under a UTF-8 locale (`LANG=en_US.UTF-8`) when invoked from the gem directly, otherwise it aborts with `invalid byte sequence in US-ASCII`.
- Bumped the pinned `trmnlp_preview` path in `AGENTS.md` from `0.11.0` to `0.12.0`.

## [v1.2.3] - 2026-09-12

### Feature
- Milestone: Kanban View now renders the correct visualization across **all** frame views and orientations — portrait and landscape — and has been validated in TRMNL OG, TRMNL X, and Kindle-class devices.
- Portrait **Full** frame now uses the same standard side-by-side Kanban as Landscape Full and Half Horizontal: top-aligned, equal-width columns (`stretch-x`) separated by full-height `divider--v stretch-y` vertical separators, centered full-width headers, and a horizontal `divider--h` under each header. Previously the portrait branch stacked columns vertically with horizontal dividers.

### Change
- Made the **Quadrant** Kanban task titles smaller for the minimal compact frame: task cards now use `text--small` (12px) instead of `title--small` (16px). Column headers remain at `title--small` (16px), and the Task View quad/layout is unchanged.
- Made the **Quadrant** Kanban and Task View due-date labels smaller too: they now use `label--gray text--small` instead of the invalid `label--xsmall` class (which fell back to the 16px base label size). They stay visually distinct from the normal task text via the gray color.
- Unified Kanban column classes through Liquid variables in `src/full.liquid` so the portrait and landscape branches share one markup block. Both now use the row container `flex flex--row flex--top h--full w--full gap`, so the board spans the full frame in every orientation.
- All Kanban frames (Full in both orientations, Half Horizontal, Half Vertical, Quadrant) now use `text--wrap` on task titles instead of `data-clamp="1"`, so long titles wrap naturally within their columns instead of truncating. Only Task View still uses `data-clamp`.
- Half Vertical and Quadrant Kanban containers and stacked columns now use `w--full` so the buckets span the full frame width instead of sizing to their content (done in the prior working tree).
- Half Horizontal now uses `w--full` on its row and `stretch-x` on its columns for shared equal widths, matching Landscape Full.

### Fix
- Corrected the local preview config values in `.trmnlp.yml` — the `select` custom fields (`view_mode`, `status_filter`, etc.) were storing the literal string `"[object Object]"`, which caused the View Mode dropdown to display "object Object" and the Kanban view to fall back to Task View. They now hold the real option values (`view_mode: kanban`, `status_filter: all`, …).
- Clarified that `status_filter: ''` behaves like `active` (keeps only `done === false` tasks), which silently strips done tasks from the Kanban Done column; `status_filter: all` keeps every status.

### Documentation
- Updated `docs/ui-specifications.md`, `docs/view-behavior.md`, `docs/architecture.md`, `docs/testing.md`, and `docs/user-stories.md` to describe Portrait Full as a standard horizontal (side-by-side) Kanban in both orientations, matching Half Horizontal and Landscape Full. Half Vertical and Quadrant remain vertically stacked with horizontal dividers.

## [v1.2.2] - 2026-09-12

### Change
- In Kanban View, the horizontal frames (Full landscape and Half Horizontal) now draw each column's vertical separator with `divider--v stretch-y` so the separators span the full column height and reach the bottom edge of the screen.
- The Kanban column header now has a visible separation from its tasks: a horizontal `divider--h` sits between the column title and the first task in the horizontal frames. Portrait frames are unchanged.
- Column titles in the horizontal Kanban frames are now centered on their columns. The header span uses `text--center` together with `w--full` so the centering spans the full column width.

### Documentation
- Updated `docs/ui-specifications.md`, `docs/view-behavior.md`, `docs/architecture.md`, and `docs/testing.md` to describe the full-height vertical separators (`divider--v stretch-y`) for the horizontal Kanban frames and the horizontal `divider--h`/centered full-width header pattern.

## [v1.2.1] - 2026-09-12

### Fix
- Fixed a rendering failure where `src/shared.liquid` contained stray control bytes that broke the Liquid comment blocks, producing an `Unknown tag 'endcomment'` error on all view routes. The file was restored to a clean state and the guidance comment edits were re-applied.

### Change
- In Task View, priority is now rendered with the framework's valid emphasis classes. Each task item uses `item--emphasis-1/2/3` (Urgent=4 → `item--emphasis-3`, High=3 → `item--emphasis-2`, Medium=2 → `item--emphasis-1`, otherwise no class) instead of the non-existent `item--meta-emphasis-*` class, which had no visual effect. This applies across the Full, Half Horizontal, Half Vertical, and Quadrant frames.

### Change
- Kanban column priority emphasis is now consistent across all four frames, replacing the previous mix of plain items (Full, Half Horizontal) and hardcoded `item--emphasis-3` (Half Vertical, Quadrant) with the same priority-to-emphasis mapping used in Task View.

### Documentation
- Updated `docs/architecture.md`, `docs/ui-specifications.md`, `docs/user-stories.md`, and the `src/shared.liquid` guidance comments to reference the valid `item--emphasis-1/2/3` classes instead of `item--meta-emphasis-*`.
- Clarified the `src/shared.liquid` filter-pipeline guidance: the due-date filter excludes the sentinel and overdue tasks, and project filtering uses a single project ID (empty = all projects).

## [v1.2.0] - 2026-09-11

### Documentation
- Added `docs/testing.md` — regression test checklist covering validation commands, render routes, Task/Kanban View checks, per-filter behavior, 1-bit accessibility, the single-project-ID change, and document-sync checks.

### Change
- Simplified project selection to a single project ID. The `multi_string_0385` (multi-string) field is replaced with a single `project_id` `number` field in `src/settings.yml`, and `polling_url` now uses `{{ project_id }}`. This removes the comma-separated multi-project logic, eliminates Kanban ambiguity (a single field satisfies Kanban View's requirement), and simplifies production configuration.

### Documentation
- Updated `docs/architecture.md`, `docs/filters.md`, `docs/ui-specifications.md`, `docs/user-stories.md`, and `AGENTS.md` to describe the single `project_id` setting.

## [v1.1.1] - 2026-09-11

### Change
- Improved readability of small gray text on 1-bit devices. Every small gray element — the muted done-column title (`title--small text--gray-50`) and the gray due-date label (`label--small label--gray` / `label--xsmall label--gray`) — now carries `1bit:text--black 1bit:text--regular` in all four frames and in both Task View and Kanban View. The `1bit:bg--`… `1bit:text--black` override restores full-contrast text on 1-bit palettes, and `1bit:text--regular` keeps the weight-based visual distinction rather than escalating to `label--inverted`.

### Documentation
- Updated `src/shared.liquid` color policy, `docs/ui-specifications.md`, and `docs/view-behavior.md` to document the `1bit:` override rule.

## [v1.1.0] - 2026-09-10

### Feature
- Kanban View now supports the Full frame in portrait orientation (480×800). The Full template detects its orientation at runtime from `trmnl.device.{width,height}` (portrait when `height > width`) and stacks Kanban columns vertically with horizontal dividers; landscape (800×480) keeps horizontal, top-aligned columns with vertical dividers.

### Change
- Quadrant Kanban columns are now stacked vertically (previously horizontal) to match Half Vertical/Full-portrait behavior.
- Rewrote `src/transform.js` with the full filtering pipeline (status, favorites, priority, progress, due-within, project, assignee, search), Kanban bucket retrieval for exactly one project, and `meta` output.
- Replaced the `Multi String` placeholder in `src/settings.yml` with a clear `Project Number` field.

### Documentation
- Added `docs/filters.md` documenting the transform filtering pipeline.
- Added `docs/view-behavior.md` (per-frame Kanban column direction and typography, including Full orientation).
- Updated `docs/architecture.md`, `docs/ui-specifications.md`, `docs/user-stories.md`, and `AGENTS.md` to reflect the orientation-aware Full frame and vertical Quadrant layout.

## [v1.0.1] - 2026-09-05
- Align Kanban views (Full, Half Horizontal, Half Vertical, Quadrant) to top.
- Added left‑alignment for Half Vertical columns.
- Enabled word‑wrap for Quadrant task titles by rendering titles in block elements without `data-clamp="1"`.
- Updated UI specifications to reflect the above changes.
- Updated documentation files (`AGENTS.md`, `docs/ui-specifications.md`).

## [v1.0.0] - 2026-09-05
- Initial release of the plugin with basic Kanban and Task View layouts.
