# RcDesign

[English](./README.md) | **Italiano**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE) [![Version](https://img.shields.io/badge/version-2.0.0-green)](#) [![Platform](https://img.shields.io/badge/platform-Browser%20%7C%20JS%20%2B%20CSS-blue)](#) [![GitHub stars](https://img.shields.io/github/stars/MrGodLink/RcDesign?style=social)](https://github.com/MrGodLink/RcDesign/stargazers) [![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)](#) [![AI Agent](https://img.shields.io/badge/AI-Agent-purple)](#)

**Un motore solo, settantasette stili di design UI, zero modifiche al markup.** Skeuomorphism, Neumorphism, Glassmorphism, Claymorphism, Brutalism, Minimalism, Maximalism, Liquid Glass, Bento Grid, Spatial UI, Aurora, Retro Pixel, Cyberpunk e Dark OLED, Swiss, Surrealism, Neo-Brutalism, Neo-Classic, Scrapbook, SketchUp, Luxury, Editorial, Y2K, Ethereal, Bohemian, Anthropomorphic, Victorian, Cybercore, Synthwave, Graffiti, Gothic, Mixed Media, Wabi-Sabi, Art Deco, Bauhaus, Memphis, Vaporwave, Steampunk, Art Nouveau, De Stijl, Material, Frutiger Aero, Dark Academia, Cottagecore, Kawaii, Pop Art e Holographic — più 30 nuovi stili tra movimenti storici, tradizioni culturali ed estetiche contemporanee — Constructivism, Futurism, Streamline Moderne, Mid-Century, Dadaism, Atompunk, Cassette Futurism, Dieselpunk, Ukiyo-e, Chinese Imperial, Islamic Geometric, Mughal, Byzantine, Celtic, Mesoamerican, Mediterranean, Solarpunk, Corporate Memphis, Glitch Art, Liminal, Grunge, Punk, Noir, Weirdcore, Old Money, Gothic Lolita, Miami Deco, Nautical, Scandi e Biophilic. Cambi l'aspetto di tutta la pagina con un solo attributo.

**[▶ Demo live](https://mrgodlink.github.io/RcDesign/)** — tutti e settantasette gli stili, da provare subito nel browser. Nessuna installazione.

---

## Panoramica

|                                       | Dove                    | Cosa cambia                                                          |
| ------------------------------------- | ------------------------ | --------------------------------------------------------------------- |
| **Motore** (`rc_design.js` + `.css`) | Qualsiasi pagina HTML    | Lo stile visivo di bottoni, card, nav, toggle, modali, toast, tab, accordion, dropdown, slider e altro, più primitive 3D/motion e adattamenti moderni alle media feature |
| **Skill** (`skills/rc-design/`)      | Claude Code e claude.ai  | Insegna a Claude quando e come usare RcDesign invece di scrivere CSS nuovo |

## Caratteristiche

- **Settantasette stili, un solo set di componenti** — bottoni, card, una nav bar, un toggle, un segmented control, chip, un tooltip, un modale, un toast, tab, un accordion, un menu dropdown, uno slider, uno skeleton loader, un campo di testo, una barra di avanzamento, un layout a bento grid e un effetto di inclinazione 3D guidato dal puntatore: tutto costruito una volta sola.
- **Un attributo per cambiare tutto** — `data-rc-style="brutalism"` su `<html>` o su qualsiasi contenitore; il markup sotto non cambia mai.
- **Profondità 3D per ogni stile** — ogni stile definisce i suoi `--rc-persp`, `--rc-tilt-max`, `--rc-3d-hover`/`--rc-3d-active` e `--rc-shadow-3d`, così gli elementi `.rc-3d`/`.rc-tilt` si sollevano, premono, si inclinano o scattano in modo coerente con l'estetica.
- **20 primitive motion & 3D (v2.0)** — oltre al tilt originale, il motore ora guida flip card, cubi 3D, pieghe origami, caroselli coverflow, libri a sfogliabile, elementi in orbita, bottoni magnetici, spotlight che segue il cursore, rotazione 3D trascinabile, parallax scroll, ripple, marquee, effetto macchina da scrivere, reveal allo scroll, flicker neon, particelle ambientali (neve / coriandoli / lucciole), bordi arcobaleno animati e sweep luminosi.
- **12 adattamenti media moderni (v2.0)** — light/dark automatico dal sistema, alto contrasto, trasparenza ridotta, forced-colors di Windows, target touch, fallback senza hover, colori wide-gamut (P3), range dinamico HDR, reduced-data, un foglio di stampa, animazioni scroll-driven native (`animation-timeline`) e hook per la View Transitions API.
- **Autonomo** — `rc_design.js` inietta il suo foglio di stile, quindi la pagina ha bisogno di un solo tag `<script>`.
- **Dark mode inclusa** — ogni stile segue l'impostazione del sistema operativo, oppure si forza con `RcDesign.setColorMode('dark' | 'light')`.
- **Accessibile di default** — `<dialog>` reale, `role`/`aria-*` su ogni controllo, navigazione da tastiera su nav bar, segmented control, tab e menu dropdown, e `prefers-reduced-motion` disattiva inclinazione/pressione/transizione/shimmer/aurora oltre alle primitive magnetic, spotlight, drag-3D e parallax.

## Requisiti

- Un browser aggiornato (Chrome, Edge, Firefox, Safari) — il motore usa `backdrop-filter`, le custom property CSS, `<dialog>` e `prefers-color-scheme`.
- Le primitive 3D/motion e le media feature v2.0 sono progressive enhancement: le animazioni scroll-driven e le View Transitions richiedono Chrome/Edge 115+; tutto il resto degrada dolcemente su browser più vecchi o sotto reduced-motion / coarse-pointer.
- Per ricostruire da sorgente o eseguire i test: Node.js 18+. Per usare la libreria su una pagina non serve nulla.

## Installazione

```
git clone https://github.com/MrGodLink/RcDesign.git
```

### 1. CDN, un solo script tag (consigliato)

```html
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign@2.0.0/rc_design.js" defer></script>
```

Fissa una versione in produzione, così un futuro push su questo repo non può cambiare una pagina già pubblicata:

> **Perché jsDelivr e non `raw.githubusercontent.com`?** GitHub serve i file raw come `text/plain` con `X-Content-Type-Options: nosniff`, che ogni browser moderno rifiuta di eseguire come `<script src>`. La CDN GitHub di jsDelivr serve il content type JavaScript corretto ed è il modo standard per caricare uno script hostato su GitHub in un browser. L'URL raw di GitHub funziona comunque per scaricare il file o importarne il sorgente, solo non come `<script src>` nel browser.

### 2. Scarica e self-host

Copia `rc_design.js` (e `rc_design.css`, solo se imposti `init({ inject:false })` e vuoi `<link>`-arlo tu) nel tuo progetto.

### 3. Plugin / skill Claude Code

Questo repository è esso stesso un plugin Claude Code: `.claude-plugin/plugin.json` punta a `skills/rc-design/SKILL.md`, che insegna a Claude quando usare RcDesign — e quale stile si adatta a quale brief — invece di scrivere CSS nuovo per uno dei settantasette look sopra.

## Utilizzo

```html
<html data-rc-style="claymorphism">
```

```js
RcDesign.styles;                     // i 77 id di stile validi
RcDesign.use('liquid-glass');        // cambia tutta la pagina a runtime
RcDesign.use('spatial-ui', panel);   // o lo restringi a un contenitore
RcDesign.setColorMode('dark');       // 'light' | 'dark' | ometti per auto
RcDesign.toast('Salvato nella libreria');
RcDesign.refresh(containerEl);       // collega markup iniettato dopo il load
```

### Stili

Tutti i settantasette stili, raggruppati per famiglia.

**Tattili e materiali** — `skeuomorphism`, `neumorphism`, `glassmorphism`, `claymorphism`, `liquid-glass`, `spatial-ui`, `bento-grid`, `material`.

**Piatti e tipografici** — `brutalism`, `minimalism`, `maximalism`, `swiss`, `editorial`, `neo-brutalism`, `luxury`, `neo-classic`.

**Dark e techno** — `aurora`, `cyberpunk`, `cybercore`, `synthwave`, `vaporwave`, `holographic`, `dark-oled`.

**Retro e giocosi** — `retro-pixel`, `y2k`, `frutiger-aero`, `memphis`, `pop-art`, `kawaii`.

**Rievocazioni storiche** — `art-deco`, `bauhaus`, `de-stijl`, `art-nouveau`, `victorian`, `gothic`, `steampunk`.

**Artigianali e testurizzati** — `scrapbook`, `sketchup`, `graffiti`, `mixed-media`, `wabi-sabi`.

**Atmosfera e umore** — `surrealism`, `ethereal`, `bohemian`, `anthropomorphic`, `dark-academia`, `cottagecore`.

**Movimenti storici (v2.0)** — `constructivism`, `futurism`, `streamline-moderne`, `mid-century`, `dadaism`, `atompunk`, `cassette-futurism`, `dieselpunk`.

| Stile               | Look                                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| `constructivism`    | Propaganda sovietica rosso/nero, type diagonale a lastra, ombre offset dure. |
| `futurism`          | Linee di velocità del Futurismo italiano, ocra su carboncino, pannelli angolari clippati. |
| `streamline-moderne`| Art Deco aerodinamico, oro cromo su pastello, scanalature orizzontali.     |
| `mid-century`       | Mustard/teal atomico, curve a boomerang, calore anni '50 alla Eames.       |
| `dadaism`           | Caos da collage, bordi tratteggiati, pannelli ruotati a caso, type ransom-note. |
| `atompunk`          | Raygun Gothic, cromo su mezzanotte, aloni a stella, type Orbitron.        |
| `cassette-futurism` | Terminale CRT ambra, scanline, monospace, UI sci-fi retrò.                |
| `dieselpunk`        | Rivetti interbellico, type stencil, oliva/ottone, bordi massicci.         |

**Culturali e regionali (v2.0)** — `ukiyo-e`, `chinese-imperial`, `islamic-geometric`, `mughal`, `byzantine`, `celtic`, `mesoamerican`, `mediterranean`.

| Stile               | Look                                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| `ukiyo-e`           | Xilografia giapponese, vermiglione su carta indaco, cornici hairline.     |
| `chinese-imperial`  | Lacca rosso & oro, trama diagonale ripetuta, calore palazzo-drago.        |
| `islamic-geometric` | Tassellatura conica ripetuta, oro su smeraldo, niente elementi figurativi. |
| `mughal`            | Oro da palazzo indiano, cornici ad arco, rosso & verde profondi.          |
| `byzantine`         | Bagliore mosaico-oro, cornici doppie cremisi & oro, porpora imperiale.    |
| `celtic`            | Griglia knotwork, verde foresta & bronzo, bordi a tondella sovrapposti.   |
| `mesoamerican`      | Motivi conici a gradini azteco/maya, ocra & giada, terracotta.            |
| `mediterranean`     | Bianco & blu di Santorini, accenti terracotta, stucco sbiancato dal sole. |

**Contemporanei e trend (v2.0)** — `solarpunk`, `corporate-memphis`, `glitch-art`, `liminal`, `grunge`, `punk`, `noir`, `weirdcore`.

| Stile               | Look                                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| `solarpunk`         | Eco-utopia, verde & oro, forme organiche arrotondate, gradienti solari.   |
| `corporate-memphis` | Illustrazione Alegria flat, figure a testa grande, pill coral/teal.       |
| `glitch-art`        | RGB-split magenta/ciano, ombre datamosh, monospace.                       |
| `liminal`           | Spazi vuoti in-between, desaturato, calma inquietante a bassa saturazione. |
| `grunge`            | Texture consumate, type Special Elite, grana overlay, terra smorzata.     |
| `punk`              | Ransom-note, rosso spilla da balia su nero, bottoni angolari clippati.    |
| `noir`              | Grayscale film-noir, strisce veneziane, alto contrasto.                   |
| `weirdcore`         | Collage nostalgico inquietante, viola/teal, aloni soft, disagio onirico.  |

**Crossover e lifestyle (v2.0)** — `old-money`, `gothic-lolita`, `miami-deco`, `nautical`, `scandi`, `biophilic`.

| Stile               | Look                                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| `old-money`         | Quiet luxury, serif Garamond, crema & navy, oro misurato.                 |
| `gothic-lolita`     | Gotico + kawaii, vino profondo & blush, cornici ad arco, serif italico.   |
| `miami-deco`        | Art Deco tropicale, neon hot pink/ciano su mezzanotte, type Poiret.       |
| `nautical`          | Navy marittimo, corda & ottone, sfondi a strisce, pulito da ancora.       |
| `scandi`            | Hygge nordico, legno chiaro, salvia smorzata, whitespace generoso.        |
| `biophilic`         | Natura integrata, verde muschio & terra, curve organiche, superfici vive. |

La descrizione estesa di ogni stile ("quale stile per quale brief") è in
[`skills/rc-design/SKILL.md`](./skills/rc-design/SKILL.md) (in inglese).
Il markup dei componenti è lo stesso per tutti; cambia solo
`data-rc-style`.

### Primitive 3D & motion (v2.0)

Oltre agli originali `.rc-3d` e `.rc-tilt`, in v2.0 arrivano venti nuove primitive. Alcune sono CSS puro; le nove che richiedono input puntatore/scroll vengono collegate automaticamente da `RcDesign.refresh()`.

| Classe             | Tipo        | Cosa fa                                                                   |
| ------------------ | ----------- | ------------------------------------------------------------------------- |
| `.rc-tilt`         | 3D puntatore| Tilt originale — ruota verso il cursore (`--rc-rx`/`--rc-ry`).           |
| `.rc-3d`           | 3D hover    | Lift originale — posa `--rc-3d-hover` su hover, `--rc-3d-active` su press. |
| `.rc-flip`         | JS + CSS    | Flip card — click / Enter / Spazio attiva `[data-flipped]` (rotateY 180°). |
| `.rc-cube`         | CSS         | Cubo a sei facce che ruota da solo (`[data-face]` per ogni lato).        |
| `.rc-fold`         | CSS         | Piegatura origami — `rotateX(-35deg)` su hover/focus.                   |
| `.rc-carousel-3d`  | JS + CSS    | Coverflow 3D — item `[data-3d-slide]` posizionati via `[data-3d-pos]`; `[data-3d-prev]`/`[data-3d-next]` e frecce li muovono. |
| `.rc-book`         | JS + CSS    | Libro a sfogliabile — click gira il prossimo `[data-page]`, Shift+click torna indietro, frecce funzionano. |
| `.rc-orbit`        | CSS         | Fino a sei figli in orbita attorno al centro (`[data-orbit-r="1..6"]`).  |
| `.rc-magnet`       | JS          | Bottone che si sposta verso il cursore (`--rc-mx-off`/`--rc-my-off`); `data-magnet` imposta la forza (default 0.3). Disattivato su touch / reduced-motion. |
| `.rc-spotlight`    | JS          | Highlight radiale che segue il cursore (`--rc-mx`/`--rc-my`). Disattivato su touch / reduced-motion. |
| `.rc-drag-3d`      | JS          | Rotazione 3D trascinabile (`--rc-drag-x`/`--rc-drag-y`), clamp ±80°, con pointer capture. Disattivato sotto reduced-motion. |
| `.rc-parallax`     | fallback JS | Parallax scroll via `--rc-py`; usa `animation-timeline: scroll()` nativa dove supportata, JS altrimenti. `data-depth="1..3"` imposta il moltiplicatore. |
| `.rc-ripple`       | JS + CSS    | Ripple stile Material dall'origine del click (`--rc-rx`/`--rc-ry`).     |
| `.rc-marquee`      | CSS         | Scroll orizzontale infinito; `data-dir="right"`, `data-speed="slow|fast"`. |
| `.rc-typewriter`   | CSS         | Reveal a macchina da scrivere con caret lampeggiante; imposta `--rc-tw-max` al numero di caratteri. |
| `.rc-reveal`       | CSS         | Reveal allo scroll via `animation-timeline: view()`; fade+lift in posizione. |
| `.rc-neon`         | CSS         | Glow neon multi-livello come text-shadow con keyframe flicker.          |
| `.rc-particles`    | CSS         | Particelle ambientali — `data-kind="snow|confetti|fireflies"`.          |
| `.rc-rainbow-border` | CSS       | Bordo a gradiente conico animato (usa `@property --rc-rb-angle`).        |
| `.rc-shine`        | CSS         | Sweep luminoso diagonale su hover/focus.                                 |

### Adattamenti media-feature (v2.0)

Dodici blocchi di progressive enhancement che reagiscono al dispositivo e alle preferenze del visitatore. Sono tutti CSS — non serve chiamata JS.

| Media query / feature               | Effetto                                                                |
| ----------------------------------- | ---------------------------------------------------------------------- |
| `prefers-color-scheme: light/dark`  | Quando `<html>` non ha `data-theme` esplicito, lo stile attivo si adatta al sistema. |
| `prefers-contrast: more`            | Rimuove il blur, porta i bordi a 2px, toglie text-shadow e filtri.     |
| `prefers-reduced-transparency: reduce` | Rimuove il blur e rimpiazza le superfici traslucide con la variante solida. |
| `forced-colors: active`             | Modalità alto contrasto di Windows: strip di shadow/gloss, bordi `CanvasText`, `Highlight` per i bottoni accent. |
| `pointer: coarse`                   | Dispositivi touch: target minimo 44×44px, disattiva `.rc-tilt`.        |
| `hover: none`                       | Disattiva transform solo-hover, spotlight e shine sweep.               |
| `color-gamut: p3`                   | OLED wide-gamut: i colori accent possono passare a `color(display-p3 …)`. |
| `dynamic-range: high`               | HDR: gli stili scuri vanno true-black, neon/amount guadagnano saturazione. |
| `prefers-reduced-data: reduce`      | Rimuove background-image e la grana SVG noise per risparmiare banda.   |
| `print`                             | Strip di blur/shadow/glow, sfondo bianco forzato, nasconde nav/toast, evita di spezzare le card tra pagine. |
| `@supports (animation-timeline: scroll())` | Abilita il parallax scroll-driven nativo (senza JS).              |
| `@supports (view-transition-name: none)`   | Hook nella View Transitions API per transizioni di pagina fluide. |

### Componenti aggiunti nella 2.0.0

```html
<!-- Tab -->
<div class="rc-tabs">
  <div role="tablist" aria-label="Sezioni">
    <button role="tab" id="t1" aria-controls="p1" aria-selected="true">Uno</button>
    <button role="tab" id="t2" aria-controls="p2" aria-selected="false">Due</button>
  </div>
  <div role="tabpanel" id="p1" aria-labelledby="t1">…</div>
  <div role="tabpanel" id="p2" aria-labelledby="t2" hidden>…</div>
</div>

<!-- Accordion (data-single = uno aperto alla volta) -->
<div class="rc-accordion" data-single>
  <details open><summary>Domanda</summary><div class="rc-accordion__body">Risposta</div></details>
</div>

<!-- Dropdown (data-align="end" allinea il menu a destra) -->
<div class="rc-dd">
  <button class="rc-btn" aria-haspopup="menu" aria-expanded="false">Azioni</button>
  <div class="rc-dd__menu" role="menu" hidden>
    <button role="menuitem" data-value="modifica">Modifica</button>
    <button role="menuitem" disabled>Archivia</button>
  </div>
</div>

<!-- Slider (data-output = id dell'elemento che mostra il valore) -->
<input type="range" class="rc-slider" min="0" max="100" value="40" data-output="vol" aria-label="Volume">

<!-- Skeleton loader (--text | --circle | --block), progress bar, campo di testo -->
<span class="rc-skeleton rc-skeleton--text" aria-hidden="true"></span>
<div class="rc-progress" role="progressbar" aria-valuenow="65" aria-valuemin="0" aria-valuemax="100" style="--rc-n:65"><i></i></div>
<input class="rc-input" type="text" placeholder="…" aria-label="…">

<!-- Posizione tooltip: data-pos="bottom" | "left" | "right" (default: sopra) -->
<span class="rc-tip" data-pos="bottom">…</span>
```

```js
document.querySelector('.rc-dd').addEventListener('rc:select', (e) => {
  console.log(e.detail.value);   // data-value della voce scelta (o il suo testo)
});
```

### Personalizzazione

| Cosa                                  | Dove                                        |
| -------------------------------------- | ---------------------------------------------- |
| Token di design per uno stile esistente | `src/rc-design.css`, il blocco `[data-rc-style="…"]` corrispondente |
| Aggiungere un settantottesimo stile    | Stesso file — aggiungi un blocco token **e un blocco 3D** (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`), poi registra l'id nell'array `STYLES` in `src/rc-design.js`. Il CSS dei componenti condivisi legge già i token. |
| Aggiungere una nuova primitive 3D/motion | `src/rc-design.css` per la classe CSS + keyframes; se serve input puntatore/scroll, aggiungi una funzione `setup*` e una riga in `refresh()` in `src/rc-design.js`. |
| Icone disponibili per `data-icon="…"`  | oggetto `ICONS` in `src/rc-design.js`        |
| Impostazioni build/offuscamento        | `build/build.mjs`                             |

## Usalo con l'AI

RcDesign dà a un assistente AI un vocabolario di design pronto, così le
pagine generate smettono di assomigliarsi tutte e non devi chiedere CSS
personalizzato ogni volta. Incolla questo prompt in Claude, ChatGPT,
Cursor o qualsiasi coding assistant e sostituisci le parti tra parentesi:

```text
Crea una pagina web responsive per [descrivi il progetto].

Usa RcDesign per TUTTI i componenti UI — non scrivere CSS custom per
bottoni, card, navigazione, toggle, modali o toast.

1. Caricalo con un solo tag in <head>:
   <script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign/rc_design.js" defer></script>
2. Imposta lo stile su <html>, es. <html data-rc-style="[style]">.
   Stili validi: skeuomorphism, neumorphism, glassmorphism, claymorphism,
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
3. Usa queste classi: rc-btn (+ rc-btn--acc, rc-btn--hi, rc-btn--block),
   rc-card, rc-nav, rc-switch, rc-seg, rc-chip, rc-tip, rc-modal,
   rc-bento / rc-bento__item (data-span="1x1|2x1|1x2|2x2"), rc-tilt, rc-3d,
   rc-tabs, rc-accordion, rc-dd, rc-slider, rc-skeleton, rc-input,
   rc-progress, e le primitive motion v2.0 rc-flip, rc-cube, rc-fold,
   rc-carousel-3d, rc-book, rc-orbit, rc-magnet, rc-spotlight, rc-drag-3d,
   rc-parallax, rc-ripple, rc-marquee, rc-typewriter, rc-reveal, rc-neon,
   rc-particles, rc-rainbow-border, rc-shine.
4. Mostra messaggi con RcDesign.toast('testo'). Cambia stile a runtime
   con RcDesign.use('style-id').
5. Riferimento: https://github.com/MrGodLink/RcDesign
```

Consiglio: chiedi la stessa pagina in più stili ("ora renderizzala come
`brutalism`") — cambia solo il valore di `data-rc-style`, il markup resta
identico.

**Claude Code / claude.ai:** questo repository è anche una skill
(`skills/rc-design/`), quindi Claude può scegliere RcDesign da solo quando
chiedi uno dei settantasette stili per nome.

## Come funziona

RcDesign è un **motore a token**, non settantasette fogli di stile
separati. Tutti i settantasette stili sono lo *stesso* CSS strutturale —
le regole per `.rc-btn`, `.rc-card`, `.rc-nav` e così via — che legge lo
stesso set di ~20 custom property (`--rc-bg`, `--rc-surf`, `--rc-ink`,
`--rc-acc`, `--rc-radius`, `--rc-shadow`, `--rc-shadow-in`, `--rc-border`,
`--rc-blur`, `--rc-gloss`, `--rc-font-d`, `--rc-font-b`, …). Uno stile non
è altro che un blocco che assegna a quelle proprietà valori diversi sotto
`[data-rc-style="name"]` — questo è tutto il trucco dietro "un motore,
settantasette stili": `brutalism` imposta un'ombra piatta e border-radius
zero, `claymorphism` un'ombra inset doppia e un raggio grande,
`liquid-glass` un blur e un raggio a pillola, e lo stesso `.rc-btn` si
renderizza come lastra dura, blob morbido o pillola smerigliata a seconda
solo del blocco attivo. Ogni stile definisce anche un piccolo blocco 3D
(`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`) così la
profondità di `.rc-3d`/`.rc-tilt` segue l'estetica.

A runtime, `rc_design.js`:

1. Inietta il suo tag `<style>` al primo uso (il CSS è incorporato nel JS
   come stringa, quindi basta un tag `<script>`).
2. Imposta `data-rc-style` su `<html>` (o sul contenitore che passi a
   `use()`), che è tutto lo switching — il cascade del browser fa il resto.
3. Scansiona il documento una volta per `.rc-nav`, `.rc-seg`,
   `.rc-switch`, `.rc-chip`, `.rc-tilt`, `.rc-tabs`, `.rc-accordion`,
   `.rc-dd`, `.rc-slider` e `[data-rc-open]`/`[data-rc-close]`, più le
   primitive v2.0 `.rc-flip`, `.rc-book`, `.rc-carousel-3d`, `.rc-magnet`,
   `.rc-spotlight`, `.rc-drag-3d`, `.rc-parallax` e `.rc-ripple`, e
   collega comportamento click/tastiera e stato ARIA su ciascuno.
   `RcDesign.refresh(root)` ripete la scansione per ciò che aggiungi dopo.
4. Gli elementi `.rc-tilt` ricevono listener `pointermove`/`pointerleave`
   che impostano `--rc-rx`/`--rc-ry` (angoli di rotazione) e
   `--rc-mx`/`--rc-my` (posizione cursore) dalla posizione del puntatore;
   il CSS li trasforma in `perspective()`/`rotateX()`/`rotateY()`. Gli
   elementi `.rc-3d` si sollevano nella posa `--rc-3d-hover` su hover/focus
   e scendono in `--rc-3d-active` alla pressione. Le primitive v2.0
   seguono lo stesso pattern: ciascuna alimenta un piccolo set di custom
   property `--rc-*` che il CSS trasforma nell'effetto visibile. Funziona
   sotto qualsiasi stile.

```
npm install
npm run build   # rigenera rc_design.js / rc_design.css da src/
npm test        # smoke test funzionale sul build rigenerato
```

## Architettura

```
RcDesign/
├── rc_design.js            Build distribuito — carica questo file come <script>.
├── rc_design.css           Build distribuito — foglio di stile standalone opzionale.
├── src/
│   ├── rc-design.js        Sorgente leggibile, mantenuto.
│   └── rc-design.css       Sorgente leggibile, mantenuto.
├── examples/
│   └── demo.html           Tutti i settantasette stili con uno switcher dal vivo, più un'area 3D/motion.
├── skills/
│   └── rc-design/
│       └── SKILL.md        Skill Claude Code: quando/usare RcDesign.
├── .claude-plugin/
│   └── plugin.json         Metadati plugin (autore, repo, posizione skill).
├── LICENSE
├── README.md
└── README.it.md
```

## Limiti

- Gli stili basati su `backdrop-filter`/blur (`glassmorphism`, `liquid-glass`,
  `spatial-ui`, `vaporwave`, `frutiger-aero`, `holographic`) cadono su una
  superficie solida dove il browser non lo supporta — la pagina funziona
  comunque, senza l'effetto smerigliato.
- L'inclinazione al puntatore reagisce solo a `pointerType: "mouse"`; è
  volutamente inerte al touch e disattivata sotto
  `prefers-reduced-motion`. Lo stesso vale per le primitive v2.0
  `.rc-magnet`, `.rc-spotlight` e `.rc-drag-3d`.
- `.rc-reveal` e il path `.rc-parallax` senza JS usano `animation-timeline`,
  attualmente solo Chrome/Edge 115+. Sugli altri browser il parallax ricade
  sul driver JS, e i reveal andrebbero combinati con una classe `.is-visible`
  o con il fallback JS nel tuo codice se ti serve parità cross-browser.
- `.rc-rainbow-border` si basa su `@property --rc-rb-angle`, solo
  Chromium-based; su Firefox/Safari il bordo renderizza come gradiente
  conico statico senza rotazione.
- Stili sempre scuri — `aurora`, `cyberpunk`, `cybercore`, `synthwave`,
  `vaporwave`, `holographic`, `dark-oled`, `dark-academia`,
  `cassette-futurism`, `noir` — ignorano `setColorMode('light')`.
- Gli override a livello componente di `brutalism`, `retro-pixel`,
  `cyberpunk` e degli stili con tracking maiuscolo si applicano a ogni
  discendente dell'elemento che porta quello stile. Se restringi più stili
  in una pagina, mettili su contenitori separati e tieni `<html>` su uno
  stile senza tali override.
- I toast sono appesi a `<body>`, quindi seguono lo stile a livello pagina
  (`<html>`), non il contenitore di scope; i modali vivono nel tuo markup
  e seguono il loro contenitore.
- Nel build distribuito le custom property `--rc-*` sono rinominate
  (tranne `--rc-n`, input pubblico di `.rc-progress`) — personalizza i
  token in `src/`, non sul file buildato.
- I `rc_design.js`/`.css` distribuiti sono output di build, non da
  modificare a mano — edita `src/` ed esegui `npm run build`.
- Non testato estensivamente su ogni combinazione browser/OS: feedback e
  issue sono benvenuti.

## Privacy e uso responsabile

- RcDesign non fa richieste di rete proprie oltre al caricamento dello
  script/foglio: niente analytics, niente tracking, niente chiamate a casa.
- È un progetto indipendente, non affiliato o sponsorizzato da Anthropic,
  Apple o da alcun movimento di design che nomina stilisticamente.

## Changelog

### 2.0.0

- **30 nuovi stili** in quattro nuove famiglie:
  - *Movimenti storici:* `constructivism`, `futurism`, `streamline-moderne`, `mid-century`, `dadaism`, `atompunk`, `cassette-futurism`, `dieselpunk`.
  - *Culturali e regionali:* `ukiyo-e`, `chinese-imperial`, `islamic-geometric`, `mughal`, `byzantine`, `celtic`, `mesoamerican`, `mediterranean`.
  - *Contemporanei e trend:* `solarpunk`, `corporate-memphis`, `glitch-art`, `liminal`, `grunge`, `punk`, `noir`, `weirdcore`.
  - *Crossover e lifestyle:* `old-money`, `gothic-lolita`, `miami-deco`, `nautical`, `scandi`, `biophilic`.
- **20 nuove primitive 3D/motion:** `rc-flip`, `rc-cube`, `rc-fold`, `rc-carousel-3d`, `rc-book`, `rc-orbit`, `rc-magnet`, `rc-spotlight`, `rc-drag-3d`, `rc-parallax`, `rc-ripple`, `rc-marquee`, `rc-typewriter`, `rc-reveal`, `rc-neon`, `rc-particles`, `rc-rainbow-border`, `rc-shine` — più 13 nuovi `@keyframes` (`rc-cube-spin`, `rc-orbit-spin`, `rc-glitch`, `rc-marquee`, `rc-typewriter`, `rc-blink-caret`, `rc-reveal`, `rc-neon-flicker`, `rc-particles-fall`, `rc-particles-float`, `rc-rainbow-spin`, `rc-shine-sweep`, `rc-ripple-expand`).
- **12 nuovi adattamenti media-feature:** `prefers-color-scheme`, `prefers-contrast`, `prefers-reduced-transparency`, `forced-colors`, `pointer: coarse`, `hover: none`, `color-gamut: p3`, `dynamic-range: high`, `prefers-reduced-data`, `print`, `@supports (animation-timeline: scroll())`, `@supports (view-transition-name: none)`.
- Il registro `STYLES` in `src/rc-design.js` è esteso a tutti i 77 id; `setupTilt` ora alimenta anche `--rc-mx`/`--rc-my`; nove nuove funzioni `setup*` (`setupFlip`, `setupBook`, `setupCarousel3d`, `setupMagnet`, `setupSpotlight`, `setupDrag3d`, `setupParallax`, `setupRipple`) collegate in `refresh()`; helper condivisi `reducedMotion()`/`coarsePointer()`. `VERSION` portata a `2.0.0`.
- Il sorgente CSS è stato ripulito da tutti i commenti inline tranne l'intestazione iniziale.

### 1.4.0

- **14 nuovi stili:** `art-deco`, `bauhaus`, `memphis`, `vaporwave`,
  `steampunk`, `art-nouveau`, `de-stijl`, `material`, `frutiger-aero`,
  `dark-academia`, `cottagecore`, `kawaii`, `pop-art`, `holographic`.
- Ogni nuovo stile include un blocco token completo, un blocco 3D abbinato
  (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-3d-active`/`--rc-shadow-3d`),
  un override dark-mode dove serve e adjustment per-style dei componenti.
- **Fix:** il token `--rc-noise` (grana carta, referenziato da `scrapbook`,
  `victorian`, `graffiti`, `mixed-media`, `wabi-sabi`, `gothic` e dal nuovo
  `dark-academia`) era referenziato ma mai definito — ora è fornito nei
  globals `:root`, così quegli stili renderizzano la grana prevista.
- Il registro `STYLES` in `src/rc-design.js` è esteso a tutti i 47 id (così
  `use()`/`init()` accettano ogni stile); `VERSION` portata a `1.4.0`.

### 1.3.0

- **19 nuovi stili:** `swiss`, `surrealism`, `neo-brutalism`, `neo-classic`,
  `scrapbook`, `sketchup`, `luxury`, `editorial`, `y2k`, `ethereal`,
  `bohemian`, `anthropomorphic`, `victorian`, `cybercore`, `synthwave`,
  `graffiti`, `gothic`, `mixed-media`, `wabi-sabi`.
- Blocchi 3D per-style e adjustment per-style dei componenti (sfondi,
  tipo, `::before`/`::after` decorativi, animazioni ambientali) per ogni
  stile.
- Sfondi a livello pagina per `synthwave` (pavimento neon prospettico),
  `cybercore` (scanline) e i temi sempre scuri.

### 1.2.0

- **4 nuovi stili:** `aurora`, `retro-pixel`, `cyberpunk`, `dark-oled`.
- **Nuovi componenti:** tab, accordion, dropdown (emette `rc:select`),
  slider, skeleton loader, campo di testo e barra di avanzamento;
  posizionamento tooltip tramite `data-pos`.
- Nuovo token `--rc-bg-img` (immagine di sfondo pagina/contenitore, usato
  da `aurora` e `cyberpunk`).

### 1.1.0 e precedenti

Vedi la [cronologia commit](https://github.com/MrGodLink/RcDesign/commits/main).

## Crediti

Creato da **Raffaele Catapano** — [github.com/MrGodLink](https://github.com/MrGodLink)

Se riutilizzi, modifichi o redistribuisci questo progetto, mantieni
l'avviso di copyright e cita l'autore originale, come richiesto dalla
licenza MIT.

Bug e idee sono benvenuti nell'
[issue tracker](https://github.com/MrGodLink/RcDesign/issues).

## Licenza

Rilasciato sotto licenza MIT — vedi [LICENSE](./LICENSE).
