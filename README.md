# RcDesign

**English** | [Italiano](./README.it.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE) [![Version](https://img.shields.io/badge/version-2.0.0-green)](#) [![Platform](https://img.shields.io/badge/platform-Browser%20%7C%20JS%20%2B%20CSS-blue)](#) [![GitHub stars](https://img.shields.io/github/stars/MrGodLink/RcDesign?style=social)](https://github.com/MrGodLink/RcDesign/stargazers) [![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)](#) [![AI Agent](https://img.shields.io/badge/AI-Agent-purple)](#)

**One engine, seventy-seven UI design styles, zero markup changes.** Skeuomorphism, Neumorphism, Glassmorphism, Claymorphism, Brutalism, Minimalism, Maximalism, Liquid Glass, Bento Grid, Spatial UI, Aurora, Retro Pixel, Cyberpunk, Dark OLED, Swiss, Surrealism, Neo-Brutalism, Neo-Classic, Scrapbook, SketchUp, Luxury, Editorial, Y2K, Ethereal, Bohemian, Anthropomorphic, Victorian, Cybercore, Synthwave, Graffiti, Gothic, Mixed Media, Wabi-Sabi, Art Deco, Bauhaus, Memphis, Vaporwave, Steampunk, Art Nouveau, De Stijl, Material, Frutiger Aero, Dark Academia, Cottagecore, Kawaii, Pop Art, Holographic — plus 30 new styles across historical movements, cultural traditions and contemporary aesthetics — Constructivism, Futurism, Streamline Moderne, Mid-Century, Dadaism, Atompunk, Cassette Futurism, Dieselpunk, Ukiyo-e, Chinese Imperial, Islamic Geometric, Mughal, Byzantine, Celtic, Mesoamerican, Mediterranean, Solarpunk, Corporate Memphis, Glitch Art, Liminal, Grunge, Punk, Noir, Weirdcore, Old Money, Gothic Lolita, Miami Deco, Nautical, Scandi and Biophilic. Switch the whole look of a page with one attribute.

**[▶ Live demo](https://mrgodlink.github.io/RcDesign/)** — all seventy-seven styles, switchable in the browser. No install needed.

---

## Overview

|                                       | Where                   | What it changes                                                      |
| ------------------------------------- | ------------------------ | --------------------------------------------------------------------- |
| **Engine** (`rc_design.js` + `.css`) | Any HTML page             | The visual style of buttons, cards, nav, toggles, modals, toasts, tabs, accordions, dropdowns, sliders and more, plus 3D/motion primitives and modern media-feature adaptations |
| **Skill** (`skills/rc-design/`)      | Claude Code and claude.ai | Teaches Claude when and how to use RcDesign instead of writing new CSS |

## Features

- **Seventy-seven styles, one set of components** — buttons, cards, a nav bar, a toggle switch, a segmented control, chips, a tooltip, a modal, a toast, tabs, an accordion, a dropdown menu, a slider, a skeleton loader, a text input, a progress bar, a bento grid layout and a pointer-driven 3D tilt effect, all built once.
- **One attribute to switch everything** — `data-rc-style="brutalism"` on `<html>` or on any container; the markup underneath never changes.
- **3D depth per style** — every style ships its own `--rc-persp`, `--rc-tilt-max`, `--rc-3d-hover`/`--rc-3d-active` pose and `--rc-shadow-3d` depth, so `.rc-3d`/`.rc-tilt` elements lift, press, tilt or step in a way that matches the aesthetic.
- **20 motion & 3D primitives (v2.0)** — beyond the original tilt, the engine now drives flip cards, 3D cubes, origami folds, coverflow carousels, page-turning books, orbiting elements, magnetic buttons, cursor spotlights, draggable 3D rotation, scroll parallax, ripples, marquees, typewriters, scroll-reveals, neon flicker, ambient particles (snow / confetti / fireflies), animated rainbow borders and shine sweeps.
- **12 modern media adaptations (v2.0)** — automatic light/dark from the OS, high-contrast, reduced-transparency, Windows forced-colors, touch-pointer targets, no-hover fallbacks, wide-gamut (P3) color, HDR dynamic range, reduced-data, a print stylesheet, native scroll-driven animations (`animation-timeline`) and View Transitions API hooks.
- **Self-contained** — `rc_design.js` injects its own stylesheet, so a page only needs a single `<script>` tag.
- **Dark mode included** — every style follows the visitor's OS setting, or can be forced with `RcDesign.setColorMode('dark' | 'light')`.
- **Accessible by default** — real `<dialog>`, `role`/`aria-*` on every control, keyboard navigation on nav bars, segmented controls, tabs and dropdown menus, and `prefers-reduced-motion` turns off tilt/press/transition/shimmer/aurora effects as well as the new magnetic, spotlight, drag-3D and parallax primitives.

## Requirements

- Any current browser (Chrome, Edge, Firefox, Safari) — the engine uses `backdrop-filter`, CSS custom properties, `<dialog>` and `prefers-color-scheme`.
- The v2.0 3D/motion primitives and media features are progressive enhancements: scroll-driven animations and View Transitions need Chrome/Edge 115+; everything else degrades gracefully on older browsers or under reduced-motion / coarse-pointer settings.
- To rebuild from source or run the test: Node.js 18+. Nothing is required to just use the library on a page.

## Installation

```
git clone https://github.com/MrGodLink/RcDesign.git
```

### 1. CDN, one script tag (recommended)

```html
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign@2.0.0/rc_design.js" defer></script>
```

Pin a version in production so a future push to this repo can't change a page that already shipped:

> **Why jsDelivr and not `raw.githubusercontent.com`?** GitHub serves raw files as `text/plain` with `X-Content-Type-Options: nosniff`, which every modern browser refuses to execute as a `<script src>`. jsDelivr's GitHub CDN serves the correct JavaScript content type and is the standard way to load a GitHub-hosted script in a browser. The raw GitHub URL still works for downloading the file or importing its source, just not as a browser `<script src>`.

### 2. Download and self-host

Copy `rc_design.js` (and `rc_design.css`, only if you set `init({ inject:false })` and want to `<link>` it yourself) into your project.

### 3. Claude Code plugin / skill

This repository is itself a Claude Code plugin: `.claude-plugin/plugin.json` points to `skills/rc-design/SKILL.md`, which teaches Claude when and how to reach for RcDesign — and which style fits which brief — instead of hand-rolling new CSS for one of the seventy-seven looks above.

## Usage

```html
<html data-rc-style="claymorphism">
```

```js
RcDesign.styles;                     // the 77 valid style ids
RcDesign.use('liquid-glass');        // switch the whole page at runtime
RcDesign.use('spatial-ui', panel);   // or scope it to one container
RcDesign.setColorMode('dark');       // 'light' | 'dark' | omit for auto
RcDesign.toast('Saved to your library');
RcDesign.refresh(containerEl);       // wire up markup injected after load
```

### Styles

All seventy-seven styles, grouped by family.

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

**Historical movements (v2.0)** — `constructivism`, `futurism`, `streamline-moderne`, `mid-century`, `dadaism`, `atompunk`, `cassette-futurism`, `dieselpunk`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `constructivism`   | Soviet propaganda red/black, diagonal slab type, hard offset shadows.      |
| `futurism`         | Italian Futurist speed lines, ochre on charcoal, clipped angular panels.   |
| `streamline-moderne` | Aerodynamic Art Deco, chrome gold on pastel, horizontal fluting.         |
| `mid-century`      | Atomic-age mustard/teal, boomerang curves, Eames-era warmth.               |
| `dadaism`          | Collage chaos, dashed borders, randomly rotated panels, ransom-note type.  |
| `atompunk`         | Raygun Gothic, chrome on midnight, starburst glows, Orbitron type.         |
| `cassette-futurism`| Amber CRT terminal, scanlines, monospace, retro-sci-fi UI.                 |
| `dieselpunk`       | Interwar rivets, stencil type, olive/brass, chunky borders.                |

**Cultural & regional (v2.0)** — `ukiyo-e`, `chinese-imperial`, `islamic-geometric`, `mughal`, `byzantine`, `celtic`, `mesoamerican`, `mediterranean`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `ukiyo-e`          | Japanese woodblock, vermilion on indigo paper, hairline frames.            |
| `chinese-imperial` | Lacquer red & gold, repeating diagonal weave, dragon-palace warmth.        |
| `islamic-geometric`| Repeating conic tessellation, gold on emerald, no figurative elements.     |
| `mughal`           | Indian palace gold, arched frames, deep red & green.                       |
| `byzantine`        | Gold-mosaic glow, crimson & gold double frames, imperial purple.           |
| `celtic`           | Knotwork grid, forest green & bronze, layered roundel borders.             |
| `mesoamerican`     | Aztec/Maya stepped conic patterns, ochre & jade, terracotta.               |
| `mediterranean`    | Santorini white & blue, terracotta accents, sun-bleached stucco.           |

**Contemporary & trend (v2.0)** — `solarpunk`, `corporate-memphis`, `glitch-art`, `liminal`, `grunge`, `punk`, `noir`, `weirdcore`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `solarpunk`        | Eco-utopia, green & gold, rounded organic shapes, sunlit gradients.        |
| `corporate-memphis`| Alegria flat illustration, big-head figures, coral/teal pill shapes.      |
| `glitch-art`       | RGB-split magenta/cyan, datamosh shadows, monospace.                       |
| `liminal`          | Empty in-between spaces, desaturated, low-saturation uncanny calm.        |
| `grunge`           | Distressed textures, Special Elite type, overlay grain, muted earth.      |
| `punk`             | Ransom-note, safety-pin red on black, clipped angular buttons.            |
| `noir`             | Film-noir grayscale, venetian-blind stripes, high contrast.               |
| `weirdcore`        | Nostalgic uncanny collage, purple/teal, soft glows, dreamlike unease.     |

**Crossover & lifestyle (v2.0)** — `old-money`, `gothic-lolita`, `miami-deco`, `nautical`, `scandi`, `biophilic`.

| Style             | Look                                                                       |
| ------------------ | --------------------------------------------------------------------------- |
| `old-money`        | Quiet luxury, Garamond serif, cream & navy, restrained gold.               |
| `gothic-lolita`    | Gothic + kawaii, deep wine & blush, arched frames, italic serif.          |
| `miami-deco`       | Tropical Art Deco, hot pink/cyan neon on midnight, Poiret type.           |
| `nautical`         | Maritime navy, rope & brass, striped backgrounds, anchor-clean.           |
| `scandi`           | Nordic hygge, pale wood, muted sage, generous whitespace.                 |
| `biophilic`        | Nature-integrated, moss green & earth, organic curves, living surfaces.   |

Component markup (buttons, nav, cards, toggle, segmented control, chips, tooltip, modal, bento grid, tilt/3D) is documented in full in [`skills/rc-design/SKILL.md`](./skills/rc-design/SKILL.md). The components added in 1.2.0 are below.

### 3D & motion primitives (v2.0)

Beyond the original `.rc-3d` and `.rc-tilt`, twenty new primitives ship in v2.0. Some are pure CSS; the nine that need pointer/scroll input are wired up automatically by `RcDesign.refresh()`.

| Class             | Kind        | What it does                                                              |
| ------------------ | ----------- | ------------------------------------------------------------------------- |
| `.rc-tilt`         | pointer 3D  | Original tilt — rotates toward the cursor (`--rc-rx`/`--rc-ry`).         |
| `.rc-3d`           | hover 3D    | Original lift — `--rc-3d-hover` pose on hover, `--rc-3d-active` on press. |
| `.rc-flip`         | JS + CSS    | Flip card — click / Enter / Space toggles `[data-flipped]` (rotateY 180°). |
| `.rc-cube`         | CSS         | Six-face cube that auto-spins (`[data-face]` for each side).             |
| `.rc-fold`         | CSS         | Origami fold — `rotateX(-35deg)` on hover/focus.                         |
| `.rc-carousel-3d`  | JS + CSS    | 3D coverflow — `[data-3d-slide]` items positioned via `[data-3d-pos]`; `[data-3d-prev]`/`[data-3d-next]` and arrow keys move it. |
| `.rc-book`         | JS + CSS    | Page-turning book — click turns the next `[data-page]`, Shift+click goes back, Arrow keys work too. |
| `.rc-orbit`        | CSS         | Up to six children orbit the center (`[data-orbit-r="1..6"]`).           |
| `.rc-magnet`       | JS          | Button drifts toward the cursor (`--rc-mx-off`/`--rc-my-off`); `data-magnet` sets the strength (default 0.3). Disabled on touch / reduced-motion. |
| `.rc-spotlight`    | JS          | Radial highlight follows the cursor (`--rc-mx`/`--rc-my`). Disabled on touch / reduced-motion. |
| `.rc-drag-3d`      | JS          | Pointer-drag rotation (`--rc-drag-x`/`--rc-drag-y`), clamped ±80°, with pointer capture. Disabled under reduced-motion. |
| `.rc-parallax`     | JS fallback | Scroll parallax via `--rc-py`; uses native `animation-timeline: scroll()` where supported, JS otherwise. `data-depth="1..3"` sets the multiplier. |
| `.rc-ripple`       | JS + CSS    | Material-style ripple from the click origin (`--rc-rx`/`--rc-ry`).       |
| `.rc-marquee`      | CSS         | Infinite horizontal scroll; `data-dir="right"`, `data-speed="slow|fast"`. |
| `.rc-typewriter`   | CSS         | Type-on reveal with blinking caret; set `--rc-tw-max` to the character count. |
| `.rc-reveal`       | CSS         | Scroll-reveal via `animation-timeline: view()`; fades+lifts into place. |
| `.rc-neon`         | CSS         | Multi-layer neon glow text-shadow with a flicker keyframe.              |
| `.rc-particles`    | CSS         | Ambient particles — `data-kind="snow|confetti|fireflies"`.              |
| `.rc-rainbow-border` | CSS       | Animated conic-gradient border (uses `@property --rc-rb-angle`).         |
| `.rc-shine`        | CSS         | Diagonal shine sweep on hover/focus.                                     |

### Media-feature adaptations (v2.0)

Twelve progressive-enhancement blocks react to the visitor's device and preferences. They are all CSS — no JS call needed.

| Media query / feature                | Effect                                                                 |
| ------------------------------------ | ---------------------------------------------------------------------- |
| `prefers-color-scheme: light/dark`   | When `<html>` has no explicit `data-theme`, the active style auto-adapts to the OS. |
| `prefers-contrast: more`             | Drops blur, thickens borders to 2px, removes text-shadows and filters. |
| `prefers-reduced-transparency: reduce` | Removes blur and replaces translucent surfaces with the solid variant. |
| `forced-colors: active`              | Windows high-contrast mode: strips shadows/gloss, uses `CanvasText` borders, `Highlight` for accent buttons. |
| `pointer: coarse`                    | Touch devices: minimum 44×44px hit targets, disables `.rc-tilt`.       |
| `hover: none`                        | Disables hover-only transforms, spotlights and shine sweeps.           |
| `color-gamut: p3`                    | Wide-gamut OLED: accent colors can switch to `color(display-p3 …)`.    |
| `dynamic-range: high`                | HDR: dark styles go true-black, neon/amount gain saturation.           |
| `prefers-reduced-data: reduce`       | Drops background images and the SVG noise grain to save bandwidth.     |
| `print`                              | Strips blur/shadow/glow, forces white background, hides nav/toasts, avoids breaking cards across pages. |
| `@supports (animation-timeline: scroll())` | Enables native scroll-driven parallax (no JS).                    |
| `@supports (view-transition-name: none)`   | Hooks into the View Transitions API for smooth page transitions.  |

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
| Add a seventy-eighth style             | Same file — add a token block **and a 3D block** (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`), then register the id in the `STYLES` array in `src/rc-design.js`. The shared component CSS already reads the tokens. |
| Add a new 3D/motion primitive          | `src/rc-design.css` for the CSS class + keyframes; if it needs pointer/scroll input, add a `setup*` function and a line in `refresh()` in `src/rc-design.js`. |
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
   dark-academia, cottagecore, kawaii, pop-art, holographic,
   constructivism, futurism, streamline-moderne, mid-century, dadaism,
   atompunk, cassette-futurism, dieselpunk, ukiyo-e, chinese-imperial,
   islamic-geometric, mughal, byzantine, celtic, mesoamerican, mediterranean,
   solarpunk, corporate-memphis, glitch-art, liminal, grunge, punk, noir,
   weirdcore, old-money, gothic-lolita, miami-deco, nautical, scandi, biophilic.
3. Use these classes: rc-btn (+ rc-btn--acc, rc-btn--hi, rc-btn--block),
   rc-card, rc-nav, rc-switch, rc-seg, rc-chip, rc-tip, rc-modal,
   rc-bento / rc-bento__item (data-span="1x1|2x1|1x2|2x2"), rc-tilt, rc-3d,
   rc-tabs, rc-accordion, rc-dd, rc-slider, rc-skeleton, rc-input,
   rc-progress, and the v2.0 motion primitives rc-flip, rc-cube, rc-fold,
   rc-carousel-3d, rc-book, rc-orbit, rc-magnet, rc-spotlight, rc-drag-3d,
   rc-parallax, rc-ripple, rc-marquee, rc-typewriter, rc-reveal, rc-neon,
   rc-particles, rc-rainbow-border, rc-shine.
4. Show messages with RcDesign.toast('text'). Switch style at runtime
   with RcDesign.use('style-id').
5. Reference: https://github.com/MrGodLink/RcDesign
```

Tip: ask for the same page in several styles ("now render it as `brutalism`") — only the `data-rc-style` value changes, the markup stays identical.

**Claude Code / claude.ai:** this repository is also a skill (`skills/rc-design/`), so Claude can pick RcDesign by itself when you ask for one of the seventy-seven styles by name.

## How it works

RcDesign is a **token engine**, not seventy-seven separate stylesheets. All seventy-seven styles are the *same* structural CSS — the rules for `.rc-btn`, `.rc-card`, `.rc-nav` and so on — reading the same set of ~20 custom properties (`--rc-bg`, `--rc-surf`, `--rc-ink`, `--rc-acc`, `--rc-radius`, `--rc-shadow`, `--rc-shadow-in`, `--rc-border`, `--rc-blur`, `--rc-gloss`, `--rc-font-d`, `--rc-font-b`, …). A style is nothing more than one block that sets those properties to different values under `[data-rc-style="name"]` — that's the whole trick behind "one engine, seventy-seven styles": `brutalism` sets a flat shadow and zero border-radius, `claymorphism` sets a dual inset shadow and a large radius, `liquid-glass` sets a blur and a pill radius, and the exact same `.rc-btn` renders as a hard slab, a squishy blob or a frosted pill depending only on which block is active. Each style also sets a small 3D block (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`) so the `.rc-3d`/`.rc-tilt` depth matches the aesthetic.

At runtime, `rc_design.js`:

1. Injects its own `<style>` tag on first use (the CSS is embedded in the JS as a string, so one `<script>` tag is enough).
2. Sets `data-rc-style` on `<html>` (or the container you pass to `use()`), which is all the switching actually is — the browser's own cascade does the rest.
3. Scans the document once for `.rc-nav`, `.rc-seg`, `.rc-switch`, `.rc-chip`, `.rc-tilt`, `.rc-tabs`, `.rc-accordion`, `.rc-dd`, `.rc-slider` and `[data-rc-open]`/`[data-rc-close]`, plus the v2.0 primitives `.rc-flip`, `.rc-book`, `.rc-carousel-3d`, `.rc-magnet`, `.rc-spotlight`, `.rc-drag-3d`, `.rc-parallax` and `.rc-ripple`, and wires up click/keyboard behaviour and ARIA state on each. `RcDesign.refresh(root)` re-scans for anything added later.
4. `.rc-tilt` elements get `pointermove`/`pointerleave` listeners that set `--rc-rx`/`--rc-ry` (rotation angles) and `--rc-mx`/`--rc-my` (cursor position) from the pointer position; the CSS turns those into a `perspective()`/`rotateX()`/`rotateY()` transform. `.rc-3d` elements lift into their `--rc-3d-hover` pose on hover/focus and drop into `--rc-3d-active` on press. The v2.0 primitives follow the same pattern: each one feeds a small set of `--rc-*` custom properties that the CSS turns into the visible effect. This works under any style.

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
│   └── demo.html           All seventy-seven styles with a live switcher, plus a 3D/motion playground.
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

- `backdrop-filter`/blur-based styles (`glassmorphism`, `liquid-glass`, `spatial-ui`, `vaporwave`, `frutiger-aero`, `holographic`) fall back to a solid surface where the browser doesn't support it — the page still works, just without the frosted look.
- The pointer-tilt effect only reacts to `pointerType: "mouse"`; it is intentionally inert on touch, and disabled entirely under `prefers-reduced-motion`. The same applies to the v2.0 `.rc-magnet`, `.rc-spotlight` and `.rc-drag-3d` primitives.
- `.rc-reveal` and the JS-free `.rc-parallax` path use `animation-timeline`, which is currently Chrome/Edge 115+ only. On other browsers the parallax falls back to the JS driver, and reveal elements should be combined with a `.is-visible` class or the JS fallback in your own code if you need cross-browser parity.
- `.rc-rainbow-border` relies on `@property --rc-rb-angle`, which is Chromium-based only; on Firefox/Safari the border renders as a static conic gradient without the spin.
- Always-dark styles — `aurora`, `cyberpunk`, `cybercore`, `synthwave`, `vaporwave`, `holographic`, `dark-oled`, `dark-academia`, `cassette-futurism`, `noir` — ignore `setColorMode('light')`.
- The component-level overrides of `brutalism`, `retro-pixel`, `cyberpunk` and the uppercase-tracking styles apply to every descendant of the element carrying that style. If you scope several styles on one page, put them on separate containers and keep `<html>` on a style without such overrides.
- Toasts are appended to `<body>`, so they follow the page-level style (`<html>`), not a scoped container; modals live in your markup and follow their container.
- In the distributed build the `--rc-*` custom properties are renamed (except `--rc-n`, the public input of `.rc-progress`) — customize tokens in `src/`, not on the built file.
- The distributed `rc_design.js`/`.css` are a build output, not meant to be hand-edited — edit `src/` and run `npm run build`.
- Not extensively tested across every browser/OS combination: feedback and issues are welcome.

## Privacy and responsible use

- RcDesign makes no network requests of its own beyond loading the script/stylesheet itself: no analytics, no tracking, no calls home.
- This is an independent project, not affiliated with or endorsed by Anthropic, Apple, or any design movement it names stylistically.

## Changelog

### 2.0.0

- **30 new styles** across four new families:
  - *Historical movements:* `constructivism`, `futurism`, `streamline-moderne`, `mid-century`, `dadaism`, `atompunk`, `cassette-futurism`, `dieselpunk`.
  - *Cultural & regional:* `ukiyo-e`, `chinese-imperial`, `islamic-geometric`, `mughal`, `byzantine`, `celtic`, `mesoamerican`, `mediterranean`.
  - *Contemporary & trend:* `solarpunk`, `corporate-memphis`, `glitch-art`, `liminal`, `grunge`, `punk`, `noir`, `weirdcore`.
  - *Crossover & lifestyle:* `old-money`, `gothic-lolita`, `miami-deco`, `nautical`, `scandi`, `biophilic`.
- **20 new 3D/motion primitives:** `rc-flip`, `rc-cube`, `rc-fold`, `rc-carousel-3d`, `rc-book`, `rc-orbit`, `rc-magnet`, `rc-spotlight`, `rc-drag-3d`, `rc-parallax`, `rc-ripple`, `rc-marquee`, `rc-typewriter`, `rc-reveal`, `rc-neon`, `rc-particles`, `rc-rainbow-border`, `rc-shine` — plus 13 new `@keyframes` (`rc-cube-spin`, `rc-orbit-spin`, `rc-glitch`, `rc-marquee`, `rc-typewriter`, `rc-blink-caret`, `rc-reveal`, `rc-neon-flicker`, `rc-particles-fall`, `rc-particles-float`, `rc-rainbow-spin`, `rc-shine-sweep`, `rc-ripple-expand`).
- **12 new media-feature adaptations:** `prefers-color-scheme`, `prefers-contrast`, `prefers-reduced-transparency`, `forced-colors`, `pointer: coarse`, `hover: none`, `color-gamut: p3`, `dynamic-range: high`, `prefers-reduced-data`, `print`, `@supports (animation-timeline: scroll())`, `@supports (view-transition-name: none)`.
- `src/rc-design.js` `STYLES` registry extended to all 77 ids; `setupTilt` now also feeds `--rc-mx`/`--rc-my`; nine new `setup*` functions (`setupFlip`, `setupBook`, `setupCarousel3d`, `setupMagnet`, `setupSpotlight`, `setupDrag3d`, `setupParallax`, `setupRipple`) wired into `refresh()`; shared `reducedMotion()`/`coarsePointer()` helpers. `VERSION` bumped to `2.0.0`.
- The CSS source is stripped of all inline comments except the leading header.

### 1.4.0

- **14 new styles:** `art-deco`, `bauhaus`, `memphis`, `vaporwave`, `steampunk`, `art-nouveau`, `de-stijl`, `material`, `frutiger-aero`, `dark-academia`, `cottagecore`, `kawaii`, `pop-art`, `holographic`.
- Each new style ships a full token block, a matching 3D block (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-3d-active`/`--rc-shadow-3d`), a dark-mode override where needed, and per-style component adjustments.
- **Fix:** the `--rc-noise` paper-grain token (referenced by `scrapbook`, `victorian`, `graffiti`, `mixed-media`, `wabi-sabi`, `gothic` and the new `dark-academia`) was referenced but never defined — it is now provided in the `:root` globals, so those styles render their intended grain.
- `src/rc-design.js` `STYLES` registry extended to all 47 ids (so `use()`/`init()` accept every style); `VERSION` bumped to `1.4.0`.

### 1.3.0

- **19 new styles:** `swiss`, `surrealism`, `neo-brutalism`, `neo-classic`, `scrapbook`, `sketchup`, `luxury`, `editorial`, `y2k`, `ethereal`, `bohemian`, `anthropomorphic`, `victorian`, `cybercore`, `synthwave`, `graffiti`, `gothic`, `mixed-media`, `wabi-sabi`.
- Per-style 3D blocks and per-style component adjustments (backgrounds, type, decorative `::before`/`::after`, ambient animations) added for every style.
- Page-level backdrops for `synthwave` (perspective neon floor), `cybercore` (scanlines) and the always-dark themes.

### 1.2.0

- **4 new styles:** `aurora`, `retro-pixel`, `cyberpunk`, `dark-oled`.
- **New components:** tabs, accordion, dropdown (emits `rc:select`), slider, skeleton loader, text input and progress bar; tooltip placement through `data-pos`.
- New design token `--rc-bg-img` (page/container background image, used by `aurora` and `cyberpunk`).

### 1.1.0 and earlier

See the [commit history](https://github.com/MrGodLink/RcDesign/commits/main).

## Credits

Created by **Raffaele Catapano** — [github.com/MrGodLink](https://github.com/MrGodLink)

If you reuse, modify or redistribute this project, please keep the copyright notice and credit the original author, as required by the MIT License.

Bug reports and ideas are welcome in the [issue tracker](https://github.com/MrGodLink/RcDesign/issues).

## License

Released under the MIT License — see [LICENSE](./LICENSE).
