# sekas.org Sinus Scroller

A vibecoded, classic-demoscene smoothscrolling sinus scroller with bouncing
copperbars. One self-contained `index.html` + a font sprite sheet
(`intro.font.png`). No build step, no server — double-click `index.html`.

## Files

```
index.html       single-file page (HTML + CSS + JS)
intro.font.png   font sprite sheet (sliced internally — do not rename)
```

All paths are relative, so the folder can be dropped into any directory or
served from any URL prefix without edits.

## Running it

- **Locally:** open `index.html` directly in a modern browser. `file://` works.
- **Hosted:** drop the folder anywhere a webserver can reach it.

## Editing the configuration

Everything is in one `CONFIG` block at the top of the `<script>` tag inside
`index.html`. There is no UI — change values and reload.

### Global

| key          | type    | meaning |
|--------------|---------|---------|
| `showStars`  | bool    | dim animated starfield in the background |
| `scanlines`  | bool    | subtle horizontal CRT overlay |
| `fontImage`  | string  | relative path to the font sheet |
| `palettes`   | object  | named color stops for raster bars (see below) |
| `scrollers`  | array   | one entry per independent scroller band |

### Bar palettes

Each palette is an array of CSS colors that becomes a vertical gradient inside
a raster bar. The defaults give five blue / violet / cyan ramps tuned to the
font. Add your own by name:

```js
palettes: {
  ember: ['#3a0a00', '#ff6a1f', '#fff0c0', '#ff6a1f', '#3a0a00'],
  ...
}
```

Then reference it from a scroller's `bars.palettes: ['ember', ...]`.

### Per-scroller parameters

Every key below lives inside a single entry of `CONFIG.scrollers[]`. Each
scroller is fully independent — its own text, sine wave, hue cycle, and bars.

#### Text

| key         | meaning |
|-------------|---------|
| `text`      | the scrolling string. Trailing spaces give a gap before it loops |
| `speed`     | px/second; positive = right→left |
| `charSpace` | extra px between glyphs (negative tightens) |
| `scale`     | 1.0 = native sprite size, 0.5 = half size |

#### Main sinus (vertical swing as the text moves horizontally)

| key          | meaning |
|--------------|---------|
| `centerYPct` | vertical center of the wave, % of viewport height (0 = top) |
| `amplitude`  | px the text rises/falls above and below center |
| `wavelength` | px per full sine cycle (smaller = tighter wiggles) |
| `waveDrift`  | px/sec — animates the wave shape sideways (0 = static shape) |
| `tiltToWave` | rotate each glyph to follow the wave's tangent |
| `tiltAmount` | 0 = flat, 1 = true tangent, >1 exaggerates the lean |

#### Vertical sinus (horizontal wobble — combine with main wave for figure-8 paths)

```js
vSinus: { enabled: true, amplitude: 18, wavelength: 520, drift: 0 }
```

| key          | meaning |
|--------------|---------|
| `enabled`    | turn the second axis on/off |
| `amplitude`  | px of horizontal wobble |
| `wavelength` | px per cycle of the wobble |
| `drift`      | px/sec — animates the wobble pattern over time |

#### Hue cycle

```js
hue: { enabled: true, speed: 40, saturation: 1.0, brightness: 1.0 }
```

Applied **once per scroller per frame** (not per glyph) — so all visible
glyphs share the current hue at any instant, but the whole band cycles
through the spectrum over time. This trade-off is deliberate; per-glyph
hue calls were the single biggest perf killer (see below).

| key          | meaning |
|--------------|---------|
| `enabled`    | turn the cycle on/off |
| `speed`      | degrees of hue rotation per second |
| `saturation` | 1.0 = unchanged, >1 boosts color, 0 = grayscale |
| `brightness` | 1.0 = unchanged, >1 brightens, <1 dims |

#### Raster bars

```js
bars: {
  count:        3,
  height:       55,
  bounce:       28,
  speed:        50,
  layer:        'behind',
  avoid:        false,
  avoidPush:    80,
  palettes:     ['blue', 'azure', 'cyan'],
  shimmer:      true,
  shimmerSpeed: 0.6,
}
```

| key            | meaning |
|----------------|---------|
| `count`        | number of bars (0 = none) |
| `height`       | px tall per bar |
| `bounce`       | px the bar group oscillates vertically |
| `speed`        | bounce speed (higher = faster) |
| `layer`        | `'behind'` text or `'front'` of text |
| `avoid`        | when true, glyphs curve away from nearby bars |
| `avoidPush`    | px push strength when `avoid` is on |
| `palettes`     | array of palette names (cycled across bars) |
| `shimmer`      | animate gradient stops scrolling vertically inside each bar |
| `shimmerSpeed` | shimmer cycles per second |

## Adding a second (or third) scroller

Just add another entry to `CONFIG.scrollers`. Everything is independent:

```js
scrollers: [
  { /* upper band — see existing entry */ },

  {
    text:        "SECOND BAND, DIFFERENT MOOD...  *  ",
    speed:       110,
    charSpace:   3,
    scale:       0.5,

    centerYPct:  72,
    amplitude:   45,
    wavelength:  280,
    waveDrift:   60,
    tiltToWave:  true,
    tiltAmount:  1.2,

    vSinus: { enabled: true, amplitude: 30, wavelength: 700, drift: 30 },
    hue:    { enabled: true, speed: 90, saturation: 1.2, brightness: 1.0 },

    bars: {
      count: 2, height: 80, bounce: 50, speed: 80,
      layer: 'behind', avoid: true, avoidPush: 60,
      palettes: ['violet', 'magenta'],
      shimmer: true, shimmerSpeed: 1.2,
    },
  },
],
```

A pre-written second scroller is already commented out in `index.html` —
remove the surrounding `/* ... */` to enable it.

Bands are painted in array order, so later entries draw on top of earlier
ones if their wave paths cross.

## Performance notes

The single biggest cost in canvas 2D is mutating `ctx.filter` — each change
forces the browser to rebuild a filter pipeline. This file:

- sets `ctx.filter` **once per scroller per frame** when `hue.enabled` is on
  (not once per glyph). Cheap.
- avoids `getImageData` / `toDataURL` (would taint canvas under `file://`).
- pre-tiles raster bar gradients so shimmer is one `fillRect` per bar.

If you ever do hit a perf wall, in order of impact:

1. lower `scale` or shorten `text`
2. set `hue.enabled: false`
3. set `shimmer: false`
4. drop a scroller from `scrollers[]`

The scanline overlay and starfield are negligible.

## Adding new glyphs / changing the font

The sprite map is a hand-built table at the top of the IIFE:

```js
const ROWS = [
  { y, h, starts: [...], widths: [...], chars: [...] },
  ...
];
```

Each row holds glyphs sharing one baseline. To add a character, add it to the
`chars` array of the appropriate row and insert its source `start` and `width`
in pixels (measured inside `intro.font.png`). To swap the font sheet entirely,
replace `intro.font.png` and rewrite `ROWS` to match your sheet's layout.

Unknown characters (anything not in the table, including lowercase) render
as a blank space `SPACE_W` wide.
