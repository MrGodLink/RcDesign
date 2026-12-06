# RcDesign

[English](./README.md) | **Italiano**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE) [![Version](https://img.shields.io/badge/version-1.4.0-green)](#) [![Platform](https://img.shields.io/badge/platform-Browser%20%7C%20JS%20%2B%20CSS-blue)](#) [![GitHub stars](https://img.shields.io/github/stars/MrGodLink/RcDesign?style=social)](https://github.com/MrGodLink/RcDesign/stargazers) [![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)](#) [![AI Agent](https://img.shields.io/badge/AI-Agent-purple)](#)

**Un motore solo, quarantasette stili di design UI, zero modifiche al markup.** Skeuomorphism, Neumorphism, Glassmorphism, Claymorphism, Brutalism, Minimalism, Maximalism, Liquid Glass, Bento Grid, Spatial UI, Aurora, Retro Pixel, Cyberpunk e Dark OLED, Swiss, Surrealism, Neo-Brutalism, Neo-Classic, Scrapbook, SketchUp, Luxury, Editorial, Y2K, Ethereal, Bohemian, Anthropomorphic, Victorian, Cybercore, Synthwave, Graffiti, Gothic, Mixed Media, Wabi-Sabi, Art Deco, Bauhaus, Memphis, Vaporwave, Steampunk, Art Nouveau, De Stijl, Material, Frutiger Aero, Dark Academia, Cottagecore, Kawaii, Pop Art e Holographic — cambi l'aspetto di tutta la pagina con un solo attributo.

**[▶ Demo live](https://mrgodlink.github.io/RcDesign/)** — tutti e quarantasette gli stili, da provare subito nel browser. Nessuna installazione.

---

## Panoramica

|                                       | Dove                    | Cosa cambia                                                          |
| ------------------------------------- | ------------------------ | --------------------------------------------------------------------- |
| **Motore** (`rc_design.js` + `.css`) | Qualsiasi pagina HTML    | Lo stile visivo di bottoni, card, nav, toggle, modali, toast, tab, accordion, dropdown, slider e altro  |
| **Skill** (`skills/rc-design/`)      | Claude Code e claude.ai  | Insegna a Claude quando e come usare RcDesign invece di scrivere CSS nuovo |

## Caratteristiche

- **Quarantasette stili, un solo set di componenti** — bottoni, card, una nav bar, un toggle, un segmented control, chip, un tooltip, un modale, un toast, tab, un accordion, un menu dropdown, uno slider, uno skeleton loader, un campo di testo, una barra di avanzamento, un layout a bento grid e un effetto di inclinazione 3D guidato dal puntatore: tutto costruito una volta sola.
- **Un attributo per cambiare tutto** — `data-rc-style="brutalism"` su
  `<html>` o su qualsiasi contenitore; il markup sotto non cambia mai.
- **Profondità 3D per ogni stile** — ogni stile definisce i suoi
  `--rc-persp`, `--rc-tilt-max`, `--rc-3d-hover`/`--rc-3d-active` e
  `--rc-shadow-3d`, così gli elementi `.rc-3d`/`.rc-tilt` si sollevano,
  premono, si inclinano o scattano in modo coerente con l'estetica.
- **Autonomo** — `rc_design.js` inietta il suo foglio di stile, quindi la
  pagina ha bisogno di un solo tag `<script>`.
- **Dark mode inclusa** — ogni stile segue l'impostazione del sistema
  operativo, oppure si forza con `RcDesign.setColorMode('dark' | 'light')`.
- **Accessibile di default** — `<dialog>` reale, `role`/`aria-*` su ogni
  controllo, navigazione da tastiera su nav bar, segmented control, tab e
  menu dropdown, e `prefers-reduced-motion` disattiva inclinazione/pressione/transizione/shimmer/aurora.

## Requisiti

- Un browser aggiornato (Chrome, Edge, Firefox, Safari) — il motore usa
  `backdrop-filter`, le custom property CSS, `<dialog>` e
  `prefers-color-scheme`.
- Per ricostruire dai sorgenti o eseguire il test: Node.js 18+. Per usare
  la libreria in una pagina non serve nulla.

## Installazione

```
git clone https://github.com/MrGodLink/RcDesign.git
```

### 1. CDN, un solo script tag (consigliato)

```html
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign/rc_design.js" defer></script>
```

Fissa una versione in produzione, così un futuro push su questo repo non
può cambiare una pagina già pubblicata:

```html
<script src="https://cdn.jsdelivr.net/gh/MrGodLink/RcDesign@1.4.0/rc_design.js" defer></script>
```

> **Perché jsDelivr e non `raw.githubusercontent.com`?** GitHub serve i
> file raw come `text/plain` con `X-Content-Type-Options: nosniff`, che
> ogni browser moderno rifiuta di eseguire come `<script src>`. La CDN
> GitHub di jsDelivr serve il content type JavaScript corretto ed è il
> modo standard per caricare uno script hostato su GitHub in un browser.
> L'URL raw di GitHub funziona comunque per scaricare il file o
> importarne il sorgente, solo non come `<script src>` nel browser.

### 2. Scarica e self-host

Copia `rc_design.js` (e `rc_design.css`, solo se imposti
`init({ inject:false })` e vuoi `<link>`-arlo tu) nel tuo progetto.

### 3. Plugin / skill Claude Code

Questo repository è esso stesso un plugin Claude Code:
`.claude-plugin/plugin.json` punta a `skills/rc-design/SKILL.md`, che
insegna a Claude quando usare RcDesign — e quale stile si adatta a quale
brief — invece di scrivere CSS nuovo per uno dei quarantasette look sopra.

## Utilizzo

```html
<html data-rc-style="claymorphism">
```

```js
RcDesign.styles;                     // i 47 id di stile validi
RcDesign.use('liquid-glass');        // cambia tutta la pagina a runtime
RcDesign.use('spatial-ui', panel);   // o lo restringi a un contenitore
RcDesign.setColorMode('dark');       // 'light' | 'dark' | ometti per auto
RcDesign.toast('Salvato nella libreria');
RcDesign.refresh(containerEl);       // collega markup iniettato dopo il load
```

### Stili

Tutti i quarantasette stili, raggruppati per famiglia.

**Tattili e materiali** — `skeuomorphism`, `neumorphism`, `glassmorphism`, `claymorphism`, `liquid-glass`, `spatial-ui`, `bento-grid`, `material`.

**Piatti e tipografici** — `brutalism`, `minimalism`, `maximalism`, `swiss`, `editorial`, `neo-brutalism`, `luxury`, `neo-classic`.

**Dark e techno** — `aurora`, `cyberpunk`, `cybercore`, `synthwave`, `vaporwave`, `holographic`, `dark-oled`.

**Retro e giocosi** — `retro-pixel`, `y2k`, `frutiger-aero`, `memphis`, `pop-art`, `kawaii`.

**Rievocazioni storiche** — `art-deco`, `bauhaus`, `de-stijl`, `art-nouveau`, `victorian`, `gothic`, `steampunk`.

**Artigianali e testurizzati** — `scrapbook`, `sketchup`, `graffiti`, `mixed-media`, `wabi-sabi`.

**Atmosfera e umore** — `surrealism`, `ethereal`, `bohemian`, `anthropomorphic`, `dark-academia`, `cottagecore`.

La descrizione estesa di ogni stile ("quale stile per quale brief") è in
[`skills/rc-design/SKILL.md`](./skills/rc-design/SKILL.md) (in inglese).
Il markup dei componenti è lo stesso per tutti; cambia solo
`data-rc-style`.

### Componenti aggiunti nella 1.2.0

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
| Aggiungere un quarantottesimo stile    | Stesso file — aggiungi un blocco token **e un blocco 3D** (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`), poi registra l'id nell'array `STYLES` in `src/rc-design.js`. Il CSS dei componenti condivisi legge già i token. |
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
   dark-academia, cottagecore, kawaii, pop-art, holographic.
3. Usa queste classi: rc-btn (+ rc-btn--acc, rc-btn--hi, rc-btn--block),
   rc-card, rc-nav, rc-switch, rc-seg, rc-chip, rc-tip, rc-modal,
   rc-bento / rc-bento__item (data-span="1x1|2x1|1x2|2x2"), rc-tilt, rc-3d,
   rc-tabs, rc-accordion, rc-dd, rc-slider, rc-skeleton, rc-input,
   rc-progress.
4. Mostra messaggi con RcDesign.toast('testo'). Cambia stile a runtime
   con RcDesign.use('style-id').
5. Riferimento: https://github.com/MrGodLink/RcDesign
```

Consiglio: chiedi la stessa pagina in più stili ("ora renderizzala come
`brutalism`") — cambia solo il valore di `data-rc-style`, il markup resta
identico.

**Claude Code / claude.ai:** questo repository è anche una skill
(`skills/rc-design/`), quindi Claude può scegliere RcDesign da solo quando
chiedi uno dei quarantasette stili per nome.

## Come funziona

RcDesign è un **motore a token**, non quarantasette fogli di stile
separati. Tutti e quarantasette gli stili sono lo *stesso* CSS strutturale — le regole per `.rc-btn`, `.rc-card`, `.rc-nav` e così via — che
legge lo stesso set di ~20 custom property (`--rc-bg`, `--rc-surf`,
`--rc-ink`, `--rc-acc`, `--rc-radius`, `--rc-shadow`, `--rc-shadow-in`,
`--rc-border`, `--rc-blur`, `--rc-gloss`, `--rc-font-d`, `--rc-font-b`,
…). Uno stile non è altro che un blocco che assegna a quelle proprietà
valori diversi sotto `[data-rc-style="name"]` — questo è tutto il
trucco dietro "un motore, quarantasette stili": `brutalism` imposta
un'ombra piatta e border-radius zero, `claymorphism` un'ombra inset
doppia e un raggio grande, `liquid-glass` un blur e un raggio a pillola,
e lo stesso `.rc-btn` si renderizza come lastra dura, blob morbido o
pillola smerigliata a seconda solo del blocco attivo. Ogni stile definisce
anche un piccolo blocco 3D (`--rc-persp`/`--rc-tilt-max`/`--rc-3d-hover`/`--rc-shadow-3d`) così la profondità di `.rc-3d`/`.rc-tilt` segue l'estetica.

A runtime, `rc_design.js`:

1. Inietta il suo tag `<style>` al primo uso (il CSS è incorporato nel JS
   come stringa, quindi basta un tag `<script>`).
2. Imposta `data-rc-style` su `<html>` (o sul contenitore che passi a
   `use()`), che è tutto lo switching — il cascade del browser fa il resto.
3. Scansiona il documento una volta per `.rc-nav`, `.rc-seg`,
   `.rc-switch`, `.rc-chip`, `.rc-tilt`, `.rc-tabs`, `.rc-accordion`,
   `.rc-dd`, `.rc-slider` e `[data-rc-open]`/`[data-rc-close]`, e collega
   comportamento click/tastiera e stato ARIA su ciascuno — il marker
   dell'item attivo nella nav è un piccolo elemento helper la cui
   posizione è guidata da una custom property `--rc-i` impostata al click
   o alla pressione di una freccia. `RcDesign.refresh(root)` ripete la
   scansione per ciò che aggiungi dopo.
4. Gli elementi `.rc-tilt` ricevono listener `pointermove`/`pointerleave`
   che impostano `--rc-rx`/`--rc-ry` (angoli di rotazione) dalla posizione
   del puntatore; il CSS li trasforma in `perspective()`/`rotateX()`/`rotateY()`. Gli elementi `.rc-3d` si sollevano nella posa
   `--rc-3d-hover` su hover/focus e scendono in `--rc-3d-active` alla
   pressione. Funziona sotto qualsiasi stile.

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
│   └── demo.html           Tutti e quarantasette gli stili con uno switcher dal vivo.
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

- Gli stili basati su `backdrop-filter`/blur (`glassmorphism`,
  `liquid-glass`, `spatial-ui`, `vaporwave`, `frutiger-aero`,
  `holographic`) cadono su una superficie solida dove il browser non lo
  supporta — la pagina funziona comunque, senza l'effetto smerigliato.
- L'inclinazione al puntatore reagisce solo a `pointerType: "mouse"`; è
  volutamente inerte al touch e disattivata sotto
  `prefers-reduced-motion`.
- Stili sempre scuri — `aurora`, `cyberpunk`, `cybercore`, `synthwave`,
  `vaporwave`, `holographic`, `dark-oled`, `dark-academia` — ignorano
  `setColorMode('light')`.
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
