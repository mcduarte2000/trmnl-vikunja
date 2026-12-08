# trmnlp Reference

Stable reference for the `trmnlp` tooling used by this plugin. Consult this file when you need command syntax, CI setup, or gem install details — it is not required reading for ordinary template work.

## Plugin structure

```
.
├── .github
│   └── workflows
│       └── trmnl.yml
├── .gitignore
├── .trmnlp.yml
├── bin
│   └── trmnlp
├── docs
│   ├── architecture.md
│   ├── filters.md
│   ├── testing.md
│   ├── ui-specifications.md
│   ├── user-stories.md
│   └── view-behavior.md
└── src
    ├── full.liquid
    ├── half_horizontal.liquid
    ├── half_vertical.liquid
    ├── quadrant.liquid
    ├── shared.liquid
    ├── settings.yml
    └── transform.js
```

| File | Purpose |
| --- | --- |
| `.github/workflows/trmnl.yml` | GitHub Actions workflow — lints every PR, deploys to TRMNL on `main` |
| `.gitignore` | Keeps `trmnlp build` output out of version control |
| `.trmnlp.yml` | Local dev-server config — not uploaded to TRMNL |
| `docs/` | Requirements, architecture, and regression-test documentation |
| `src/full.liquid` | Markup for the full screen |
| `src/half_horizontal.liquid` | Top or bottom half of a stacked mashup |
| `src/half_vertical.liquid` | Left or right half of a side-by-side mashup |
| `src/quadrant.liquid` | One quarter of a 2x2 mashup |
| `src/shared.liquid` | Reusable markup included by the other templates |
| `src/settings.yml` | Plugin configuration — uploaded to TRMNL |
| `src/transform.js` | API retrieval, filtering, sorting, and view-mode data preparation |

## Commands

| Command | Description |
| --- | --- |
| `trmnlp init NAME` | Start a new plugin project |
| `trmnlp serve` | Start a local dev server |
| `trmnlp build` | Generate static HTML files, or PNGs with `--png` |
| `trmnlp lint` | Check plugin code against TRMNL best practices |
| `trmnlp login` | Authenticate with TRMNL server |
| `trmnlp list` | List private plugins from TRMNL server |
| `trmnlp clone NAME ID` | Copy a plugin project from TRMNL server |
| `trmnlp pull` | Download latest plugin settings from TRMNL server |
| `trmnlp push` | Upload latest plugin settings to TRMNL server |
| `trmnlp version` | Show version |

`trmnlp lint` exits non-zero when it finds issues, so you can gate CI on it. Run `trmnlp help` for all flags.

### Running trmnlp

The `bin/trmnlp` script is a convenience wrapper for the `trmnlp` gem. It passes all arguments through to `trmnlp` directly, so commands like `bin/trmnlp serve`, `bin/trmnlp lint`, and `bin/trmnlp build` work from the project root.

You can modify the `bin/trmnlp` script to set up environment variables (plugin secrets, etc.) before running the server.

## Creating a new plugin

```sh
trmnlp init [my_plugin]  # generate
cd [my_plugin]
trmnlp serve             # develop locally
trmnlp login             # authenticate
trmnlp push              # upload
```

## Modifying an existing plugin

```sh
trmnlp login                   # authenticate
trmnlp clone [my_plugin] [id]  # first download
cd [my_plugin]
trmnlp serve                   # develop locally
trmnlp push                    # upload
```

## Building static files

`trmnlp build` renders every view to a static file under `_build/`:

```sh
trmnlp build        # writes _build/full.html, _build/half_horizontal.html, ...
trmnlp build --png  # also writes a PNG for each view
```

`--png` renders each view through the same screenshot pipeline `serve` uses. By default a PNG is 800×480 at the bit depth declared by the markup's `screen--Nbit` class (1-bit if none). Override any of those:

```sh
trmnlp build --png --color-depth 2
```

| Flag | Purpose |
| --- | --- |
| `--png` | Render a PNG per view alongside the HTML |
| `--width` | PNG width in pixels (default 800) |
| `--height` | PNG height in pixels (default 480) |
| `--color-depth` | PNG bit depth — 1-8 — overriding the markup |

`--width`, `--height`, and `--color-depth` apply only with `--png`. PNG rendering needs Firefox and ImageMagick installed; plain `trmnlp build` needs neither.

## Authentication

The `trmnlp login` command saves your API key to `~/.config/trmnlp/config.yml`. Set `$TRMNL_API_KEY` instead when an environment variable is more convenient (for example in a CI/CD pipeline).

## Continuous integration

`trmnlp init` and `trmnlp clone` scaffold a `.github/workflows/trmnl.yml` workflow and initialize a Git repository. The workflow runs in GitHub Actions without `trmnlp login` — set the `TRMNL_API_KEY` environment variable and it is used in place of the saved config. Add it as a repository secret to activate the workflow:

```yaml
name: TRMNL
on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "4.0"
      - run: gem install trmnl_preview
      - run: trmnlp lint

  push:
    needs: lint
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "4.0"
      - run: gem install trmnl_preview
      - run: trmnlp push --force
        env:
          TRMNL_API_KEY: ${{ secrets.TRMNL_API_KEY }}
```

The `lint` job gates every pull request — `trmnlp lint` exits non-zero on issues, so a failing check blocks the merge. The `push` job uploads to TRMNL only on `main`.

> **Make sure `src/settings.yml` has an `id`.** `trmnlp push` updates the plugin with that id; without one it creates a *new* plugin on every run. Projects made with `trmnlp clone` or `trmnlp pull` already have it.

## Release process

Version numbers come from `CHANGELOG.md` (top section). The repo has two remotes and they are kept parallel:

| Remote | URL | Purpose |
| --- | --- | --- |
| `origin` | https://github.com/mcduarte2000/trmnl-vikunja | public GitHub repo |
| `internal` | https://git.miguelduarte.eu/miguel/trmnl-vikunja.git | internal Forgejo |

Release steps (v1.2.10 as the example):

1. Finish work on `main`, then run the validation suite (`node --check src/transform.js`, settings YAML check, `trmnlp lint`, `git diff --check`) and the Docker smoke tests (`docs/testing.md` §3).
2. Commit on `main`. If `origin/main` has moved (e.g. TRMNL-sync bot commits), merge it first — pushes to either remote must be fast-forward, never force.
3. Tag and push to **both** remotes:

   ```sh
   git tag v1.2.10 <commit>
   git push internal main v1.2.10
   git push origin main v1.2.10
   ```

4. Forgejo — create label + release via its API (token from the OS keychain via `git credential fill`; never print or commit it):

   ```sh
   POST /api/v1/repos/miguel/trmnl-vikunja/labels    {"name":"v1.2.10","color":"2da44e","description":"..."}
   POST /api/v1/repos/miguel/trmnl-vikunja/releases  {"tag_name":"v1.2.10","name":"v1.2.10","body":"<CHANGELOG section>","draft":false}
   ```

5. GitHub — prefer the `gh` CLI (authenticated as the repo owner, avoids handling raw tokens):

   ```sh
   gh label create v1.2.10 --repo mcduarte2000/trmnl-vikunja --color 2da44e --description "..."
   gh release create v1.2.10 --repo mcduarte2000/trmnl-vikunja --title "v1.2.10" --notes-file notes.md
   ```

6. Rename the CHANGELOG `[Unreleased]` section to `[vX.Y.Z] - <date>` (same or follow-up commit).

Notes:

- Read operations on the public GitHub repo need no token; writes do (`gh` preferred over raw API tokens).
- GitHub releases require the tag to exist first (push the tag before `gh release create` / the releases API, otherwise it returns "Validation Failed").
- If a version was documented in the CHANGELOG but never tagged (v1.2.9 was), fold it into the next release's notes.

## Installing via RubyGems

Prerequisites:

- Ruby >= 3.4
- For PNG rendering (optional):
  - Firefox
  - ImageMagick

```sh
gem install trmnl_preview
trmnlp serve
```

## Reference documentation

Use these references to ground Liquid work and resolve presentation questions without guessing:

- [Official Liquid Docs](https://shopify.github.io/liquid/) — the authoritative reference for **core Liquid tags, filters, and objects** (`assign`, `if`, `for`, `include`, `capture`, `case`, etc.). Consult it first when writing or debugging standard Liquid logic.
- [Custom TRMNL plugin filters](https://help.trmnl.com/en/articles/10347358-custom-plugin-filters) — the **TRMNL-specific filters** mixed into the render context (e.g. date/time formatting, string helpers). Use these when a presentation problem is not solvable with core Liquid and a supported custom filter exists.
- [Liquid for Designers — Standard Filters](https://github.com/shopify/liquid/wiki/liquid-for-designers#standard-filters) — a concise cheat sheet for **parsing and re-formatting liquid-injected data** (e.g. formatting dates, truncation, number formatting).
- [TRMNL Framework 3.3](https://trmnl.com/framework/docs/3.3/v3_overview) — the **official TRMNL Framework 3.3 reference** for available classes, layout utilities, and conventions.

Rule of thumb: prefer core Liquid first, then a supported TRMNL custom filter, and keep `src/transform.js` data reformatting out of the templates.

## Recommended MCP servers

These MCP servers provide source-level access to the tools this plugin depends on. Add them to your `~/.config/kilo/kilo.jsonc` under the `"mcp"` section for the AI assistant to reference them during development:

```jsonc
{
  "mcp": {
    "liquid Docs": {
      "type": "remote",
      "url": "https://gitmcp.io/Shopify/liquid",
      "enabled": true
    },
    "trmnl-liquid Docs": {
      "type": "remote",
      "url": "https://gitmcp.io/usetrmnl/trmnl-liquid",
      "enabled": true
    },
    "trmnl-framework Docs": {
      "type": "remote",
      "url": "https://gitmcp.io/usetrmnl/trmnl-framework",
      "enabled": true
    },
    "plugins-docs": {
      "type": "remote",
      "url": "https://gitmcp.io/usetrmnl/plugins",
      "enabled": true
    }
  }
}
```

| Server | Repository | Purpose |
| --- | --- | --- |
| `liquid Docs` | Shopify/liquid | Core Liquid templating engine source — verify filter/tag behavior against official implementation |
| `trmnl-liquid Docs` | usetrmnl/trmnl-liquid | TRMNL custom Liquid filters source (`l_date`, `json`, `random_number`, `qr_code`, etc.) |
| `trmnl-framework Docs` | usetrmnl/trmnl-framework | Framework 3.x source — CSS utilities, components, layout classes, device profiles |
| `plugins-docs` | usetrmnl/plugins | Community plugin examples and recipes for pattern reference |

**When the GitMCP server is connected** (in this environment it appears as connector `connector_gitmcp_c06f`), use it directly instead of web search for these repos:

- `search_generic_code({owner, repo, query})` — code search; works best with a single symbol (e.g. `"l_date"` in `usetrmnl/trmnl-liquid` finds `lib/trmnl/liquid/filters.rb`). Pages of 30 results.
- `search_generic_documentation({owner, repo, query})` — semantic doc search; if the query doesn't match indexed docs it falls back to the repo's full README.
- `fetch_generic_documentation({owner, repo})` — full docs dump for a repo.
- `fetch_generic_url_content({url})` — fetch a specific absolute URL (e.g. a gitmcp.io page) respecting robots.txt.
- Verified working for: `usetrmnl/trmnl-liquid`, `usetrmnl/trmnl-framework`, `Shopify/liquid`, `usetrmnl/plugins`.

## Choosing a reference source

When the gitmcp.io MCP servers are not connected, the same content is reachable through three available channels. Pick based on what you need:

| Channel | How to reach it | Token cost | Reach | Best for |
| --- | --- | --- | --- | --- |
| **GitMCP** | `connector_gitmcp_c06f.search_generic_code` / `search_generic_documentation` with `{owner, repo}` (see § Recommended MCP servers) | **Low–medium** — one call per query; code search returns matching files with URLs | Repo docs + indexed code symbols; unindexed doc queries fall back to the full README | First stop for "where is X in this repo" / "how is filter Y implemented" — the direct equivalent of the gitmcp.io servers above |
| **Context7 (MCP-style)** | `connector_context7_da44.query_docs` with library ID `/websites/help_trmnl_en` (custom filters), `/websites/trmnl_framework` (Framework 3.x), `/websites/shopify_github_io_liquid` (core Liquid) | **Low** — 1 call, ~1,000 tokens; returns only scoped snippets for the queried concept | Indexed excerpts only; may omit private methods, edge-case branches, and full signatures | "How do I use filter X?" / "What classes exist for Y?" — quick verification of usage |
| **GitHub raw source** | `connector_github_app.get_file_contents` on `usetrmnl/trmnl-liquid`, `usetrmnl/trmnl-framework`, `usetrmnl/plugins`, `Shopify/liquid` | **Higher** — multiple calls to navigate the tree plus whole-file dumps (e.g. `lib/trmnl/liquid/filters.rb` ≈ 1,300 tokens for one file; the Framework CSS is thousands of lines) | **Full** — entire implementation including private helpers, exact signatures, and edge cases (e.g. `random_bounds` min/max reordering) | Verifying exact behavior, finding every available filter/class, debugging why something renders unexpectedly |
| **Web search / open_url** | `connector_web_search.open_url` on gitmcp.io, help.trmnl.com, or trmnl.com/framework | **Variable** — depends on page size; often verbose HTML/markdown | Page-level; good for prose guides and release notes | Reading guides, changelogs, and best-practice articles |

**Rule of thumb (also enforced in `AGENTS.md`):** start with GitMCP code search for repo symbols, then Context7 for a scoped usage answer. Escalate to the raw GitHub source when you need the complete implementation or suspect an edge case the snippets don't cover. Use web search for guides and release notes that aren't in the indexed libraries.
