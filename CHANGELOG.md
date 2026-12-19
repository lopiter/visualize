# Changelog

All notable changes to the Visualize plugin are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/).

## v0.6.0 — Content Outlines

### Added
- `references/content-outlines.md`: twelve outlines (PR or commit, repository, design doc, paper, concept, video, social post, community thread, single file, agent skill, curriculum, general) that set what to say and in what order when a page explains a source. Each has three depths (`Brief` by default; `Detailed` and `Full` go in closed `<details>`), plus writing rules (first sentence says what it is, one worked example, one diagram) and grounding rules (only what the source says, `(예시)` for invented values, `(추정)` for guesses, a closing "read / not read" line). Adapted from the `into` skill in jha0313/skills_repo (MIT)
- SKILL.md points to it from Context Awareness, Process step 3 and the verify checklist

### Fixed
- Skeleton: closed `<details>` blocks were missing from Print / PDF. They are now opened on `beforeprint` and restored on `afterprint`; grouped accordions (`details[name]`) drop their name while printing so every item can open

## v0.5.0 — Security Hardening (lopiter fork)

Fork of careerhackeralex/visualize v0.4.0 (commit 3010770).

### Security
- Removed the instruction to auto-open generated files with a shell command; Claude now only reports a `file://` link
- Default save path is the user's path, else the current working directory (was `~/Downloads/`)
- `cdn.jsdelivr.net` is the only allowed CDN host; every library is pinned to an exact version and loaded with SRI (`integrity="sha384-…"` + `crossorigin="anonymous"`), hashes computed from the real files
- Pinned: chart.js 4.4.7, html-to-image 1.11.11, d3 7.9.2, mermaid 11.17.2, reveal.js 5.2.1 (core CSS + JS), three 0.170.0 (ES module via `modulepreload`), leaflet 1.9.4 — listed once in the Pinned Libraries table of `references/libraries.md`
- Strict Content Security Policy meta tag in the skeleton (`default-src 'none'`, `connect-src 'none'`, images/fonts `data:` only); only Leaflet map files may add `https://tile.openstreetmap.org` to `img-src`

### Removed
- Tailwind CDN, Motion.js, unpkg Leaflet URL, Reveal.js theme CSS (it `@import`s web fonts the CSP blocks)
- Google Fonts (Inter, Noto Sans) — replaced by the system font stack in `--font-sans`
- Eval system: `eval/`, `references/eval.md`, `docs/plans/`, `examples/`, `references/anthropic-skill-guide-notes.md`, and the "EVALUATION CRITICAL" wording in SKILL.md (the requirements themselves are kept as plain MUST rules)

### Changed
- SKILL.md description triggers only on explicit "visualize" / HTML-output requests
- Marketplace renamed to `lopiter`; versions unified to 0.5.0 (SKILL.md frontmatter was 0.3.0)
- Chart.js examples use the `--font-sans` stack instead of `'Inter'`

### Fixed (found by the v0.5.0 Playwright verification; both bugs came from upstream)
- Skeleton: the initial `applyTheme()` no longer calls `onThemeChange()`. It ran before the author's scripts, so a chart builder that used `ChartManager` threw, aborted the rest of the script and left the dashboard without charts
- Reveal.js: the height chain now includes `main` (the skeleton's `<main>` wrappers made `.reveal` 0 px tall, so every slide was blank), and `.reveal-viewport` takes `--bg`/`--text`, replacing the white the removed theme CSS used to override

## v0.3.0 — Eval Maturity

### Added
- 39 eval rounds completed (R1–R39, 8.1 avg score at R39)
- Carousel card types: Instagram/LinkedIn-format multi-slide carousels
- New visualization types: event poster, quote card, process guide, status report
- 8 comprehensive reference files in `skills/visualize/references/` (design-system, skeleton, types, libraries, menu, css-techniques, animations, eval)
- `skeleton.md` mandatory HTML template for all outputs
- Type-specific interactivity requirements (Popover API, exclusive accordions, anchor positioning)
- Single-screen poster rules for mobile-fit layouts
- CJK font support via Noto Sans (Korean carousel example)
- Visual restraint guidelines (no floating orbs, gradient text, scale transforms, glow effects)

### Changed
- Class-based theming (`html.theme-dark` / `html.theme-light`); removed `@media prefers-color-scheme`
- `var` for all top-level JS declarations to prevent TDZ errors
- Improved Chart.js integration: `Chart.defaults.animation = false`, destroy-and-recreate on theme toggle
- Theme-aware slide gradients using `color-mix()`
- Refactored to Claude Code plugin structure with `plugin.json` and marketplace support
- Card hover uses shadow-only effect (no `translateY` / `scale` transforms)

### Fixed
- Chart.js canvas reuse crash (resetCanvas pattern)
- Theme cascade bug with darker dark mode
- Broken light theme on ai-timeline
- Sparse slide content, broken SVG paths, truncated donut legends

## v0.2.0 — Eval Loop Infrastructure

### Added
- Eval loop methodology with vision-model scoring (LOOP.md)
- 15 example HTML files across all visualization types
- Design system reference (`design-system.md`)
- Standardized menu system across all examples
- CSS-first animation strategy (replaced Motion.js dependency)
- Scroll-reveal, hover effects, entrance animations
- Screenshot capture in eval loop for visual validation
- Mobile breakpoints and responsive layouts for all examples

### Changed
- Rebuilt all examples from CSS-first skeleton (no Motion.js)
- Mandatory HTML skeleton with sizing and text visibility rules

### Fixed
- TDZ errors from `let`/`const` at top level (switched to `var`)
- Motion.js `animate().finished` promise chain failures
- Pitch deck slide nav using unreliable `Motion.finished`

## v0.1.0 — Initial Release

### Added
- Core skill (`SKILL.md`) with design system, output rules, and process guidelines
- 10 visualization types: slide deck, infographic, dashboard, flowchart, timeline, comparison, data viz, one-pager, mind map, kanban
- Hamburger menu component (dark/light/auto themes, PNG download, PDF print)
- CDN library reference (Chart.js, D3.js, Three.js, Mermaid, Reveal.js, Leaflet)
- 3 starter templates (slide deck, dashboard, infographic)
- Evaluation skill with 5-dimension quality rubric
- 40 stress test cases across 7 categories
- Iterative improvement loop methodology (LOOP.md)
