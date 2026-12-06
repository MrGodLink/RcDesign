# RcDesign

**English** | [Italiano](./README.it.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE) [![Version](https://img.shields.io/badge/version-1.4.0-green)](#) [![Platform](https://img.shields.io/badge/platform-Browser%20%7C%20JS%20%2B%20CSS-blue)](#) [![GitHub stars](https://img.shields.io/github/stars/MrGodLink/RcDesign?style=social)](https://github.com/MrGodLink/RcDesign/stargazers) [![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)](#) [![AI Agent](https://img.shields.io/badge/AI-Agent-purple)](#)

**One engine, forty-seven UI design styles, zero markup changes.** Skeuomorphism, Neumorphism, Glassmorphism, Claymorphism, Brutalism, Minimalism, Maximalism, Liquid Glass, Bento Grid, Spatial UI, Aurora, Retro Pixel, Cyberpunk, Dark OLED, Swiss, Surrealism, Neo-Brutalism, Neo-Classic, Scrapbook, SketchUp, Luxury, Editorial, Y2K, Ethereal, Bohemian, Anthropomorphic, Victorian, Cybercore, Synthwave, Graffiti, Gothic, Mixed Media, Wabi-Sabi, Art Deco, Bauhaus, Memphis, Vaporwave, Steampunk, Art Nouveau, De Stijl, Material, Frutiger Aero, Dark Academia, Cottagecore, Kawaii, Pop Art and Holographic — switch the whole look of a page with one attribute.

**[▶ Live demo](https://mrgodlink.github.io/RcDesign/)** — all forty-seven styles, switchable in the browser. No install needed.

---

## Overview

|                                       | Where                   | What it changes                                                      |
| ------------------------------------- | ------------------------ | --------------------------------------------------------------------- |
| **Engine** (`rc_design.js` + `.css`) | Any HTML page             | The visual style of buttons, cards, nav, toggles, modals, toasts, tabs, accordions, dropdowns, sliders and more  |
| **Skill** (`skills/rc-design/`)      | Claude Code and claude.ai | Teaches Claude when and how to use RcDesign instead of writing new CSS |

## Features

- **Forty-seven styles, one set of components** — buttons, cards, a nav bar, a toggle switch, a segmented control, chips, a tooltip, a modal, a toast, tabs, an accordion, a dropdown menu, a slider, a skeleton loader, a text input, a progress bar, a bento grid layout and a pointer-driven 3D tilt effect, all built once.
- **One attribute to switch everything** — `data-rc-style="brutalism"`
  on `<html>` or on any container; the markup underneath never changes.
- **3D depth per style** — every style ships its own `--rc-persp`,
  `--rc-tilt-max`, `--rc-3d-hover`/`--rc-3d-active` pose and
  `--rc-shadow-3d` depth, so `.rc-3d`/`.rc-tilt` elements lift, press,
  tilt or step in a way that matches the aesthetic.
- **Self-contained** — `rc_design.js` injects its own stylesheet, so a
  page only needs a single `<script>` tag.
- **Dark mode included** — every style follows the visitor's OS setting,
  or can be forced with `RcDesign.setColorMode('dark' | 'light')`.
- **Accessible by default** — real `<dialog>`, `role`/`aria-*` on every
  control, keyboard navigation on nav bars, segmented controls, tabs and dropdown menus, and
  `prefers-reduced-motion` turns off tilt/press/transition/shimmer/aurora effects.
- **Distributed** — (see [How it works](#how-it-works)).

## Requirements

- Any current browser (Chrome, Edge, Firefox, Safari) — the engine uses
  `backdrop-filter`, CSS custom properties, `<dialog>` and
  `prefers-color-scheme`.
- To rebuild from source or run the test: Node.js 18+. Nothing is
  required to just use the library on a page.

## Installation

```
git clone https://github.com/MrGodLink/RcDesign.git
```

### 1. CDN, one script tag (recommended)

```html
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign/rc_design.js" defer></script>
```

Pin a version in production so a future push to this repo can't change a
page that already shipped:

```html
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign@1.4.0/rc_design.js" defer></script>
```

> **Why jsDelivr and not `raw.githubusercontent.com`?** GitHub serves raw
> files as `text/plain` with `X-Content-Type-Options: nosniff`, which
> every modern browser refuses to execute as a `<script src>`. jsDelivr's
> GitHub CDN serves the correct JavaScript content type and is the
> standard way to load a GitHub-hosted script in a browser. The raw
> GitHub URL still works for downloading the file or importing its
> source, just not as a browser `<script src>`.

### 2. Download and self-host

Copy `rc_design.js` (and `rc_design.css`, only if you set
`init({ inject:false })` and want to `<link>` it yourself) into your
project.

### 3. Claude Code plugin / skill

This repository is itself a Claude Code plugin: `.claude-plugin/plugin.json`
points to `skills/rc-design/SKILL.md`, which teaches Claude when and how
to reach for RcDesign — and which style fits which brief — instead of
hand-rolling new CSS for one of the forty-seven looks above.

## Usage

```html
<html data-rc-style="claymorphism">
```

```js
RcDesign.styles;                     // the 47 valid style ids
RcDesign.use('liquid-glass');        // switch the whole page at runtime
RcDesign.use('spatial-ui', panel);   // or scope it to one container
RcDesign.setColorMode('dark');       // 'light' | 'dark' | omit for auto
RcDesign.toast('Saved to your library');
RcDesign.refresh(containerEl);       // wire up markup injected after load
```

### Styles

All forty-seven styles, grouped by family.

**Tactile & material** — `skeuomorphism`, `neumorphism`, `glassmorphism`, `claymorphism`, `liquid-glass`, `spatial-ui`, `bento-grid`, `material`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `skeuomorphism`    | Tactile, beveled, warm material light — buttons that look pressable.        |
| `neumorphism`      | Soft, monochrome, same-hue extrusion with a dual light/dark shadow.         |
| `glassmorphism`    | Flat frosted panes over a colorful background, static.                      |
| `claymorphism`     | Inflated, squishy, pastel — controls squish when pressed.                   |
| `liquid-glass`     | Dynamic lensing glass, pill shapes, a specular highlight that follows the pointer. |
| `spatial-ui`       | Layered glass windows with real 3D tilt and parallax.                       |
| `bento-grid`       | Modular soft tiles of mixed sizes on a light canvas.                        |
| `material`         | Google Material elevation, ripple, Roboto; the platform-conventions default. |

**Flat & typographic** — `brutalism`, `minimalism`, `maximalism`, `swiss`, `editorial`, `neo-brutalism`, `luxury`, `neo-classic`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `brutalism`        | Flat slabs, hard offset shadows, zero blur, loud accent.                    |
| `minimalism`       | Near-monochrome, hairline borders, almost no shadow.                        |
| `maximalism`       | Dense, saturated, patterned, decorative display type.                       |
| `swiss`            | Grid, flat Helvetica, one signal red; International-Style.                  |
| `editorial`        | Magazine paper, heavy rules, serif heads; newsrooms and long-form.          |
| `neo-brutalism`    | Playful slabs, ink borders, rounded hard shadow; indie SaaS.                |
| `luxury`           | Ivory/black, gold hairlines, foil sheen; high-end fashion and jewellery.    |
| `neo-classic`      | Marble, gold double frame, serif small caps; museums and heritage.          |

**Dark & techno** — `aurora`, `cyberpunk`, `cybercore`, `synthwave`, `vaporwave`, `holographic`, `dark-oled`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `aurora`           | Slowly drifting aurora gradient behind frosted panes. Always dark.          |
| `cyberpunk`        | Neon cyan edges, yellow/magenta on near-black with a grid. Always dark.     |
| `cybercore`        | Terminal-green HUD, scanlines, corner brackets. Always dark.                |
| `synthwave`        | Sunset sky, neon grid floor, chrome type. Always dark.                      |
| `vaporwave`        | Pastel pink/cyan, greco-roman, glitch RGB. Always dark; cooler than synthwave. |
| `holographic`      | Iridescent shifting conic gradient, chrome type. Always dark.               |
| `dark-oled`        | True-black canvas, hairline borders, no shadows — built for OLED. Always dark. |

**Retro & playful** — `retro-pixel`, `y2k`, `frutiger-aero`, `memphis`, `pop-art`, `kawaii`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `retro-pixel`      | 8-bit bevels, monospace type, stepped motion on a cream or deep-indigo canvas. |
| `y2k`              | Bubblegum gel, chrome, holographic shimmer; early-2000s nostalgia.          |
| `frutiger-aero`    | Glossy aqua, water bubbles, sunlit nature; 2004-era optimism.              |
| `memphis`          | 80s squiggles, pastel+neon confetti, die-cut shapes.                        |
| `pop-art`          | Ben-Day halftone, bold black outlines, comic slabs.                         |
| `kawaii`           | Candy pink, bubble rounded, sparkle; cute consumer and kids' apps.          |

**Period revivals** — `art-deco`, `bauhaus`, `de-stijl`, `art-nouveau`, `victorian`, `gothic`, `steampunk`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `art-deco`         | Sunburst gold, ivory & onyx, stepped ziggurat forms; 1920s luxury.          |
| `bauhaus`          | Primary red/blue/yellow, pure geometric forms; modernist.                   |
| `de-stijl`         | Mondrian: red/blue/yellow blocks on a black grid.                           |
| `art-nouveau`      | Organic vines, sage & terracotta, flowing Mucha lines.                      |
| `victorian`        | Parchment, burgundy & emerald, double gold frames.                          |
| `gothic`           | Stone & ink, crimson tracery, blackletter.                                  |
| `steampunk`        | Brass & copper, rivets, gear teeth, leather; Victorian-tech.                |

**Artisanal & textured** — `scrapbook`, `sketchup`, `graffiti`, `mixed-media`, `wabi-sabi`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `scrapbook`        | Kraft paper, washi tape, tilted scraps, page curl.                          |
| `sketchup`         | Pencil linework, model grid, axis colors; architecture and prototyping.     |
| `graffiti`         | Concrete wall, die-cut stickers, marker type, spray drips.                  |
| `mixed-media`      | Collage, halftone, riso misregistration, tape.                              |
| `wabi-sabi`        | Linen, clay, moss, hand-thrown asymmetry, kintsugi crack.                   |

**Atmosphere & mood** — `surrealism`, `ethereal`, `bohemian`, `anthropomorphic`, `dark-academia`, `cottagecore`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `surrealism`       | Dreamlike sky, melting blobs, levitating objects.                           |
| `ethereal`         | Pearl pastels, halo glow, floating glass.                                   |
| `bohemian`         | Sand, terracotta, stitched edges, woven diamonds.                           |
| `anthropomorphic`  | Living, breathing UI with faces and skin tones; mascot-driven products.    |
| `dark-academia`    | Candlelit library, leather, burgundy & forest. Always dark.                 |
| `cottagecore`      | Gingham, wildflower, cream, sage & rose; pastoral cozy.                     |

Component markup (buttons, nav, cards, toggle, segmented control, chips, tooltip, modal, bento grid, tilt/3D) is documented in full in [`skills/rc-design/SKILL.md`](./skills/rc-design/SKILL.md). The components added in 1.2.0 are below.

### Components added in 1.2.0

```html
<!-- Tabs -->
<div class="rc-tabs">
  <div role="tablist" aria-label="Sections">
    <button role="tab" id="t1" aria-controls="p1" aria-selected="true">One</button>
    <button role="tab" id="t2" aria-controls="p2" aria-selected="false">Two</button>
  </div>
  <div role="tabpanel" id="p1" aria-labelledby="t1">…</div>
  <div role="tabpanel" id="p2" aria-labelledby="t2" hidden>…</div>
</div>

<!-- Accordion (data-single = one open at a time) -->
<div class="rc-accordion" data-single>
  <details open><summary>Question</summary><div class="rc-accordion__body">Answer</div></details>
</div>

<!-- Dropdown (data-align="end" aligns the menu to the right edge) -->
<div class="rc-dd">
  <button class="rc-btn" aria-haspopup="menu" aria-expanded="false">Actions</button>
  <div class="rc-dd__menu" role="menu" hidden>
    <button role="menuitem" data-value="edit">Edit</button>
    <button role="menuitem" disabled>Archive</button>
  </div>
</div>

<!-- Slider (data-output = id of the element that shows the value) -->
<input type="range" class="rc-slider" min="0" max="100" value="40" data-output="vol" aria-label="Volume">

<!-- Skeleton loader (--text | --circle | --block), progress bar, text input -->
<span class="rc-skeleton rc-skeleton--text" aria-hidden="true"></span>
<div class="rc-progress" role="progressbar" aria-valuenow="65" aria-valuemin="0" aria-valuemax="100" style="--rc-n:65"><i></i></div>
<input class="rc-input" type="text" placeholder="…" aria-label="…">

<!-- Tooltip placement: data-pos="bottom" | "left" | "right" (default: top) -->
<span class="rc-tip" data-pos="bottom">…</span>
```

```js
document.querySelector('.rc-dd').addEventListener('rc:select', (e) => {
  console.log(e.detail.value);   // data-value of the chosen item (or its text)
});
```

### Customization

| What                                  | Where                                        |
| -------------------------------------- | ---------------------------------------------- |
| Design tokens for an existing style    | `src/rc-design.css`, the matching `[data-rc-style="…"]` block |
| Add a forty-eighth style               | Same file — add a token block **and a 3D block** (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`), then register the id in the `STYLES` array in `src/rc-design.js`. The shared component CSS already reads the tokens. |
| Icons available to `data-icon="…"`     | `ICONS` object in `src/rc-design.js`          |
| Build/obfuscation settings             | `build/build.mjs`                             |

## Use it with AI

RcDesign gives an AI assistant a ready-made design vocabulary, so generated pages stop looking alike and you don't need to ask for custom CSS every time. Paste this prompt into Claude, ChatGPT, Cursor or any coding assistant and replace the bracketed parts:

```text
Build a responsive web page for [describe your project].

Use RcDesign for ALL UI components — do not write custom CSS for buttons,
cards, navigation, toggles, modals or toasts.

1. Load it with a single tag in <head>:
   <script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign/rc_design.js" defer></script>
2. Set the style on <html>, e.g. <html data-rc-style="[style]">.
   Valid styles: skeuomorphism, neumorphism, glassmorphism, claymorphism,
   brutalism, minimalism, maximalism, liquid-glass, bento-grid, spatial-ui,
   aurora, retro-pixel, cyberpunk, dark-oled, swiss, surrealism,
   neo-brutalism, neo-classic, scrapbook, sketchup, luxury, editorial, y2k,
   ethereal, bohemian, anthropomorphic, victorian, cybercore, synthwave,
   graffiti, gothic, mixed-media, wabi-sabi, art-deco, bauhaus, memphis,
   vaporwave, steampunk, art-nouveau, de-stijl, material, frutiger-aero,
   dark-academia, cottagecore, kawaii, pop-art, holographic.
3. Use these classes: rc-btn (+ rc-btn--acc, rc-btn--hi, rc-btn--block),
   rc-card, rc-nav, rc-switch, rc-seg, rc-chip, rc-tip, rc-modal,
   rc-bento / rc-bento__item (data-span="1x1|2x1|1x2|2x2"), rc-tilt, rc-3d,
   rc-tabs, rc-accordion, rc-dd, rc-slider, rc-skeleton, rc-input,
   rc-progress.
4. Show messages with RcDesign.toast('text'). Switch style at runtime
   with RcDesign.use('style-id').
5. Reference: https://github.com/MrGodLink/RcDesign
```

Tip: ask for the same page in several styles ("now render it as `brutalism`") — only the `data-rc-style` value changes, the markup stays identical.

**Claude Code / claude.ai:** this repository is also a skill (`skills/rc-design/`), so Claude can pick RcDesign by itself when you ask for one of the forty-seven styles by name.

## How it works

RcDesign is a **token engine**, not forty-seven separate stylesheets. All forty-seven styles are the *same* structural CSS — the rules for `.rc-btn`, `.rc-card`,
`.rc-nav` and so on — reading the same set of ~20 custom properties
(`--rc-bg`, `--rc-surf`, `--rc-ink`, `--rc-acc`, `--rc-radius`,
`--rc-shadow`, `--rc-shadow-in`, `--rc-border`, `--rc-blur`, `--rc-gloss`,
`--rc-font-d`, `--rc-font-b`, …). A style is nothing more than one block
that sets those properties to different values under
`[data-rc-style="name"]` — that's the whole trick behind "one engine, forty-seven styles": `brutalism` sets a flat shadow and zero border-radius,
`claymorphism` sets a dual inset shadow and a large radius, `liquid-glass`
sets a blur and a pill radius, and the exact same `.rc-btn` renders as a
hard slab, a squishy blob or a frosted pill depending only on which block
is active. Each style also sets a small 3D block
(`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`) so the
`.rc-3d`/`.rc-tilt` depth matches the aesthetic.

At runtime, `rc_design.js`:

1. Injects its own `<style>` tag on first use (the CSS is embedded in the
   JS as a string, so one `<script>` tag is enough).
2. Sets `data-rc-style` on `<html>` (or the container you pass to `use()`),
   which is all the switching actually is — the browser's own cascade
   does the rest.
3. Scans the document once for `.rc-nav`, `.rc-seg`, `.rc-switch`,
   `.rc-chip`, `.rc-tilt`, `.rc-tabs`, `.rc-accordion`, `.rc-dd`, `.rc-slider` and `[data-rc-open]`/`[data-rc-close]`, and
   wires up click/keyboard behaviour and ARIA state on each — the nav's
   active-item marker is one small helper element whose position is
   driven by a `--rc-i` custom property set on click or arrow-key press.
   `RcDesign.refresh(root)` re-scans for anything added later.
4. `.rc-tilt` elements get `pointermove`/`pointerleave` listeners that set
   `--rc-rx`/`--rc-ry` (rotation angles) from the pointer position; the
   CSS turns those into a `perspective()`/`rotateX()`/`rotateY()`
   transform. `.rc-3d` elements lift into their `--rc-3d-hover` pose on
   hover/focus and drop into `--rc-3d-active` on press. This works under
   any style.

```
npm install
npm run build   # regenerate rc_design.js / rc_design.css from src/
npm test        # functional smoke test against the regenerated build
```

## Architecture

```
RcDesign/
├── rc_design.js            Distributed build — load this one file as a <script>.
├── rc_design.css           Distributed build — optional standalone stylesheet.
├── src/
│   ├── rc-design.js        Readable, maintained source.
│   └── rc-design.css       Readable, maintained source.
├── examples/
│   └── demo.html           All forty-seven styles with a live switcher.
├── skills/
│   └── rc-design/
│       └── SKILL.md        Claude Code skill: when/how to use RcDesign.
├── .claude-plugin/
│   └── plugin.json         Plugin metadata (author, repo, skill location).
├── LICENSE
├── README.md
└── README.it.md
```

## Limitations

- `backdrop-filter`/blur-based styles (`glassmorphism`, `liquid-glass`,
  `spatial-ui`, `vaporwave`, `frutiger-aero`, `holographic`) fall back to
  a solid surface where the browser doesn't support it — the page still
  works, just without the frosted look.
- The pointer-tilt effect only reacts to `pointerType: "mouse"`; it is
  intentionally inert on touch, and disabled entirely under
  `prefers-reduced-motion`.
- Always-dark styles — `aurora`, `cyberpunk`, `cybercore`, `synthwave`,
  `vaporwave`, `holographic`, `dark-oled`, `dark-academia` — ignore
  `setColorMode('light')`.
- The component-level overrides of `brutalism`, `retro-pixel`,
  `cyberpunk` and the uppercase-tracking styles apply to every descendant of the element carrying that style. If you scope several styles on one page, put them on separate containers and keep `<html>` on a style without such overrides.
- Toasts are appended to `<body>`, so they follow the page-level style (`<html>`), not a scoped container; modals live in your markup and follow their container.
- In the distributed build the `--rc-*` custom properties are renamed (except `--rc-n`, the public input of `.rc-progress`) — customize tokens in `src/`, not on the built file.
- The distributed `rc_design.js`/`.css` are a build output, not meant to
  be hand-edited — edit `src/` and run `npm run build`.
- Not extensively tested across every browser/OS combination: feedback
  and issues are welcome.

## Privacy and responsible use

- RcDesign makes no network requests of its own beyond loading the
  script/stylesheet itself: no analytics, no tracking, no calls home.
- This is an independent project, not affiliated with or endorsed by
  Anthropic, Apple, or any design movement it names stylistically.

## Changelog

### 1.4.0

- **14 new styles:** `art-deco`, `bauhaus`, `memphis`, `vaporwave`,
  `steampunk`, `art-nouveau`, `de-stijl`, `material`, `frutiger-aero`,
  `dark-academia`, `cottagecore`, `kawaii`, `pop-art`, `holographic`.
- Each new style ships a full token block, a matching 3D block
  (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-3d-active`/`--rc-shadow-3d`),
  a dark-mode override where needed, and per-style component adjustments.
- **Fix:** the `--rc-noise` paper-grain token (referenced by `scrapbook`,
  `victorian`, `graffiti`, `mixed-media`, `wabi-sabi`, `gothic` and the
  new `dark-academia`) was referenced but never defined — it is now
  provided in the `:root` globals, so those styles render their intended
  grain.
- `src/rc-design.js` `STYLES` registry extended to all 47 ids (so
  `use()`/`init()` accept every style); `VERSION` bumped to `1.4.0`.

### 1.3.0

- **19 new styles:** `swiss`, `surrealism`, `neo-brutalism`, `neo-classic`,
  `scrapbook`, `sketchup`, `luxury`, `editorial`, `y2k`, `ethereal`,
  `bohemian`, `anthropomorphic`, `victorian`, `cybercore`, `synthwave`,
  `graffiti`, `gothic`, `mixed-media`, `wabi-sabi`.
- Per-style 3D blocks and per-style component adjustments
  (backgrounds, type, decorative `::before`/`::after`, ambient
  animations) added for every style.
- Page-level backdrops for `synthwave` (perspective neon floor),
  `cybercore` (scanlines) and the always-dark themes.

### 1.2.0

- **4 new styles:** `aurora`, `retro-pixel`, `cyberpunk`, `dark-oled`.
- **New components:** tabs, accordion, dropdown (emits `rc:select`), slider, skeleton loader, text input and progress bar; tooltip placement through `data-pos`.
- New design token `--rc-bg-img` (page/container background image, used by `aurora` and `cyberpunk`).

### 1.1.0 and earlier

See the [commit history](https://github.com/MrGodLink/RcDesign/commits/main).

## Credits

Created by **Raffaele Catapano** — [github.com/MrGodLink](https://github.com/MrGodLink)

If you reuse, modify or redistribute this project, please keep the
copyright notice and credit the original author, as required by the MIT
License.

Bug reports and ideas are welcome in the
[issue tracker](https://github.com/MrGodLink/RcDesign/issues).

## License

Released under the MIT License — see [LICENSE](./LICENSE).
