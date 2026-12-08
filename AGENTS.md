# AGENTS.md

## Project

Vikunja is a TRMNL e-paper plugin. It retrieves task data from Vikunja and renders Task View or Kanban View using Liquid and TRMNL Framework 3.3.

## Shared references

Before changing behavior, consult:

- `docs/user-stories.md`: functional requirements and Gherkin acceptance criteria.
- `docs/architecture.md`: data flow, API boundaries, runtime requirements, and technology decisions.
- `docs/ui-specifications.md`: frame-specific visual rules and UI acceptance checklist.
- `docs/view-behavior.md`: per-frame Kanban column direction and typography.
- `docs/testing.md`: regression-test checklist for validating behavior changes.
- `docs/trmnlp-reference.md`: trmnlp commands, CI setup, plugin structure, gem install, Liquid/framework reference links, and MCP servers.
- `src/settings.yml`: public TRMNL plugin settings.
- `src/transform.js`: API retrieval, filtering, sorting, and view-mode data preparation.

## Technology rules

- Use Liquid for all TRMNL view templates.
- Use supported filters from `trmnl-liquid` when they solve a presentation problem.
- Follow TRMNL Framework 3.3 classes and conventions.
- **Before implementing any change that uses a Liquid filter, a Framework 3.3 class, or a TRMNL runtime behavior, verify it against the upstream sources first:**
  - `usetrmnl/trmnl-liquid` — actual filter implementations (via Context7 `/websites/help_trmnl_en`, or raw source via the GitHub connector on `usetrmnl/trmnl-liquid`).
  - `usetrmnl/trmnl-framework` — actual CSS class definitions and component markup (via Context7 `/websites/trmnl_framework`, or raw source via the GitHub connector on `usetrmnl/trmnl-framework`).
  - Prefer Context7 for a quick scoped answer (token-efficient); escalate to the raw GitHub source when you need the full implementation, exact signatures, or edge-case behavior.
  - See `docs/trmnlp-reference.md` § "Choosing a reference source" for a token/reach comparison.
- Keep API access, network errors, filtering, sorting, and normalization in `src/transform.js`.
- Keep presentation and layout decisions in the Liquid templates.
- Preserve the shared title bar in `src/shared.liquid`.
- Do not add custom CSS when Framework 3.3 utilities can express the requirement.
- Do not change settings.xml without asking user explicit permission and proposing exact changes first.
- Use the <https://github.com/usetrmnl/trmnlp> tool to help in development.

For Liquid documentation, TRMNL custom filters, Framework 3.3 references, and MCP server setup, see `docs/trmnlp-reference.md`.

## Plugin structure

Do not create more files than the structure below, unless requested by the user.

```
.
├── .github/workflows/trmnl.yml
├── .gitignore
├── .trmnlp.yml
├── bin/trmnlp
├── docs/            # architecture.md, filters.md, testing.md, trmnlp-reference.md,
│                    # ui-specifications.md, user-stories.md, view-behavior.md
└── src/             # full.liquid, half_horizontal.liquid, half_vertical.liquid,
                     # quadrant.liquid, shared.liquid, settings.yml, transform.js
```

## View modes

- `Task View` is the default and uses the existing task-list layouts.
- `Kanban View` requires a project number.
- Kanban data must preserve the API-defined bucket order.
- Kanban columns must preserve empty buckets and show visible task counts.
- Full (both landscape and portrait), and Half Horizontal use horizontal, top-aligned columns with vertical dividers.
- Half Vertical and Quadrant stack statuses vertically in API order with horizontal dividers.
- The Full frame detects its orientation at runtime from `trmnl.device.{width,height}` (portrait when `height > width`), but both orientations render the same horizontal Kanban layout.
- Keep spacing between column headers and tasks, and between task rows.

## Editing rules

- Update the relevant user story before changing behavior.
- Update `docs/ui-specifications.md` before changing visual behavior.
- Keep changes focused and avoid unrelated refactoring.
- Preserve existing public setting keys and APIs unless a requirement explicitly changes them.
- Never commit tokens, API credentials, Cloudflare secrets, or local machine addresses intended only for development.
- Do not place secrets in `src/settings.yml`.
- Local preview credentials belong in the ignored `.trmnlp.yml` file.

## Validation

Run these checks after changes:

```sh
node --check src/transform.js
ruby -e 'require "yaml"; YAML.safe_load_file("src/settings.yml"); puts "settings YAML OK"'
LANG=en_US.UTF-8 /opt/homebrew/lib/ruby/gems/4.0.0/gems/trmnl_preview-0.12.0/bin/trmnlp lint
git diff --check
```

`trmnlp lint` reads the Liquid files as UTF-8; if `LANG` is unset it aborts with `invalid byte sequence in US-ASCII`. Prefix the command with `LANG=en_US.UTF-8` (as above) or export it first.

For layout changes, always run the local preview with `bin/preview` (see **Previewing the app** below). Check all four routes — `/render/full.html`, `/render/half_horizontal.html`, `/render/half_vertical.html`, `/render/quadrant.html` (short aliases `/full`, `/half_horizontal`, `/half_vertical`, `/quadrant` also work). Verify populated, empty, filtered, completed, and error states when relevant.

## Previewing the app

Use `bin/preview` for local testing — **always run it after each implementation iteration**. Do not hand-roll `trmnlp serve` invocations or start ad-hoc servers.

```sh
bin/preview                 # start server + open the full view
bin/preview half_vertical   # start server + open a specific view
bin/preview --no-open       # start server only (no browser)
bin/preview --stop          # stop the running server
```

The script starts `trmnlp serve --bind 0.0.0.0 --port 4567`, reuses an already-running server, waits until the port answers, and records the PID at `/tmp/kilo-trmnl-preview-4567.pid`. Access the preview at `http://localhost:4567/<view>`, and `http://localhost:4567/data` for the current merge variables. To test Kanban View locally, set `view_mode: kanban` in the ignored `.trmnlp.yml` and restart the server.

For interactive smoke tests with the user, use the named Docker container `vikunja-trmnl-smoke` (`trmnl/trmnlp:latest`, project mounted at `/plugin`, port 4567) — the full start/verify/restart/exec-check/stop procedure is in `docs/testing.md` §3. `bin/preview` stays the quick local check after each iteration.

## Scope discipline

Do not commit changes, create branches, or modify unrelated user work unless explicitly requested. Never use destructive Git commands to discard existing changes.

Two remotes are configured and kept parallel: `origin` (public GitHub) and `internal` (Forgejo at git.miguelduarte.eu). Push `main` and tags to both, fast-forward only. The full release procedure (tag, label, release on both) is in `docs/trmnlp-reference.md` § "Release process".
