# CDN Library Reference

Allowed CDN libraries and when to use them. **`https://cdn.jsdelivr.net` is the only allowed CDN host.** Every library is pinned to an exact version and loaded with Subresource Integrity (SRI). Do not use any other CDN, a version range, a package's default file, or a library that is not in the table below.

## Pinned Libraries

This table is the single source of truth for versions, URLs and SRI hashes. Every `<script>` / `<link>` tag in this skill copies its URL and hash from here, byte for byte. Hashes were computed from the real files with `curl -sL <url> | openssl dgst -sha384 -binary | openssl base64 -A`.

| Library | Version | File URL | SRI (sha384) |
|---------|---------|----------|--------------|
| html-to-image | 1.11.11 | `https://cdn.jsdelivr.net/npm/html-to-image@1.11.11/dist/html-to-image.js` | `sha384-UbfRVKN3/elS1r7JcK2FhmPP+KlJ4CvYwbyYD7tH+uTkbT9bNJr9eJeQ0FoFbAgz` |
| Chart.js | 4.4.7 | `https://cdn.jsdelivr.net/npm/chart.js@4.4.7/dist/chart.umd.min.js` | `sha384-vsrfeLOOY6KuIYKDlmVH5UiBmgIdB1oEf7p01YgWHuqmOHfZr374+odEv96n9tNC` |
| D3.js | 7.9.2 | `https://cdn.jsdelivr.net/npm/d3@7.9.2/dist/d3.min.js` | `sha384-LxfWGZyh6PaLjBRPf7NWiEYs9Mn0UQ6ZmqbLLZhxlOBBNWF2a2K0Pfc5efkrNnhQ` |
| Mermaid | 11.17.2 | `https://cdn.jsdelivr.net/npm/mermaid@11.17.2/dist/mermaid.min.js` | `sha384-EOXBFmc3gx5mb+vn0vPvvGqACToJD24hhacX5Yx+8NUUQrHIle/Qi5Bg9o3zKwW2` |
| Reveal.js (CSS) | 5.2.1 | `https://cdn.jsdelivr.net/npm/reveal.js@5.2.1/dist/reveal.css` | `sha384-tK61vs+AeByBmiQ/i6CLgp/PbaaoB/k7M4J5mlX70GVtBPGUk5avjbXhSwhsf3fS` |
| Reveal.js (JS) | 5.2.1 | `https://cdn.jsdelivr.net/npm/reveal.js@5.2.1/dist/reveal.js` | `sha384-rZIIVPQD/+U9IL3I62KrBHuVtPgYv+xdXvER5RBiVQRszJEJfLKRrcrZwI7fhcHT` |
| Three.js | 0.170.0 | `https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js` | `sha384-IDC7sAMAIMB/TZ6dgKKPPAKZ2bXXXP8+FBMBC8cU319eBhKITx+PaalhfDkDNH28` |
| Leaflet (CSS) | 1.9.4 | `https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css` | `sha384-sHL9NAb7lN7rfvG5lfHpm643Xkcjzp4jFvuavGOndn6pjVqS6ny56CAt3nsEVT4H` |
| Leaflet (JS) | 1.9.4 | `https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js` | `sha384-cxOPjt7s7Iz04uaHJceBmS+qpjv2JkIHNVcuOrM+YHwZOmJGBXI00mdUXEq65HTH` |

**Rules:**
- Copy the tags in the sections below exactly. Every tag MUST carry `integrity="sha384-…"` and `crossorigin="anonymous"`. Never edit a hash by hand or guess one.
- Reveal.js theme CSS files (`dist/theme/*.css`) are **not allowed**: they `@import` web fonts, which the CSP blocks, and an `@import`ed file is not covered by SRI. Style slides with the skeleton's CSS variables and `--font-sans` instead.
- No other CDN host, font service, utility-CSS framework or animation library is allowed.
- To upgrade a library: pick the new exact version with `npm view <pkg>@<range> version`, download the file, recompute the hash with the command above, then update this table and every tag that copies it.

## Table of Contents
- [Chart.js](#chartjs)
- [D3.js](#d3js)
- [Three.js](#threejs)
- [Mermaid](#mermaid)
- [Reveal.js](#revealjs)
- [Leaflet](#leaflet)

---

## Chart.js

**Best for:** Standard charts with beautiful defaults. Bar, line, pie, doughnut, radar, polar area, scatter, bubble.

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.7/dist/chart.umd.min.js" integrity="sha384-vsrfeLOOY6KuIYKDlmVH5UiBmgIdB1oEf7p01YgWHuqmOHfZr374+odEv96n9tNC" crossorigin="anonymous"></script>
<script>Chart.defaults.animation = false;</script>
```

### When to Use
- Quick data visualization with minimal config
- Standard chart types (bar, line, pie, doughnut, radar)
- When you want great defaults without deep customization
- Responsive charts out of the box

### Pattern
```html
<canvas id="myChart"></canvas>
<script>
new Chart(document.getElementById('myChart'), {
  type: 'bar', // line, pie, doughnut, radar, polarArea, scatter, bubble
  data: {
    labels: ['Jan', 'Feb', 'Mar'],
    datasets: [{
      label: 'Revenue',
      data: [12, 19, 3],
      backgroundColor: 'hsla(220, 80%, 55%, 0.7)',
      borderColor: 'hsl(220, 80%, 55%)',
      borderWidth: 2,
      borderRadius: 6,
    }]
  },
  options: {
    responsive: true,
    plugins: {
      legend: { position: 'bottom' },
      title: { display: true, text: 'Monthly Revenue' }
    },
    scales: { y: { beginAtZero: true } }
  }
});
</script>
```

### Tips
- Use `borderRadius` for rounded bar charts
- `tension: 0.4` on line datasets for smooth curves
- Combine chart types: `{ type: 'bar', datasets: [{ type: 'line', ... }, { ... }] }`
- Fonts: set `Chart.defaults.font.family = getComputedStyle(document.documentElement).getPropertyValue('--font-sans').trim();` so charts use the system font stack

---

## D3.js

**Best for:** Custom, complex, or unconventional data visualizations. Force-directed graphs, geographic maps, treemaps, sunbursts.

```html
<script src="https://cdn.jsdelivr.net/npm/d3@7.9.2/dist/d3.min.js" integrity="sha384-LxfWGZyh6PaLjBRPf7NWiEYs9Mn0UQ6ZmqbLLZhxlOBBNWF2a2K0Pfc5efkrNnhQ" crossorigin="anonymous"></script>
```

### When to Use
- Custom visualizations Chart.js can't handle
- Force-directed network graphs
- Geographic/map visualizations (inline the topojson/geojson data in the file — the CSP blocks `d3.json()` / `fetch()`)
- Treemaps, sunbursts, chord diagrams
- When you need full SVG control

### Pattern
```html
<div id="viz"></div>
<script>
const data = [30, 86, 168, 281, 303, 365];
const width = 600, height = 400, margin = { top: 20, right: 20, bottom: 30, left: 40 };

const svg = d3.select('#viz').append('svg')
  .attr('viewBox', `0 0 ${width} ${height}`);

const x = d3.scaleBand()
  .domain(data.map((_, i) => i))
  .range([margin.left, width - margin.right])
  .padding(0.2);

const y = d3.scaleLinear()
  .domain([0, d3.max(data)])
  .range([height - margin.bottom, margin.top]);

svg.selectAll('rect').data(data).join('rect')
  .attr('x', (_, i) => x(i))
  .attr('y', d => y(d))
  .attr('width', x.bandwidth())
  .attr('height', d => y(0) - y(d))
  .attr('rx', 4)
  .attr('fill', 'hsl(220, 80%, 55%)');
</script>
```

---

## Three.js

**Best for:** 3D visualizations, immersive data displays, architectural/spatial representations.

Three.js 0.170 ships only as an ES module. Load it with an integrity-checked `modulepreload`, then import **the identical URL** from an inline module script. The browser reuses the preloaded, hash-verified module instead of fetching it again (and refuses to run it if the hash does not match).

```html
<link rel="modulepreload" href="https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js" integrity="sha384-IDC7sAMAIMB/TZ6dgKKPPAKZ2bXXXP8+FBMBC8cU319eBhKITx+PaalhfDkDNH28" crossorigin="anonymous">
<script type="module">
  import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js';
  // ... scene setup
</script>
```

- Put the `modulepreload` link in `<head>`, before the module script.
- Do not import Three.js add-ons (`examples/jsm/...`): they are not pinned in the table above.

### When to Use
- 3D data visualization (3D scatter, terrain)
- Product/architectural visualization
- Immersive, impressive hero visuals
- When 2D isn't enough to convey the concept

---

## Mermaid

**Best for:** Diagrams from text definitions. Flowcharts, sequence diagrams, Gantt charts, ER diagrams, class diagrams.

```html
<script src="https://cdn.jsdelivr.net/npm/mermaid@11.17.2/dist/mermaid.min.js" integrity="sha384-EOXBFmc3gx5mb+vn0vPvvGqACToJD24hhacX5Yx+8NUUQrHIle/Qi5Bg9o3zKwW2" crossorigin="anonymous"></script>
<script>mermaid.initialize({ startOnLoad: true, theme: 'neutral' });</script>
```

### When to Use
- Quick flowcharts and process diagrams
- Sequence diagrams for API/system interactions
- Gantt charts for project timelines
- When diagram accuracy matters more than custom styling

### Pattern
```html
<pre class="mermaid">
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
    C --> E[End]
    D --> E
</pre>
```

### Tips
- Use `%%` for comments in Mermaid syntax
- Themes: `default`, `neutral`, `dark`, `forest`
- Custom styles: `style A fill:#f9f,stroke:#333`
- Do not register remote icon packs or use diagram features that fetch resources; the CSP blocks network requests

---

## Reveal.js

**Best for:** Full-featured slide decks when you need more than the basic template.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5.2.1/dist/reveal.css" integrity="sha384-tK61vs+AeByBmiQ/i6CLgp/PbaaoB/k7M4J5mlX70GVtBPGUk5avjbXhSwhsf3fS" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/reveal.js@5.2.1/dist/reveal.js" integrity="sha384-rZIIVPQD/+U9IL3I62KrBHuVtPgYv+xdXvER5RBiVQRszJEJfLKRrcrZwI7fhcHT" crossorigin="anonymous"></script>
```

**No theme CSS.** Reveal.js theme files (`white.css`, `black.css`, …) load web fonts and are not allowed (see the rules above). Write slide typography and colors in your own `<style>` with the skeleton's CSS variables, for example:

```css
html, body, main { height: 100%; overflow: hidden; } /* the skeleton's <main> wrappers sit between body and .reveal */
.reveal-viewport { background: var(--bg); color: var(--text); } /* reveal.css hardcodes #fff/#000 here; a theme used to override it */
.reveal { height: 100%; font-family: var(--font-sans); color: var(--text); background: var(--bg); }
.reveal h1, .reveal h2, .reveal h3 { color: var(--text); letter-spacing: -0.03em; line-height: 1.1; }
.reveal .slides section { text-align: left; }
```

### When to Use
- Complex presentations with nested slides (vertical + horizontal)
- Built-in speaker notes, PDF export, overview mode
- When the basic slide template isn't enough

### Tips
- Fragments for step-by-step reveals
- Markdown and highlight.js plugins are separate files that are not pinned here — don't load them

---

## Leaflet

**Best for:** Interactive maps with markers, polygons, heatmaps.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css" integrity="sha384-sHL9NAb7lN7rfvG5lfHpm643Xkcjzp4jFvuavGOndn6pjVqS6ny56CAt3nsEVT4H" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js" integrity="sha384-cxOPjt7s7Iz04uaHJceBmS+qpjv2JkIHNVcuOrM+YHwZOmJGBXI00mdUXEq65HTH" crossorigin="anonymous"></script>
```

### Map files only: CSP tile exception

A file that renders a Leaflet map — and **only** such a file — replaces the skeleton's CSP meta tag with this one. It is identical except that `img-src` also allows `https://tile.openstreetmap.org`. This is the only permitted relaxation of the CSP.

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline' https://cdn.jsdelivr.net; style-src 'unsafe-inline' https://cdn.jsdelivr.net; img-src data: blob: https://tile.openstreetmap.org; font-src data:; connect-src 'none'; form-action 'none'; base-uri 'none'; object-src 'none'">
```

- Use tiles from `https://tile.openstreetmap.org/{z}/{x}/{y}.png` only (no other tile provider, no `{s}` subdomains) and keep the OpenStreetMap attribution.
- Use vector markers (`L.circleMarker`) or `L.divIcon` with inline SVG. Leaflet's default `L.marker` icon and the layers control load PNG images from the CDN, which `img-src` blocks.
- **PNG export:** keep the skeleton's `downloadImage()` filter, which skips `.leaflet-tile-pane`. html-to-image would otherwise `fetch()` every tile, which `connect-src 'none'` blocks, and the export fails. The PNG shows markers, shapes and labels without the base map; Print / PDF still includes the tiles. Never add the tile host to `connect-src`.

### When to Use
- Location data visualization
- Geographic comparisons
- Travel/route visualization
- Any data with lat/lng coordinates

### Pattern
```html
<div id="map" style="height: 500px; border-radius: 12px;"></div>
<script>
var map = L.map('map').setView([37.5, -122.3], 10);
L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '© OpenStreetMap'
}).addTo(map);
L.circleMarker([37.5, -122.3], { radius: 8, color: '#2563eb', fillOpacity: 0.8 }).addTo(map).bindPopup('Location');
</script>
```
