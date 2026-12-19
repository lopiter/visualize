# ⚡ Visualize (security-hardened fork)

> **Fork of [careerhackeralex/visualize](https://github.com/careerhackeralex/visualize) (MIT).** All credit for the original skill goes to Career Hacker Alex. This fork (v0.5.0) keeps the design system and minimizes what generated HTML can load or leak.

### Security changes in this fork

- **No auto-open** — Claude reports a `file://` link and never runs a shell command to open the file. Default save path: your path, else the current working directory (not `~/Downloads/`).
- **One CDN, pinned + SRI** — only `cdn.jsdelivr.net`, exact versions, every `<script>`/`<link>` with `integrity="sha384-…"` and `crossorigin="anonymous"`. Hashes were computed from the real files and are listed once in [`references/libraries.md`](skills/visualize/references/libraries.md#pinned-libraries).
- **Removed dependencies** — Tailwind CDN, Motion.js, unpkg Leaflet, Reveal.js theme CSS (it pulls web fonts), Google Fonts.
- **Strict Content Security Policy** in every output — `default-src 'none'`, no `fetch`/XHR/beacon (`connect-src 'none'`), images only `data:`/`blob:`, fonts only `data:`. The only exception: Leaflet map files may load OpenStreetMap tiles. (A CSP cannot fully prevent exfiltration through page navigation.)
- **System fonts** — `-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Pretendard", "Malgun Gothic", "Noto Sans KR", …` instead of Inter/Noto from Google Fonts.
- **Narrower trigger** — the skill only activates on explicit "visualize" or HTML-output requests ("HTML 시각화", "HTML 대시보드", "HTML 슬라이드", …).
- **Eval tooling and example files removed** from the repo (history is untouched).

**Turn any idea into a beautiful HTML visualization — with one prompt.**

A [Claude Code](https://code.claude.com) plugin that creates stunning, self-contained HTML visualizations from natural language. Slide decks, dashboards, infographics, flowcharts, timelines, and more — all as single HTML files you can open anywhere.

> HTML is not a "website." It's a visualization tool. Code is cheap. Everyone should feel empowered to visualize anything.

## What It Does

Describe what you want to visualize → get a production-quality HTML file.

```
You: "Create a pitch deck for my AI startup"
→ pitch-deck.html (interactive slides, dark/light themes, keyboard nav, export to PNG/PDF)

You: "Visualize this CSV data as a dashboard"
→ sales-dashboard.html (KPI cards, Chart.js graphs, responsive grid)

You: "Make an infographic about remote work trends"
→ remote-work-infographic.html (big stats, scroll animations, print-ready)
```

### Supported Visualization Types

| Type | Description |
|------|-------------|
| 🎯 **Slide Deck** | Presentations with keyboard nav, transitions, speaker notes |
| 📊 **Dashboard** | KPI cards, charts, metrics — Chart.js powered |
| 📈 **Infographic** | Scrollable visual storytelling with animations |
| 🔀 **Flowchart** | Process diagrams, decision trees, architecture diagrams |
| 📅 **Timeline** | Chronological events, roadmaps, milestones |
| ⚖️ **Comparison** | Side-by-side features, pros/cons matrices |
| 📉 **Data Viz** | Bar, line, pie, radar charts from raw data |
| 📄 **One-Pager** | Landing pages, summaries, briefs |
| 🧠 **Mind Map** | Concept relationships, brainstorming visuals |
| 📋 **Kanban** | Status boards, categorized item tracking |

## Why This Over Gamma / Canva / PowerPoint?

| | Gamma/Canva | PowerPoint | **Visualize** |
|---|---|---|---|
| **Cost** | $10-40/mo | $100+ license | **Free** |
| **Output** | Proprietary | .pptx | **Standard HTML** |
| **Customization** | Template-limited | Manual | **Infinite** |
| **Interactivity** | Limited | None | **Full HTML/CSS/JS** |
| **AI-native** | Bolted-on | Copilot add-on | **Core workflow** |
| **Offline** | No | Yes | **Yes** |
| **Version control** | No | Barely | **Yes (it's text)** |
| **File size** | N/A | 10MB+ | **~20KB** |

## Features

Every visualization includes:

- 🌙 **Dark / Light / Auto themes** — toggle via hamburger menu, persisted to localStorage
- 📥 **Download as PNG** — 2x retina quality via html-to-image
- 🖨️ **Print / Save PDF** — optimized `@media print` styles
- 📱 **Responsive** — works on desktop, tablet, and mobile
- ⌨️ **Keyboard navigation** — arrow keys for slide decks
- 🎨 **Beautiful defaults** — professional typography, HSL color system, 8px spacing grid
- 📦 **Single file** — everything inline, zero dependencies beyond optional CDN libraries
- ♿ **Accessible** — semantic HTML, WCAG AA contrast

### CDN Libraries (optional, pinned, SRI-verified, jsDelivr only)

- [Chart.js](https://www.chartjs.org/) 4.4.7 — beautiful charts with zero config
- [D3.js](https://d3js.org/) 7.9.2 — complex custom data visualizations
- [Mermaid](https://mermaid.js.org/) 11.17.2 — diagrams from text definitions
- [Three.js](https://threejs.org/) 0.170.0 — 3D visualizations
- [Leaflet](https://leafletjs.com/) 1.9.4 — interactive maps
- [Reveal.js](https://revealjs.com/) 5.2.1 — full-featured slide engine (core CSS/JS only, no theme CSS)
- [html-to-image](https://github.com/bubkoo/html-to-image) 1.11.11 — PNG export from the menu

## Installation

### Claude Code Plugin (recommended)

Inside Claude Code:

```
/plugin marketplace add lopiter/visualize
/plugin install visualize@lopiter
```

If the original plugin is installed, remove it first: `/plugin uninstall visualize@careerhackeralex`.

To update later: `/plugin update visualize@lopiter`

### Manual Installation

```bash
# Clone the repo
git clone https://github.com/lopiter/visualize.git

# Claude Code auto-discovers plugins with .claude-plugin/plugin.json
# Just open Claude Code in the cloned directory, or add it as a plugin dir:
claude --plugin-dir /path/to/visualize
```

## Usage

Once installed, ask Claude Code explicitly to visualize something or for an HTML output:

```
"Visualize our Q4 results as an HTML slide deck"
"Visualize this data as an HTML dashboard: [paste CSV/JSON]"
"이 기사를 HTML 인포그래픽으로 만들어줘: [paste URL]"
"배포 프로세스를 HTML 시각화로 보여줘"
"Visualize a timeline of AI milestones"
```

The skill triggers only on explicit "visualize" / HTML-output requests — generic "make a deck" or "show me a dashboard" requests don't activate it.

## Project Structure

```
visualize/
├── .claude-plugin/
│   ├── plugin.json             # Plugin manifest
│   └── marketplace.json        # Marketplace "lopiter"
├── skills/
│   └── visualize/
│       ├── SKILL.md            # Core skill instructions
│       └── references/         # Pinned libraries, skeleton (CSP), content outlines, design system, patterns
├── CHANGELOG.md
├── CLAUDE.md                   # Claude Code context file
├── README.md                   # This file
└── LICENSE                     # MIT
```

## How It Works

1. You describe what you want to visualize
2. Claude Code reads the skill instructions (design system, patterns, best practices)
3. It generates a single `.html` file with inline CSS/JS, a strict CSP, and only pinned jsDelivr libraries
4. Claude gives you a `file://` link — open it in any browser

The skill encodes professional design knowledge (typography scales, color theory, spacing rhythm, animation best practices) so every output looks polished without manual design work.

## Contributing

Changes go through a pull request and must pass the verification in [`CLAUDE.md`](CLAUDE.md#working-on-this-repo): allowed hosts only, no forbidden patterns, SRI on every CDN tag (re-hashed from the live files), and sample outputs that load over `file://` with zero CSP violations and zero JS errors.

Upstream changes are never synced automatically: review the diff, cherry-pick what fits the security model, and re-run the verification.

### Quality Bar

We aim to produce visualizations that people would:
- Screenshot and share on social media
- Use in a real meeting without embarrassment
- Prefer over Gamma/Canva output
- Ask "how did you make this?"

The bar is not "good for AI-generated." The bar is **"good, period."**

## License

MIT — see [LICENSE](LICENSE). Original copyright © 2025 SangHyeon (Alex) Ahn; fork changes © 2026 Lopiter; content outlines © 2026 jha0313.

## Credits

Original skill built by [Career Hacker Alex](https://youtube.com/@CareerHackerAlex) (커리어해커 알렉스) — [careerhackeralex/visualize](https://github.com/careerhackeralex/visualize).

기술로 선한영향력을 만들고 싶습니다 — Create positive impact through technology.

Content outlines (`skills/visualize/references/content-outlines.md`) are adapted from the [`into` skill](https://github.com/jha0313/skills_repo/tree/main/into) by jha0313 (MIT).

Security-hardened fork maintained by [lopiter](https://github.com/lopiter).
