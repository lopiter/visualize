# CLAUDE.md

This is **lopiter/visualize** — a security-hardened fork of [careerhackeralex/visualize](https://github.com/careerhackeralex/visualize) (MIT). It is a Claude Code plugin that turns any idea, data, or content into a self-contained HTML visualization. The plugin is Markdown only: Claude Code loads `skills/visualize/` (no hooks, MCP servers or commands).

## Repo Structure

```
visualize/
├── .claude-plugin/
│   ├── plugin.json           # Plugin manifest (name, version, author)
│   └── marketplace.json      # Marketplace "lopiter" listing the visualize plugin
├── skills/
│   └── visualize/
│       ├── SKILL.md           # Main skill file (loaded by Claude Code)
│       └── references/        # Detailed specs (progressive disclosure Level 3)
│           ├── libraries.md   # Pinned Libraries table (versions + SRI hashes) — single source of truth
│           ├── skeleton.md    # Mandatory HTML template (CSP meta, themes, menu, system fonts)
│           ├── content-outlines.md # What to say and in what order when explaining a source (adapted from jha0313's `into`, MIT)
│           ├── design-system.md
│           ├── types.md
│           ├── menu.md
│           ├── css-techniques.md
│           └── animations.md
├── CHANGELOG.md
├── CLAUDE.md                  # This file
├── README.md                  # GitHub-facing docs
└── LICENSE                    # MIT (original + fork copyright)
```

## Installation

```bash
# Via Claude Code plugin system
/plugin marketplace add lopiter/visualize
/plugin install visualize@lopiter
# If the original plugin is installed, remove it first:
/plugin uninstall visualize@careerhackeralex

# Or clone directly
git clone https://github.com/lopiter/visualize.git
```

## Key Decisions

- **Single-file HTML output** — inline CSS/JS, opens in any browser
- **No auto-open** — the skill reports a `file://` link; it never runs a shell command to open the file. Default save path: the user's path, else the current working directory
- **One CDN, pinned, SRI-verified** — only `https://cdn.jsdelivr.net`, exact versions, every tag with `integrity="sha384-…"` + `crossorigin="anonymous"`. Versions and hashes live once in the Pinned Libraries table of `references/libraries.md`; every other tag copies it verbatim
- **No Tailwind CDN, no Motion.js, no Reveal theme CSS** (theme CSS `@import`s web fonts)
- **Strict CSP in every output** — `default-src 'none'`, scripts/styles only inline + jsDelivr, `img-src data: blob:`, `font-src data:`, `connect-src 'none'`. The only allowed relaxation: Leaflet map files add `https://tile.openstreetmap.org` to `img-src`. The CSP blocks fetch/XHR/beacon exfiltration but cannot fully stop exfiltration via navigation
- **System fonts only** — `--font-sans` stack (`-apple-system, … "Apple SD Gothic Neo", "Pretendard", "Malgun Gothic", "Noto Sans KR", …, sans-serif`); no Google Fonts
- **Dark theme default** — class-based theming (NO @media prefers-color-scheme)
- **CSS-first animations** — pure @keyframes + vanilla JS
- **`var` for all top-level JS** — prevents TDZ errors (root cause of many past bugs)
- **Visual restraint** — no floating orbs, gradient text, scale transforms, glow effects

## Working on This Repo

When editing skills/visualize/SKILL.md:
- Keep it under **5,000 words** (Anthropic best practice for progressive disclosure). Known debt: SKILL.md is ~7,100 words (v0.4.0 was ~6,650) — trim by moving detail to references/
- Move detailed specs to `skills/visualize/references/` and link from SKILL.md
- YAML frontmatter must have `name` and `description`; the description only triggers on explicit "visualize" / HTML-output requests

When adding or upgrading a CDN library:
1. Pick the exact version: `npm view <pkg>@<range> version`
2. Download the real file and hash it: `curl -sL <url> | openssl dgst -sha384 -binary | openssl base64 -A` — never guess or reuse a remembered hash
3. Update the Pinned Libraries table in `references/libraries.md`, then every tag that copies it (`grep -rn "<package>@" skills/`)
4. Re-run the verification below

Verification before every merge (spec §8):
- `grep -rnoE "https?://[^\"' )>]+" skills/ | grep -v w3.org` → hosts are only `cdn.jsdelivr.net` and `tile.openstreetmap.org`
- `grep -rnE "xdg-open|\bopen [^ ]*\.html|fonts\.googleapis|unpkg|tailwindcss|analytics\." skills/` → no matches
- Every jsDelivr `<script>`/`<link>` has `integrity` + `crossorigin`, and re-downloaded files match their hashes
- Generate sample outputs (Chart.js dashboard, Reveal.js deck, Mermaid diagram) and open them over `file://` in Playwright: zero CSP violations, zero JS errors, theme toggle works, PNG download produces a non-empty image
- Keep samples and test scripts out of git (`*.html`, `*.png` are ignored; prefer a temp folder)

## Upstream Policy

- `upstream` remote: `https://github.com/careerhackeralex/visualize.git`
- **No automatic sync.** Review `git diff main upstream/main` and cherry-pick only what fits the security model (no new hosts, no unpinned URLs, no web fonts, no auto-open).
- Re-run the full verification after every upstream cherry-pick.
- Never rewrite history or force-push.

## Common Pitfalls

- Chart.js: must add `Chart.defaults.animation = false` before creating charts
- Theme toggle: charts must be destroyed and recreated (colors read at render time)
- `let`/`const` at top level → TDZ errors. Always use `var`.
- `@media (prefers-color-scheme)` fights with `.theme-dark` class → class-only theming
- Any external resource not in the Pinned Libraries table (fonts, images, data via `fetch`) is blocked by the CSP — inline it instead
