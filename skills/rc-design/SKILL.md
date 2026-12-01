---
name: rc-design
description: Apply one of 14 ready-made UI design styles — Skeuomorphism, Neumorphism, Glassmorphism, Claymorphism, Brutalism, Minimalism, Maximalism, Liquid Glass, Bento Grid, Spatial UI, Aurora, Retro Pixel, Cyberpunk, Dark OLED — to an HTML page using RcDesign, a single external script and stylesheet by Raffaele Catapano (https://github.com/MrGodLink/RcDesign). Use this skill whenever the user asks for one of these 14 style names by name, asks to "restyle"/"reskin" a page in a named aesthetic, or asks for buttons, nav bars, cards, toggles, modals, toasts, tabs, accordions, dropdowns, sliders or skeleton loaders in one of these looks, even if they don't mention RcDesign or a script by name.
---

# RcDesign

RcDesign is a single JS + CSS pair that implements fourteen named UI design styles on top of one shared set of components (buttons, cards, nav bars, toggles, segmented controls, chips, tooltips, modals, toasts, tabs, accordions, dropdown menus, sliders, skeleton loaders, text inputs, progress bars, a bento grid utility, and a pointer-driven 3D tilt utility). Switching styles is
one attribute change — the markup never changes.

Use this skill instead of hand-rolling CSS for any of these fourteen styles: `skeuomorphism`, `neumorphism`, `glassmorphism`, `claymorphism`, `brutalism`, `minimalism`, `maximalism`, `liquid-glass`, `bento-grid`, `spatial-ui`, `aurora`, `retro-pixel`, `cyberpunk`, `dark-oled`.

## Loading it

`rc_design.js` at the repository root is self-contained: it injects its
own CSS, so a page only needs the one `<script>` tag. Prefer the jsDelivr
GitHub CDN over `raw.githubusercontent.com` — raw GitHub URLs are served
as `text/plain` with `X-Content-Type-Options: nosniff`, which modern
browsers refuse to execute as a `<script src>`. jsDelivr serves the
correct JavaScript MIME type:

```html
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign/rc_design.js" defer></script>
```

Pin a version/tag in production (`.../RcDesign@1.2.0/rc_design.js`) so a
future push to the repo can't change already-deployed pages. For local
or offline work, copy `rc_design.js` next to the page instead.

## Picking and applying a style

Set `data-rc-style` on `<html>` (or any container, which scopes the
theme to that subtree) to one of the fourteen style ids above, then call
`RcDesign.init()` once the script has loaded — or skip the call
entirely and just set the attribute before the script runs; RcDesign
scans the whole document on load and also exposes `RcDesign.init({style,
root, theme})` for doing it from JS:

```html
<html data-rc-style="claymorphism">
...
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign/rc_design.js" defer></script>
```

```js
RcDesign.use('brutalism');           // switch the whole page at runtime
RcDesign.use('liquid-glass', panel); // scope a style to one container
RcDesign.setColorMode('dark');       // force dark; 'light' forces light;
                                      // omit to follow the OS setting
RcDesign.toast('Saved to your library');
```

If new markup is injected after the page has loaded (e.g. from a
framework re-render), call `RcDesign.refresh(container)` so the new
`.rc-nav`/`.rc-switch`/etc. elements get wired up.

## Markup reference

All fourteen styles share this markup — only `data-rc-style` changes the look:

- **Buttons** — `<button class="rc-btn">`, add `rc-btn--acc` (accent
  fill), `rc-btn--hi` (high-contrast fill), `rc-btn--block` (full width).
- **Cards** — `<div class="rc-card">`, `rc-price` (accent-filled pricing
  card), `rc-panel` (dashboard panel). Use `.rc-amount`, `.rc-delta`,
  `.rc-bars` + `<i style="height:NN%">` inside for stats.
- **Nav** — `<nav class="rc-nav"><a href="#x" data-icon="home"
  aria-current="page">Home</a>...</nav>`. Icon names available out of
  the box: `home`, `heart`, `plus`, `user`, `bell`. RcDesign inserts the
  marker element and wires click/arrow-key navigation automatically.
- **Toggle** — `<button class="rc-switch" aria-label="..."></button>`.
- **Segmented control** — `<div class="rc-seg" role="radiogroup"><button
  role="radio" aria-checked="true">A</button>...</div>`.
- **Chips** — `<button class="rc-chip" aria-pressed="false">Label
  </button>`.
- **Tooltip** — `<span class="rc-tip"><button ... aria-describedby="t1"> </button><span id="t1" role="tooltip">Text</span></span>`. Add `data-pos="bottom"`, `"left"` or `"right"` on `.rc-tip` to move it (default: above).
- **Modal** — `<dialog class="rc-modal" id="x"><div class="rc-dlg">...
  <button data-rc-close>Close</button></div></dialog>` opened by any
  element with `data-rc-open="x"`.
- **Toast** — call `RcDesign.toast('message')` from JS; no markup needed.
- **Bento grid** — `<div class="rc-bento"><div class="rc-bento__item"
  data-span="2x1" data-tint="acc">...</div>...</div>`. `data-span` is one
  of `1x1` (default), `2x1`, `1x2`, `2x2`. `data-tint` is `acc` or
  `acc2` for a colored tile.
- **Spatial tilt** — add class `rc-tilt` to any `.rc-card`/`.rc-nav`/
  hero element to make it lean toward the pointer (most effective with
  the `liquid-glass` and `spatial-ui` styles, but works under any style).
- **Tabs** — `<div class="rc-tabs"><div role="tablist"><button role="tab"
  id="t1" aria-controls="p1" aria-selected="true">One</button>...</div>
  <div role="tabpanel" id="p1" aria-labelledby="t1">...</div>...</div>`.
  Panels other than the first carry `hidden`. Arrow keys, Home and End
  move between tabs.
- **Accordion** — `<div class="rc-accordion" data-single><details open>
  <summary>Title</summary><div class="rc-accordion__body">...</div>
  </details>...</div>`. `data-single` keeps one item open at a time.
- **Dropdown** — `<div class="rc-dd" data-align="end"><button class="rc-btn"
  aria-haspopup="menu" aria-expanded="false">Actions</button><div
  class="rc-dd__menu" role="menu" hidden><button role="menuitem"
  data-value="edit">Edit</button>...</div></div>`. Closes on Esc, outside
  click or Tab; choosing an item fires a bubbling `rc:select` event on
  `.rc-dd` with `detail.value` (the `data-value`, or the item text).
- **Slider** — `<input type="range" class="rc-slider" min="0" max="100"
  value="40" data-output="vol">`; `data-output` is the id of an element
  (e.g. `<output id="vol">`) that shows the live value.
- **Skeleton loader** — `<span class="rc-skeleton rc-skeleton--text"
  aria-hidden="true"></span>`; also `--circle` and `--block`. Size it with
  width/height styles; wrap the loading region in `aria-busy="true"`.
- **Text input** — `<input class="rc-input" type="text" aria-label="...">`.
- **Progress bar** — `<div class="rc-progress" role="progressbar"
  aria-valuenow="65" aria-valuemin="0" aria-valuemax="100"
  style="--rc-n:65"><i></i></div>`. `--rc-n` (0–100) is the one public
  custom property: it is not renamed in the built files.

## Which style for which brief

- **Skeuomorphism** — tactile, beveled, warm material light; realistic
  buttons that look pressable. Good for finance, hardware, or "crafted"
  product pages.
- **Neumorphism** — soft, monochrome, same-hue extrusion with a dual
  light/dark shadow. Calm dashboards and settings screens. Keep body
  text on `--rc-ink`, not on colored surfaces — contrast is naturally low.
- **Glassmorphism** — flat frosted panes over a colorful background,
  static (no motion). Marketing pages, onboarding flows.
- **Claymorphism** — inflated, squishy, pastel. Playful consumer apps,
  kids' products, friendly onboarding.
- **Brutalism** — flat slabs, hard offset shadows, zero blur, loud
  accent. Portfolios, zines, anything that wants to look deliberately raw.
- **Minimalism** — near-monochrome, hairline borders, almost no shadow.
  Editorial, luxury, documentation sites.
- **Maximalism** — dense, saturated, patterned, decorative display type.
  Event pages, music/culture brands, anything that should feel loud.
- **Liquid Glass** — dynamic lensing glass, pill shapes, a specular
  highlight that follows the pointer. iOS-style chrome, nav bars, controls.
- **Bento Grid** — modular soft tiles of mixed sizes on a light canvas.
  Dashboards, feature grids, "everything at a glance" landing sections.
- **Spatial UI** — layered glass windows with real 3D tilt and parallax.
    Hero sections and feature showcases that should feel like they have depth.
- **Aurora** — a slowly drifting aurora gradient behind frosted panes.
  Always dark. Landing pages, music/creative products, hero backdrops.
- **Retro Pixel** — 8-bit bevels, monospace type, stepped motion; cream
  canvas in light mode, deep indigo in dark. Games, indie tools, nostalgic
  brands.
- **Cyberpunk** — neon cyan edges and yellow/magenta accents on near-black
  with a grid backdrop, uppercase labels. Always dark. Gaming, security
  and dev tools, sci-fi sites.
- **Dark OLED** — true-black canvas, hairline borders, no shadows, blue
  and violet accents. Always dark. Media apps and dashboards for OLED
  screens, battery-friendly night UIs.

## Notes for Claude

- Don't hand-author a competing CSS theme for these fourteen names when this skill is available — load RcDesign and use its classes instead, so the
  result stays consistent with the rest of the user's RcDesign-based work.
- `rc_design.js`/`rc_design.css` at the repo root are a minified,
  name-mangled build meant for distribution; don't try to "clean up" or
  reformat them if asked to edit the library itself — edit
  `src/rc-design.js` / `src/rc-design.css` and rebuild (`npm run build`
  in the repo), per `build/build.mjs`.
- The engine ships fourteen styles by design. If asked for a fifteenth, add a new `[data-rc-style="..."]` token block in `src/rc-design.css` following the existing pattern (bg/surf/ink/acc/acc2/onacc/radius/ border/blur/gloss/shadow/shadow-in/font-d/font-b, plus the `-d` dark variants bg-d/surf-d/ink-d/border-d, and optionally bg-img for a background image) rather than writing new component CSS — the shared components already read those tokens.
- `aurora`, `cyberpunk` and `dark-oled` are always dark: `setColorMode('light')` does not lighten them.
- The component-level overrides of `brutalism`, `retro-pixel` and `cyberpunk` apply to every descendant of the element carrying that style. When scoping several styles on one page, put them on separate containers and keep `<html>` on a style without such overrides (e.g. `minimalism`).
- Toasts are appended to `<body>` and follow the page-level style on `<html>`; modals are part of the page markup and follow their container.
