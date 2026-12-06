---
name: rc-design
description: Apply one of 47 ready-made UI design styles — Skeuomorphism, Neumorphism, Glassmorphism, Claymorphism, Brutalism, Minimalism, Maximalism, Liquid Glass, Bento Grid, Spatial UI, Aurora, Retro Pixel, Cyberpunk, Dark OLED, Swiss, Surrealism, Neo-Brutalism, Neo-Classic, Scrapbook, SketchUp, Luxury, Editorial, Y2K, Ethereal, Bohemian, Anthropomorphic, Victorian, Cybercore, Synthwave, Graffiti, Gothic, Mixed Media, Wabi-Sabi, Art Deco, Bauhaus, Memphis, Vaporwave, Steampunk, Art Nouveau, De Stijl, Material, Frutiger Aero, Dark Academia, Cottagecore, Kawaii, Pop Art, Holographic — to an HTML page using RcDesign, a single external script and stylesheet by Raffaele Catapano (https://github.com/MrGodLink/RcDesign). Use this skill whenever the user asks for one of these 47 style names by name, asks to "restyle"/"reskin" a page in a named aesthetic, or asks for buttons, nav bars, cards, toggles, modals, toasts, tabs, accordions, dropdowns, sliders or skeleton loaders in one of these looks, even if they don't mention RcDesign or a script by name.
---

# RcDesign

RcDesign is a single JS + CSS pair that implements **forty-seven** named UI
design styles on top of one shared set of components (buttons, cards, nav
bars, toggles, segmented controls, chips, tooltips, modals, toasts, tabs,
accordions, dropdown menus, sliders, skeleton loaders, text inputs, progress
bars, a bento grid utility, and a pointer-driven 3D tilt utility). Switching
styles is one attribute change — the markup never changes.

Use this skill instead of hand-rolling CSS for any of these forty-seven
styles:

`skeuomorphism`, `neumorphism`, `glassmorphism`, `claymorphism`,
`brutalism`, `minimalism`, `maximalism`, `liquid-glass`, `bento-grid`,
`spatial-ui`, `aurora`, `retro-pixel`, `cyberpunk`, `dark-oled`, `swiss`,
`surrealism`, `neo-brutalism`, `neo-classic`, `scrapbook`, `sketchup`,
`luxury`, `editorial`, `y2k`, `ethereal`, `bohemian`, `anthropomorphic`,
`victorian`, `cybercore`, `synthwave`, `graffiti`, `gothic`, `mixed-media`,
`wabi-sabi`, `art-deco`, `bauhaus`, `memphis`, `vaporwave`, `steampunk`,
`art-nouveau`, `de-stijl`, `material`, `frutiger-aero`, `dark-academia`,
`cottagecore`, `kawaii`, `pop-art`, `holographic`.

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

Pin a version/tag in production (`.../RcDesign@1.4.0/rc_design.js`) so a
future push to the repo can't change already-deployed pages. For local
or offline work, copy `rc_design.js` next to the page instead.

## Picking and applying a style

Set `data-rc-style` on `<html>` (or any container, which scopes the
theme to that subtree) to one of the style ids above, then call
`RcDesign.init()` once the script has loaded — or skip the call
entirely and just set the attribute before the script runs; RcDesign
scans the whole document on load and also exposes `RcDesign.init({style,
root, theme})` for doing it from JS:

```html
<html data-rc-style="art-deco">
...
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign@1.4.0/rc_design.js" defer></script>
```

```js
RcDesign.use('steampunk');           // switch the whole page at runtime
RcDesign.use('holographic', panel);  // scope a style to one container
RcDesign.setColorMode('dark');       // force dark; 'light' forces light;
                                      // omit to follow the OS setting
RcDesign.toast('Saved to your library');
```

If new markup is injected after the page has loaded (e.g. from a
framework re-render), call `RcDesign.refresh(container)` so the new
`.rc-nav`/`.rc-switch`/etc. elements get wired up.

## Markup reference

All styles share this markup — only `data-rc-style` changes the look:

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
- **Spatial tilt / 3D** — add class `rc-tilt` (pointer-following lean) or
  `rc-3d` (hover lift with the style's `--rc-3d-hover` pose and
  `--rc-shadow-3d` depth) to any element. Both honour `--rc-persp`,
  `--rc-tilt-max`, `--rc-3d-active` defined per style. Most effective
  with `liquid-glass`, `spatial-ui`, `claymorphism` and the glossy/vivid
  v1.4 styles (`y2k`, `holographic`, `frutiger-aero`, `kawaii`).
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

### Tactile & material (v1.0)
- **Skeuomorphism** — tactile, beveled, warm material light; realistic
  buttons that look pressable. Finance, hardware, "crafted" product pages.
- **Neumorphism** — soft, monochrome, same-hue extrusion with a dual
  light/dark shadow. Calm dashboards and settings screens. Keep body
  text on `--rc-ink`, not on colored surfaces — contrast is low.
- **Glassmorphism** — flat frosted panes over a colorful background,
  static. Marketing pages, onboarding flows.
- **Claymorphism** — inflated, squishy, pastel. Playful consumer apps,
  kids' products, friendly onboarding.
- **Liquid Glass** — dynamic lensing glass, pill shapes, a specular
  highlight that follows the pointer. iOS-style chrome, nav bars.
- **Spatial UI** — layered glass windows with real 3D tilt and parallax.
  Hero sections and feature showcases that should feel deep.
- **Bento Grid** — modular soft tiles of mixed sizes. Dashboards,
  feature grids, "everything at a glance" landing sections.
- **Material** — Google Material elevation, ripple, Roboto. Default
  Android-style apps, admin panels, anywhere users expect platform
  conventions.

### Flat & typographic (v1.0 + v1.3)
- **Brutalism** — flat slabs, hard offset shadows, zero blur, loud
  accent. Portfolios, zines, deliberately raw sites.
- **Minimalism** — near-monochrome, hairline borders, almost no shadow.
  Editorial, luxury, documentation.
- **Maximalism** — dense, saturated, patterned, decorative display type.
  Event pages, music/culture brands.
- **Swiss** — grid, flat Helvetica, one signal red. Design schools,
  architecture, anything International-Style.
- **Editorial** — magazine paper, heavy rules, serif heads. Newsrooms,
  long-form journalism, publishing.
- **Neo-Brutalism** — playful slabs, ink borders, rounded hard shadow.
  Indie SaaS landing pages, dev-tool marketing.
- **Luxury** — ivory/black, gold hairlines, foil sheen. High-end
  fashion, jewellery, hospitality.
- **Neo-Classic** — marble, gold double frame, serif small caps.
  Museums, heritage brands, fine-dining.

### Dark & techno (v1.0 + v1.3)
- **Aurora** — drifting aurora gradient behind frosted panes. Always
  dark. Landing pages, music/creative products.
- **Cyberpunk** — neon cyan edges, yellow/magenta on near-black with a
  grid. Always dark. Gaming, security, dev tools, sci-fi.
- **Cybercore** — terminal-green HUD, scanlines, corner brackets.
  Always dark. Ops dashboards, monitoring, hacker tooling.
- **Synthwave** — sunset sky, neon grid floor, chrome type. Always dark.
  Music, retro-futurism, night-mode marketing.
- **Vaporwave** — pastel pink/cyan, greco-roman, glitch RGB. Always
  dark. Dreamy landing pages, music, irony-coded brands. Cooler and more
  pastel than `synthwave`.
- **Holographic** — iridescent shifting conic gradient, chrome type.
  Always dark. Futuristic product reveals, collectibles, Web3.
- **Dark OLED** — true black, hairlines, no shadows. Always dark. Media
  apps on OLED, battery-friendly night UIs.

### Retro & playful (v1.0 + v1.3 + v1.4)
- **Retro Pixel** — 8-bit bevels, monospace, stepped motion. Games,
  indie tools, nostalgic brands.
- **Y2K** — bubblegum gel, chrome, holographic shimmer. Early-2000s
  nostalgia, music, fashion comebacks.
- **Frutiger Aero** — glossy aqua, water bubbles, sunlit nature.
  2004-era optimism: eco/tech brands, splash screens.
- **Memphis** — 80s squiggles, pastel+neon confetti. Playful consumer
  brands, kids' content, creative-agency fun pages.
- **Pop Art** — Ben-Day halftone, bold black outlines, comic slabs.
  Loud promo pages, events, youth marketing.
- **Kawaii** — candy pink, bubble rounded, sparkle. Stationery, sweets,
  kids' apps, cute e-commerce.

### Period revivals (v1.3 + v1.4)
- **Art Deco** — sunburst gold, ivory & onyx, stepped ziggurat forms.
  1920s luxury: cocktail bars, hotels, Gatsby-themed events.
- **Bauhaus** — primary red/blue/yellow, pure geometric forms. Design
  education, architecture, modernist brands.
- **De Stijl** — Mondrian: red/blue/yellow blocks on a black grid. Art
  galleries, cultural institutions, bold minimal statements.
- **Art Nouveau** — organic vines, sage & terracotta, flowing Mucha
  lines. Botanical brands, beauty/wellness, artisan goods.
- **Victorian** — parchment, burgundy & emerald, double gold frames.
  Tea rooms, bookshops, heritage products.
- **Gothic** — stone & ink, crimson tracery, blackletter. Horror,
  literature, metal/clothing brands, dark academia-adjacent.
- **Steampunk** — brass & copper, rivets, gear teeth, leather. Maker
  communities, fantasy games, Victorian-tech brands.

### Artisanal & textured (v1.3 + v1.4)
- **Scrapbook** — kraft paper, washi tape, tilted scraps, page curl.
  Personal blogs, journals, craft brands.
- **SketchUp** — pencil linework, model grid, axis colors. Architecture,
  prototyping tools, design-process pages.
- **Graffiti** — concrete wall, die-cut stickers, marker type, drips.
  Streetwear, music, urban culture.
- **Mixed Media** — collage, halftone, riso misregistration, tape.
  Editorial collage, zines, art-school portfolios.
- **Wabi-Sabi** — linen, clay, moss, hand-thrown asymmetry, kintsugi.
  Mindfulness, ceramics, slow-living brands.

### Atmosphere & mood (v1.3 + v1.4)
- **Surrealism** — dreamlike sky, melting blobs, levitating objects.
  Creative agencies, art events, anything otherworldly.
- **Ethereal** — pearl pastels, halo glow, floating glass. Weddings,
  beauty, wellness, spiritual brands.
- **Bohemian** — sand, terracotta, stitched edges, woven diamonds.
  Travel, fashion, artisan marketplaces.
- **Anthropomorphic** — living, breathing UI with faces and skin tones.
  Mascot-driven products, kids' apps, character brands.
- **Dark Academia** — candlelit library, leather, burgundy & forest.
  Always dark. Bookstores, study apps, poetry/literature sites.
- **Cottagecore** — gingham, wildflower, cream, sage & rose. Rural
  lifestyle, baking, gardening, cozy e-commerce.

## Notes for Claude

- Don't hand-author a competing CSS theme for these forty-seven names
  when this skill is available — load RcDesign and use its classes
  instead, so the result stays consistent with the rest of the user's
  RcDesign-based work.
- `rc_design.js`/`rc_design.css` at the repo root are a minified,
  name-mangled build meant for distribution; don't try to "clean up" or
  reformat them if asked to edit the library itself — edit
  `src/rc-design.js` / `src/rc-design.css` and rebuild (`npm run build`
  in the repo), per `build/build.mjs`.
- The engine ships forty-seven styles. To add a forty-eighth, add a new
  `[data-rc-style="..."]` token block in `src/rc-design.css` following
  the existing pattern (bg/surf/ink/acc/acc2/onacc/radius/border/blur/
  gloss/shadow/shadow-in/font-d/font-b, plus the `-d` dark variants
  bg-d/surf-d/ink-d/border-d, optionally bg-img), **a matching 3D block**
  (`--rc-persp`, `--rc-tilt-max`, `--rc-3d-hover`, optional
  `--rc-3d-active`, `--rc-shadow-3d`), and any per-style component
  tweaks; then **register the id in the `STYLES` array in
  `src/rc-design.js`** so `use()`/`init()` accept it. The shared
  components already read those tokens — no new component CSS needed.
- Always-dark styles (`aurora`, `cyberpunk`, `dark-oled`, `cybercore`,
  `synthwave`, `vaporwave`, `holographic`, `dark-academia`) ignore
  `setColorMode('light')` — they stay dark by design.
- The component-level overrides of `brutalism`, `retro-pixel`,
  `cyberpunk` and the uppercase-tracking styles apply to every
  descendant of the element carrying that style. When scoping several
  styles on one page, put them on separate containers and keep `<html>`
  on a style without such overrides (e.g. `minimalism`).
- Toasts are appended to `<body>` and follow the page-level style on
  `<html>`; modals are part of the page markup and follow their
  container.
- v1.4 also defines `--rc-noise` (a subtle SVG paper grain) in the
  `:root` globals. It is referenced by `scrapbook`, `victorian`,
  `graffiti`, `mixed-media`, `wabi-sabi`, `gothic` and `dark-academia`;
  previously the token was referenced but undefined, so those styles
  now render their intended grain.
