# Phosphene — Reconstruction Spec

A document for rebuilding Phosphene from scratch. Written so another model (Gemini or otherwise) can produce a faithful instrument, not a vague “shader toy with stickers.”

**Reference implementation:** this repository, branch `cursor/phosphene-paper-fx-dc22` (PR stack through occupancy Field, Still travel, white paper, and occupancy-safe paper combos). When this spec and the source disagree, **the source wins**. Copy algorithms, silhouette paths, combo recipes, and GLSL from the files named below. Do not reinvent occupancy, kits, or randomizer stacks from memory.

---

## 0. How to use this

Read in this order:

1. This file (intent, constraints, architecture, occupancy contract).
2. `src/engine/agentField.ts` — occupancy Field math. Copy it.
3. `src/engine/heraldry.ts` — stamp drawing, kits, paint. Copy silhouettes; do not redraw from photos.
4. `src/core/effectCombos.ts` + `src/effects/paper.ts` — what Rand all is allowed to do.
5. `src/core/types.ts`, `src/core/defaults.ts`, `src/ui/app.ts`.
6. `tests/core.test.ts` — executable spec. A rebuild that fails these tests is not Phosphene.

Then implement in the order in §18. Do not start with kaleidoscopes, particle systems, or a 3D scene graph.

**Stack to match:** Vite + TypeScript + WebGL2. No Three.js. No React required (the reference UI is a string-built instrument chrome). Electron is optional. Node ≥ 20.

---

## 1. What Phosphene is

Phosphene is a **personal visual instrument** — a digital darkroom for looping collage clips, not a video editor and not a generative-art playground.

The picture is a **sheet of die-cut stickers** on flat paper. One clip locks **one move**. The move the instrument is built around is **Field**: a dense occupancy pattern of kit icons that **holds a silhouette, then eases into the next**, while icons **blink in place**. The sheet does not DVD-bounce unless the user opts into Bounce. It does not wrap unless the user opts into Wrap. Music **punches glow / squash / scale**, never the path.

Griffin’s north star, in one sentence:

> A phone sticker sequencer with heraldic energy — hypnotic, readable, looping, two-ink, occupancy that breathes.

If a rebuild looks like: drifting particles, a kaleidoscope tunnel, VHS smash, a dancing idol, photographic collage, or floral paper texture — it failed, even if the code is clever.

### What it is not

- Premiere / After Effects / Photoshop.
- TouchDesigner / hydra / shadertoy-as-the-product.
- A character animator (Idol exists as a hidden leftover; it is **not** in Rand all and must not become the face of the app).
- A tape machine / Sato homage (those rooms were removed).
- A 4:5 “phone overlay” box in the middle of the stage (tried, hated, removed).

---

## 2. Aesthetic constitution

These are product laws, not suggestions.

### 2.1 Sticker, not illustration

Each icon is a **vector silhouette** filled with 1–2 flat inks, optional simple interior pattern (half, hoop, stripe), then a darker outline. Rasterized once to a 256×256 canvas stamp and blit with `drawImage`.

- No photographic textures on the stamps.
- No paper grain baked into the collage canvas (Emulsion is an **effect** on top, optional).
- No drop-shadow libraries, no 3D bevels as the default look. **Relief** is an opt-in shader that lifts stickers slightly.
- Icons are kit-specific (sailor = fish/anchor/boat/swallow/helm). Do not copy commercial sticker packs or the user’s reference videos’ exact artwork. Recreate the **behavior**, not the brand.

### 2.2 Occupancy, not particles

Field stamps occupy a **signed-distance silhouette** sampled on a lattice. A look (sheet, C-void, frame, giants, glyph) **holds**, then occupancy **eases** to the next look with a quintic smootherstep. There are **no hard cuts** inside a clip. Positions on Still travel do not crawl.

If stamps independently wander like boids, you built Matter, not Field.

### 2.3 Two-ink poster (Hypnotic)

Default look:

- Flat paper fill (`colorA`). White paper is `#ffffff` and must stay true white (no wash gradient on top).
- Two inks: paper + kit ink. Bold 5-glyph pool per kit (`KIT_BOLD`).
- Occupancy hold is long (`hold ≈ 0.7`). Icons **blink** (`blink = 1`) rather than smear.
- Ground does **not** drift a radial pack-wash. That is Classic.

Classic is the previous washed, full-glyph Field. Keep it as a toggle. Do not make it the default.

### 2.4 One loop, no edit

`BASE_LOOP = 6` seconds at Tempo 1, divided by `fieldEvolve`. With a soundtrack, snap the loop to whole bars so it lands on the downbeat. The pattern is a pure function of loop phase `u ∈ [0,1)`. Export loops as-is. Optional close-loop fade is a checkbox, off by default.

### 2.5 Beat is makeup, not choreography

On Field, if `beat > 0.02`:

```
glow  += beat * 0.38
squash *= (1 - beat * 0.045)
px    *= (1 + beat * 0.07)
```

Never modulate `x`, `y`, `rot`, travel, wrap, or loop speed from the beat. Never put punch on z-depth or spin.

### 2.6 Readable over spectacular

A look that destroys occupancy (kaleido, warp, smear, cathode, solarize, slitscan) can exist in the **add-effect menu**. **Rand all must never plant them.** The test of a random generation: can you still name the kit icons?

### 2.7 Chrome

Dark instrument, not a website.

- Background `#070709`, panels `#101116`, ink `#ddd6c8`.
- Acid `#d6ff3d`, hot `#ff2f86`, cyan `#3ee0ff`.
- 1px radius, monospace UI, letter-spaced brand **PHOSPHENE**.
- Stage has a faint scan overlay. No glossy glass UI, no emoji, no Tailwind-marketing layout.

See `src/styles/app.css`.

---

## 3. Non-negotiables (do not rebuild)

These were tried and rejected, or explicitly forbidden. A “from scratch” version that reintroduces them is wrong.

| Forbidden | Why |
|-----------|-----|
| Buddy, Idol Kind/Hold, Sato rooms, tape/channel UI | Removed. Phosphene is collage, not a tape machine. |
| Dancer / Idol in Rand all | Hidden leftover. Manual only if at all. Retired from saved projects (`RETIRED_EFFECTS`). |
| Occupancy Cross / Invert / Crawl / Weight | PR #9. User: previous version was better. |
| Spray / Cluster / Spin / Float Field patterns | PR #11. User reverted; occupancy Snake/Stripe/Arch + geometric 6 is the set. |
| 4:5 overlay box in the stage | Hated. 4:5 remains an **export aspect chip only**. |
| Hard cuts inside a Field clip | One animation keeps looping. |
| Beat modulating wrap/speed/path | Punch is glow/squash/px only. |
| Paper textures on the collage canvas | Stickers on flat paper. |
| Copying reference-video icons | Original kit silhouettes in `heraldry.ts`. |
| Lagrangian particle rewrite of Field | Field is Eulerian occupancy + lattice. |
| Custom user stamp drop as v1 | Out of scope. |
| Held-look sequencer as a first-class timeline | Occupancy hold **is** the sequencer. |
| Full die-cut physics | Sticker *look*, not a physics engine. |
| Clap move | Do not add. |
| Changing the portable zip URL scheme | `Phosphene-v2.zip` on the branch; download via GitHub raw. |
| Putting Field into `GENERATOR_GLSL` | Field is Canvas2D stamps uploaded to WebGL. Keep `BOOT_GENERATOR_GLSL` tiny. |

Keep (do not delete): Rush / Tunnel / Fly family, Matter (Spring/Flow/Boids/Poles), music moves. They live on **Club** desk. Poster desk hides them. Field sits above Matter in the rail.

---

## 4. The default clip (ship this)

`createDefaultProject()` in `src/core/defaults.ts`:

| Field | Value |
|-------|--------|
| Generator | `heraldry` |
| Move | `field` |
| Kit | `sailor` |
| Pattern | `snake` |
| Look | `hypnotic` |
| Two-ink | `true` |
| Travel | `still` |
| Field evolve | `0.75` |
| Density | `1.5` |
| Perturb | `0.08` |
| Warp | `0.85` |
| Contrast | `1.55` |
| Min/max scale | `0.7` / `2.2` |
| Strength | `1.15` |
| Motion | `0.2` |
| Curl | `0.2` |
| Trance | `1` |
| Sparsity | `0.85` |
| Layer effects | **none** |
| Seed | `256` |
| Duration | `8s` |
| Quality | `preview` |
| Export | `1280×720`, 30 fps, 4s clip preset |
| Desk (UI only) | `poster` |
| Include effects in rand | `true` |
| Include critters / idol | `false` |

On boot the user should see: packed sailor glyphs (fish, anchor, boat, swallow, helm) occupying a snake-like silhouette on **flat pack-colored paper** (not white unless they click White), icons holding then blinking, sheet planted. No DVD bounce. No effect stack. No dancer.

White paper is **opt-in** (`WHITE_PAPER = "#ffffff"` next to wash chips). Wash chips restore pack color.

---

## 5. Architecture

```
sources (image | video | generator/heraldry)
    → layer transform
    → effect stack (ping-pong FBOs, optional temporal history)
    → layer feedback
    → composite (blend modes)
    → global feedback ring
    → preview blit  or  export capture
```

UI never draws pixels. It mutates a JSON `Project`. The renderer evaluates keyframes at `playback.time` (seconds) and draws.

```
src/
  core/        types, store, RNG, defaults, randomize, combos, project JSON, cut-edit, export sizes
  engine/      WebGL2, compile, renderer, heraldry painter, occupancy Field, matter sim, shared GLSL
  effects/     one EffectType per look — add a file, don't rewrite the app
  media/       image / video / audio
  export/      stills, sequences, webm, mp4
  ui/          instrument chrome (app.ts + actions.ts)
```

### 5.1 Why Canvas2D collage + WebGL effects

Field occupancy is a **CPU pose function** plus **Canvas2D stamps**. That canvas is uploaded as a texture. Effects are fragment shaders `vec4 apply(vec2 uv)`. Mixing the two keeps occupancy exact (no GPU particle divergence) and keeps effects cheap to add.

Do **not** implement Field as a giant raymarched generator in `GENERATOR_GLSL`. `BOOT_GENERATOR_GLSL` is a tiny first-paint shader. Stars/Marsh/etc. compile later. Collage is a separate path (`HeraldryField.paint` → `texImage2D`).

### 5.2 Effect module contract

```ts
{
  id, name, category, description, params,
  extraUniforms,                 // GLSL uniform decls
  applyGlsl: `vec4 apply(vec2 uv) { ... }`,
  temporal?: true                // needs uHistory
}
```

The engine wraps `apply()` with mix + mask (`FOOTER_GLSL`). Param `amount` → uniform `u_amount`. Colors → `vec3`. Bools/enums → floats. See `src/effects/HOW_TO_ADD.md` and `src/engine/compile.ts`.

`uTime` is **playback time in seconds**, not frames.

---

## 6. Occupancy Field (the heart)

File: `src/engine/agentField.ts`. This section is the product. Copy the file.

### 6.1 Field vs every other move

| | Field | Fly (Rush, Tunnel, …) | Matter (Spring, Flow, Boids, Poles) | Music (Bars, Drop, …) |
|--|-------|------------------------|--------------------------------------|------------------------|
| Poses | `PatternField.posesAt(clock)` pure function | `poseParticle` with depth `z` | `stepFieldSim` physics | Beat-aligned punch on a grid |
| Count | ~40–560 (base 360 × density) | dozens | sim particles | music grid |
| Loop | periodic in `u` | wrap in z | continuous physics | tempo ticks |
| Beat | glow/squash/px only | may punch px/glow/rot | — | punch |

`isFieldMove("field")` → agents on, sim null. Never call `stepFieldSim` on Field.

### 6.2 Loop

```
BASE_LOOP = 6
fieldLoop = BASE_LOOP / fieldEvolve
if bpm > 40: snap to nearest {1,2,4,8,16,32} bars  (bar = 240/bpm)
u = frac(clock / fieldLoop)     // or clock - beatOffset when synced
```

Every pattern is periodic in `u`. Tests require frame-to-frame pose jumps `< 0.06` (no cuts).

### 6.3 Patterns (exactly nine)

```
sunflower, orbit, traffic, cascade, checker, scan, snake, stripe, arch
```

Plus `auto` (picks one per seed, holds for the clip).

**Do not add** Spray, Cluster, Spin, Float.

| Pattern | Idea |
|---------|------|
| sunflower | Phyllotaxis (`GOLDEN = 2.39996…`), slow spin, density/curl/warp breathe radius |
| orbit | 3–8 concentric rings, alternating direction |
| traffic | E–W streets + N–S avenues on a torus (`wrapSpan`) |
| cascade | Columns fall in y (`wrapSpan`) |
| checker | Even cells slide x, odd cells slide y |
| scan | Serpentine polyline; stamps walk arc length, loop seamless |
| snake | Occupancy engine + 5 hypnotic looks (7 classic) |
| stripe | Occupancy: 3 h-bars, 3 v-bars, 1 band |
| arch | Occupancy: horseshoe, frame, twin columns |

Geometric patterns share `packMul`, `sizeMul`, `chargeFor`, `emit`. Occupancy patterns share `occupancyLoop`.

**Travel (`still` / `bounce` / `wrap`) is implemented inside occupancy `place()`.** Geometric patterns ignore travel (sheet is the pattern). Default travel is **still**.

### 6.4 Occupancy algorithm

Silhouettes are SDFs (`sdBox`, `sdCircle`, `sdCapsule`, `sdPoly`) converted to occupancy:

```
occFrom(d, soft=0.04) = smoother(clamp(0.5 - d / (soft*2), 0, 1))
smoother(u) = u³ (u (6u − 15) + 10)
```

Modes:

- **pack** — lattice samples `occ`; stamp diameter `packD * occ`. Optional **hole** (`punchHole`) whose center is 0 on still, ping-pong on bounce, torus on wrap.
- **stick** — pick high-`occ` sites.
- **giant** — `occ = 0`, place 8–11 large sites.

**Look sequencing (the hypnotic part):**

```
K = sils.length                    // 5 hypnotic / 7 classic
t = u * K
seg = floor(t)
local = t - seg
hold = classic ? 0.32 : p.hold     // default 0.7
m = smoother(clamp((local - hold) / (1 - hold), 0, 1))
occ = occ(A) * (1-m) + occ(B) * m
```

For `local < hold`, the silhouette does not change. Then it eases. Lattice indices stay; only occupancy and giant/stick blending change. **This is why it feels like a sequencer, not a morph blob.**

**Icon blink (per slot):**

```
rate = 1.35 + warp * 2.1
phase = rate * u + hash01(i * 3.1) * (0.35 + perturb * 2.2)
pf = fract(phase)
morph = blink==1 ? (pf > 0.92 ? 1 : 0)
      : smoother(clamp((pf - 0.78) / 0.16, 0, 1))   // and mix by blink
chargeA = floor(phase) * 13 + i
chargeB = chargeA + 13
```

Painter: if `0.03 < morph < 0.97` and charges differ, draw **two** stamps at the same pose with alphas `(1-morph)` and `morph`. Default hypnotic blink is a snap (morph ∈ {0,1}).

If `occ < 0.32` and the slot is not stick/giant, `d = 0` (invisible).

### 6.5 Travel

```
place(px, py):
  if wrap:  wrapRange(px+ox, -Wx/2, Wx/2), wrapRange(py+oy, -Hy/2, Hy/2)
            Wx = 1.2, Hy = 2*hh*1.2
            ox = u * Wx * (0.85 + motion*0.35)
            oy = u * Hy * (0.28 + motion*0.18)
  if bounce: clamp(px + crawlX, -0.5, 0.5), clamp(py + crawlY, -hh, hh)
            crawl from ping01(u*2)  // DVD triangle wave −1..1
  else:      (px, py)               // STILL — default
```

```
wrapRange(v, lo, hi) = lo + frac((v-lo)/span) * span
ping01(u): triangle in [-1,1]
```

Still = planted sheet. Icons still hold/blink/ease. Bounce is opt-in DVD crawl. Wrap is opt-in torus. User wanted Still as default because bounce felt like a screensaver.

### 6.6 Cast: Sheet vs Giants

| | minScale | maxScale | contrast | hero chance |
|--|----------|----------|----------|-------------|
| sheet | 0.82 | 1.08 | 0.4 | 0.02 × contrast |
| giants | 0.4 | 2.65 | 1.75 | 0.055 × contrast |

Default project uses custom min/max (0.7 / 2.2) rather than the pure sheet table — packed but with some heroes.

### 6.7 Coordinates

Pattern space: x ∈ [−0.5, 0.5], y in pattern units. Collage:

```
pose.y  = y * aspect²
pose.px = max(0, d * breath) * aspect * STAMP_PAD
STAMP_PAD = 1.6
breath  = classic ? 1 : packBreath(u)   // first 25% of loop swells scale
```

Screen: `sx = (0.5+x)*w`, `sy = (0.5+y/aspect)*h`.

### 6.8 Trance

`fieldFromTrance(t)` ties evolve / warp / density (tempo, breathe, pack). One slider. Do not invent a separate timeline.

### 6.9 Snake looks (hypnotic, 5)

Packed wallpaper with optional crawling void → C-shape → sticker frame → giants grid → random glyph polygon. Classic adds scatter flock + creature limbs (7). Implement `snakeSils` from source; do not approximate with random blobs.

---

## 7. Stamps, kits, paint

File: `src/engine/heraldry.ts` (~4300 lines). Ground truth for every silhouette.

### 7.1 Paint pipeline

1. `ensure(seed, ink, kit, kitB, twoInk, paper, trio)` → `buildField` (240 `Particle`s with `Charge`s) on cache miss.
2. `paintGround` — hypnotic: `fillRect` paper (night may add a vertical ink gradient, then **return**). Classic: pack washes + drifting radial.
3. Poses from Field / sim / fly.
4. Stamp cache keyed `kind|pattern|a|b|mirror` → 256×256 canvas, `drawSilhouette` at radius `STAMP*0.38`.
5. Depth sort by `y` then `px`.
6. `blitStamp`: optional glow disk, `drawImage` centered. Field cap `px` at 0.5 of min(w,h).
7. Upload canvas to WebGL.

### 7.2 Kits (15)

Internal id → UI label:

| id | UI | Bold glyphs (two-ink / Field) | Default ink |
|----|----|--------------------------------|-------------|
| sailor | Sailor | fish, anchor, boat, swallow, helm | `#1c4db8` |
| circus | Circus | elephant, tent, horse, lion, mask | `#ff2f86` |
| fruit | Fruit | pear, lemon, apple, banana, pineapple | `#f0c020` |
| nature | Grove | tree, deer, owl, fox, pine | `#1a8a3a` |
| love | Love | heart, swan, rose, dove, crown | `#e84a8a` |
| space | Space | rocket, saturn, ufo, planet, astro | `#7ad8ff` |
| sweet | Sweet | lolly, cupcake, donut, waffle, sundae | `#ff6aa8` |
| music | Music | vinyl, guitar, piano, sax, headphone | `#ffd86a` |
| kitchen | Kitchen | kettle, toast, pan, chefhat, mug | `#e85a2a` |
| weather | Sky | rainbow, umbrella, sun, cloud, tornado | `#4aa8e8` |
| city | Street | taxi, bus, house, lamp, skyline | `#f0c020` |
| arcade | Arcade | stick, cart, invader, ghostie, pawn | `#7cff6a` |
| haunt | Haunt | skull, pumpkin, tomb, cauldron, bat | `#9a6cff` |
| sport | Sport | trophy, jersey, goal, skate, whistle | `#ff7a1a` |
| school | School | globe, backpack, book, bell, pencil | `#3a6ad8` |

Each kit also has fuller pools (`KIT_PAPER`, `KIT_GIANTS`, `KIT_SHOWER`) and 16 ground hexes (`KIT_GROUNDS`). **Two-ink Field uses `KIT_BOLD` only** so the poster stays graphic.

**Mash:** `collageKitB` — odd stamps draw kit B.

**Trio:** shuffle `KIT_BOLD`, keep 3 kinds for the whole clip.

**Ink flip:** swap `colorA` / `colorB`.

### 7.3 Kind drawing

`drawKind` is a large switch of canvas path recipes (circles, capsules, polygons). Copy it. Do not replace with SVG emoji or icon fonts. The slightly naive geometry **is** the look.

### 7.4 White paper

`WHITE_PAPER = "#ffffff"`. Hypnotic `paintGround` fills that rect and returns, so White is actually white. Pack wash chips set `colorA` back to a pack ground.

---

## 8. Looks: Hypnotic vs Classic

| | Hypnotic (default) | Classic |
|--|--------------------|---------|
| Ground | Flat paper | Multi-stop kit wash + drifting radial |
| Glyphs | `KIT_BOLD` (5) | Full kit pools |
| Two-ink | on | off unless forced |
| Occupancy hold | `p.hold` (~0.7) | 0.32 |
| Icon morph | blink (snap) | eased smear |
| Snake looks | 5 | 7 |
| Pack breath | first 25% of loop | off |

UI: top bar + left rail. Switching to Classic sets `collageTwoInk: false`.

---

## 9. Desks: Poster vs Club

UI-only (`store.state.ui.desk`), default **poster**. Not serialized.

**Poster shows:** kits, mash, color, wash, White, night, two-ink, ink flip, trio, look, desk, stamp size/storm/pace, **Field** (patterns, Sheet/Giants, Still/Bounce/Wrap, Hold/Blink/Trance), sources, feedback, presets.

**Poster hides:** fly-throughs (Rush, Tunnel, Spiral, Helix, Gyre, Well, Hall, Drift, Braid, Sway, Tide, Rings, Loom, Petal, Flock, Wheel, Silk, Chain…), Matter, music moves, drum/illusion extras.

**Club shows the rest.**

**Rand all on Poster** forces heraldry sources back to Field via `randomizeFieldSource` (rerolls Field sliders, keeps the clip on Field). That is why random stays usable on the default desk.

Do not delete Rush/Tunnel/Fly/Matter. They are the second instrument.

---

## 10. Effects

Registry: `src/effects/registry.ts`. Categories: Color, Distort, Analog, Geometry, Time, Shapes.

### 10.1 Occupancy-safe (Rand all may use these)

| id | UI name | Job |
|----|---------|-----|
| grade | Grade | Color grade |
| posterize | Posterize | Print steps (levels 5–8 in combos) |
| duotone | Duotone | Map luma to two palette inks |
| chroma | Aberration | Tiny RGB split |
| grain | Emulsion | Grain; keep dust/scratches low in combos |
| bloom | Bloom | Glow / halation |
| echo | Echo / Trails | Mild persistence |
| vignette | Iris | Edge darken / focus |
| lamp | Lamp | Slow exposure pulse (`sin(uTime * speed)`), ~one breathe per 6s loop |
| cycle | Hue cycle | Slow hue drift, geometry stays |
| misprint | Misprint | Tiny offset double print (`offset < 0.02`) |
| bleed | Bleed | Wet-ink edge soak |
| relief | Relief | Emboss / sticker lift |
| haze | Haze | Lift shadows into tinted fog |

Implement paper effects from `src/effects/paper.ts` (copy GLSL).

### 10.2 Manual-only (exist, never rolled)

`kaleido`, `mirror`, `spin`, `warp`, `displace`, `smear`, `lens`, `analog` (Cathode), `dropout`, `stutter`, `slitscan`, `solarize`, `threshold`, `key`, `channels`, `critters` (Floaters), `dancer` (Idol).

`RAND_EFFECT_BAN` in `src/core/effectCombos.ts`. Dancer is also stripped on project load and omitted from the add menu.

### 10.3 Combo recipes

Rand all does **not** pick 2–5 random panel IDs and randomize every slider. That produced incoherent stacks.

It picks a **recipe**: one light, one ink, one paper treatment. Defaults, then `applyMood` with a **shared pulse** (0.28–0.68) and **shared angle**. Lamp/cycle speed = `0.72 + pulse * 0.55`.

Normal (2–4): quiet glow, two-ink lamp, print hold, iris field, hue lamp, wet ink, sticker lift, misprint, paper haze, afterimage, soft prism, night iris, cream lamp, ink wash, grade bloom, foil lift, slow cycle, wet two-ink, lamp iris, emulsion hold.

Wacky (3–5): chapel iris, wet chapel, double foil, night relief, lamp trail, print haze, prism iris, cream misprint, outsider silk, moth paper, wet night, warm hold.

Constraints: no dancer; ≤1 of bleed/misprint/relief; ≤1 of lamp/cycle; ≤1 of vignette/haze; bloom almost always.

Copy the arrays in `src/core/effectCombos.ts`. Do not invent kaleido mandalas as “hypnotic.” Kaleido makes occupancy unreadable.

---

## 11. Randomizer

`src/core/randomize.ts`, `src/ui/actions.ts`.

| Control | Behavior |
|---------|----------|
| Rand all | Bump seed; rebuild layer combo; reroll kit/pack/night/scale; Poster → force Field |
| Rand wacky | Same, thicker combos |
| Rand field | Field sliders only; keep kit, mash, wash, size, pace; switch clip to Field |
| Rand sel / param | Walk existing effect params |
| Stamp chaos | Reroll overlay seeds (not the main randomizer) |
| include effects | Off → empty stack, clean collage |
| Cut edit | Separate: downbeat-locked shot reel, bars and half-bars |

Seeded with **mulberry32**. Same seed → same look.

On Rand all: `globalFeedback.amount = 0` (feedback smear fights occupancy). Travel roll is ~84% still, 8% bounce, 8% wrap.

**Do not** add the dancer via the randomizer. `includeCritters` / `includeIdol` default false and are not painted in the current UI.

---

## 12. UI map

`src/ui/app.ts` (string HTML), `src/ui/actions.ts`.

```
┌ topbar: brand, save/load/new/export, seed, rnd, effects ☑, RAND ALL, RAND WACKY,
│         cut edit, hypnotic/classic, rand field, quality, ?
├───────────────┬──────────────────────────┬─────────────────────┐
│ left rail     │ stage (#gl)              │ right stack         │
│ sources       │ HUD + drop veil          │ layers, blend, fx   │
│ kits / mash   │                          │ add effect          │
│ color / wash  │                          │ stamp chaos         │
│ WHITE night   │                          │                     │
│ two-ink flip  │                          │                     │
│ trio look desk│                          │                     │
│ stamp sliders │                          │                     │
│ FIELD + sliders                          │                     │
│ (club: moves) │                          │                     │
└───────────────┴──────────────────────────┴─────────────────────┘
  transport: play, timeline, status “Look · cream lamp · seed N”
  export: aspect chips, 720/1080, length 2/4/6/8/16/32s, close loop, Export
```

Keys: Space play, R rand selected, Shift+R rand all, Shift+W wacky, K keyframe, N scratch, ? help, Ctrl/Cmd+S save.

Help copy should describe occupancy hold/ease, Still default, paper combos, no dancer — see the `<li>` list in `app.ts`.

---

## 13. Renderer

`src/engine/renderer.ts`, `gl.ts`, `shaders.ts`, `compile.ts`.

- **Lite path:** one layer, no effects, no feedback, heraldry or image → draw canvas / blit. Used for preview when the pipeline is unnecessary.
- **Full path:** per layer, ping-pong effects, optional layer feedback, composite blend, history FBO for temporal fx, global feedback ring (`RING = 8`).
- Quality: draft 0.5× FBO `uQuality=0`; preview 1×; export full size `uQuality=2`.
- Blend modes: normal, add, screen, multiply, overlay, difference, exclusion, lighten, darken.
- Export **re-renders** at target resolution. It is not a screen recording.

---

## 14. Audio and Cut edit

Drop MP3/wav/ogg/m4a → soundtrack, **not** the picture.

- BPM + `beatOffset` from onsets.
- Playback follows the song.
- Field punches glow, not path.
- Export MP4 keeps the **playhead window** of the song (`soundtrackExportOrigin`). Stills/sequences silent.

**Cut edit** (`src/core/cutEdit.ts`): finds the first downbeat, builds a reel on bars and half-bars (not stray 8ths). Some shots hold a bar or two; some are two-beat fills that land on 1. Requires an MP3 to feel right. Without audio it falls back to a 120bpm grid.

---

## 15. Export

`src/export/export.ts`, `src/core/exportSize.ts`.

| | |
|--|--|
| Easy long side | 1280 (720p) |
| Full long side | 1920 |
| FPS | 30 |
| Duration | 1–32 s (UI presets 2/4/6/8/16/32) |
| Aspects | 16:9, 4:3, 3:4, 1:1, 9:16, 5:4, **4:5**, 21:9 |
| Formats | png, jpg, webm, mp4, png sequence zip |
| Loop | as-is; optional `loopClose` crossfades last 12% to frame 0 |
| Bitrate | ~8–16 Mbps |

Do not “fix” export by changing these sizes. User said export is fine as-is.

Portable drop: `npm run build:portable` → `phosphene.js` + `PHOSPHENE.html` + launchers, zipped as `Phosphene-v2.zip`. Windows: **Start Phosphene.bat** opens a private Chrome/Edge window. Do not change the zip URL scheme.

---

## 16. Project file

JSON, `version: 1`, `app: "phosphene"`. Media referenced by filename, not embedded. Runtime keys stripped on save: `bitmap`, `video`, `audio`, `pcm`, `beats`, `bpm`, `beatOffset`, `objectUrl`, `frozenFrame`.

On load: drop `window`, `buddy`, `dancer` effects. Remap retired generators `lot→marsh`, `xerox→paper`, `tank→oil`, `chapel→cave`, `lamp→stars`.

Schema: `src/core/types.ts`. IO: `src/core/project.ts`.

---

## 17. Source file index (read these)

| File | Why it is canonical |
|------|---------------------|
| `src/engine/agentField.ts` | Occupancy, patterns, travel, loop, blink/hold |
| `src/engine/heraldry.ts` | Kits, silhouettes, paint, beat punch on Field, fly/music/chain poses |
| `src/engine/fieldSim.ts` | Matter only |
| `src/engine/renderer.ts` | Frame graph |
| `src/engine/shaders.ts` | COMMON_GLSL, footer, generators (keep boot tiny) |
| `src/engine/compile.ts` | Wrap `apply()` |
| `src/effects/paper.ts` | Iris, lamp, cycle, misprint, bleed, relief, haze |
| `src/effects/*.ts` | Other effects |
| `src/core/effectCombos.ts` | Recipes + ban list + pulse |
| `src/core/randomize.ts` | Rand all / field / mood |
| `src/core/colorPacks.ts` | Packs, white paper |
| `src/core/defaults.ts` | Default clip |
| `src/core/types.ts` | Schema |
| `src/core/cutEdit.ts` | Beat reel |
| `src/core/exportSize.ts` | Export math |
| `src/ui/app.ts` | Chrome, help, wiring |
| `src/ui/actions.ts` | Rand all, Poster→Field |
| `src/styles/app.css` | Instrument look |
| `src/main.ts` | Playback clock |
| `tests/core.test.ts` | Pass/fail spec |
| `ARCHITECTURE.md` | Pipeline overview |
| `src/effects/HOW_TO_ADD.md` | Effect recipe |

---

## 18. Implementation order (from scratch)

Do not parallelize past the occupancy loop. Everything else hangs on it.

1. **Skeleton.** Vite + TS + a full-viewport canvas. Dark `#070709` page. WebGL2 context.
2. **Project store.** `Project` JSON, `setProject`, playback time in seconds, 8s loop.
3. **One kit, one pattern.** Port `KIT_BOLD.sailor` silhouettes + `makeStamp` + blit. Static lattice, no occupancy yet. Prove stickers look like stickers.
4. **Occupancy snake.** Port `occupancyLoop` + `snakeSils` + hold/ease + blink. Still travel only. This is the first moment it becomes Phosphene. If this is wrong, stop.
5. **Hypnotic ground.** Flat `colorA` fill. Two-ink charges. Default project values.
6. **Upload to WebGL** and blit. Add Grade/Bloom/Emulsion as `apply()` shaders to prove the effect contract.
7. **Instrument chrome.** Top bar, rails, Field pattern buttons, Sheet/Giants, Still/Bounce/Wrap, Hold/Blink, White chip, Hypnotic/Classic. Match css tokens.
8. **Remaining 8 Field patterns.** Copy from `agentField.ts`. Tests for seamless loops.
9. **Paper effects + combos.** Port `paper.ts` and `effectCombos.ts`. Rand all uses recipes, not random stacks. Ban kaleido/warp/etc.
10. **Poster Rand all stays on Field.** Kit/pack/wash reroll. No dancer.
11. **Classic look + Club moves** (Rush/Tunnel/Matter/music). Desk toggle. Do not let Club become the default.
12. **Audio punch + export + cut edit.** 30 fps, sizes as specified, loop-as-is.
13. **Portable zip.** `PHOSPHENE.html` + `phosphene.js`.

A demo that only has kaleido and floaters is not a checkpoint. A demo that has sailor snake occupancy on still paper **is**.

---

## 19. Acceptance tests

### 19.1 Unit

Run `tests/core.test.ts` (84 tests on the reference branch). Minimum rebuild coverage:

- Default project is field + snake + hypnotic + still + sailor, no effects, paper not white.
- Field patterns loop without hard cuts.
- Occupancy hold then ease; default blink morph ∈ {0,1}.
- Still: lattice does not DVD-crawl. Bounce crawls. Wrap is toroidal.
- Beat does not change Field `x,y`.
- Rand all stacks are 2–4 (wacky 3–5), no `RAND_EFFECT_BAN` ids, no dancer.
- Combos: ≤1 edge (bleed/misprint/relief), ≤1 lamp/cycle, ≤1 vignette/haze.
- Lamp/cycle speed tracks `comboLampSpeed(pulse)`.
- `includeEffects` off → empty stack.
- White paper is `#ffffff`; hypnotic ground is a flat fill.
- Export duration clamp 1–32, fps 30.

### 19.2 Visual (must pass as a human)

1. Boot: packed two-ink sailor snake, planted, icons blink, silhouette holds then eases, readable fish/anchor/boat.
2. Click White: paper goes true white, ink stays.
3. Click a wash chip: pack color returns.
4. Bounce on: sheet DVD-crawls. Bounce off: planted again.
5. Wrap on: stamps leave one edge and return on the other, seamless.
6. Giants: few huge stickers. Sheet: wallpaper pack.
7. Rand all (effects on, Poster): occupancy still readable; stack is a named paper combo (status `Look · …`); no kaleido.
8. Uncheck effects, Rand all: clean collage.
9. Drop an MP3: stamps pulse glow on kicks, **do not leave their slots**.
10. Export 4s 720p: loop matches the live picture; no slowdown/pause at the end (that was a past bug — clips must loop as-is).

### 19.3 Failure modes (if you see these, you drifted)

- Icons swimming independently → you built particles, not occupancy.
- Whole sheet bouncing by default → travel is not still.
- Random looks are mandalas / melt / VHS → combo ban list not applied.
- Paper isn’t white when White is on → ground shader is washing it.
- Beat yanks the snake around → punch leaked onto path.
- Hard cut every few seconds → look indexing uses `floor` without hold/ease, or you swapped clips.
- Stickers look like emojis or photos → wrong draw path.
- A dancer in the middle of Rand all → forbidden.

---

## 20. Intelligence: why these choices lock together

Occupancy Field works because **space is the sequencer**. A silhouette is a region of the paper. Stamps don’t chase a path; they **belong to a region** that remains, then becomes another region. Hold is the bar. Ease is the fill. Blink is the hi-hat. Still travel keeps the camera locked so that rhythm is visible. Two-ink + bold glyphs keep the poster legible at phone size. Effects that warp UVs fight that contract, so random must refuse them even if they are “cool.” Lamp and hue cycle are allowed because they change **light and ink**, not **membership in the silhouette**.

If you understand that paragraph, you can invent new Field patterns (new SDFs in the occupancy engine) and new paper effects (new `apply()` that preserve geometry) without ruining the instrument. If you don’t, you will add Spray/Kaleido/Idol and the user will ask to revert.

---

## 21. Glossary

| Term | Meaning |
|------|---------|
| Field | The occupancy move. One pattern, looping, high stamp count. |
| Occupancy | SDF → 0..1 membership of a lattice slot in the current silhouette. |
| Charge | A stamp identity: kind + pattern + two hexes + mirror. |
| Kit | Named glyph + ink + ground family. |
| Mash | Second kit on odd stamps. |
| Hypnotic | Flat two-ink poster Field. Default. |
| Classic | Washed full-ink Field. Opt-in. |
| Still / Bounce / Wrap | Travel of the occupancy sheet. Still default. |
| Sheet / Giants | Cast: wallpaper vs few huge stickers. |
| Trance | One slider → evolve/warp/density. |
| Paper combo | Designed effect recipe that keeps occupancy readable. |
| Poster / Club | UI desks. Poster hides fly/matter/music. |
| Punch | Beat makeup on Field: glow, squash, px. |
| Portable drop | `Phosphene-v2.zip` with html + js + launcher bats. |

---

## 22. Director’s taste (Griffin)

Prefer: hypnotic, readable, looping, sticker-like, two-ink, occupancy that holds, slow pulse, white paper as an option, Still as default, designed combos over chaos.

Revert when: occupancy expansions, radial spray/spin/float, DVD bounce as default, kaleido random, 4:5 stage box, Sato/tape, idol as the face of the randomizer, hard cuts, punch on the path.

When in doubt, make the **sheet more like a looping poster** and the **randomizer more like a recipe book**. Not more like a nightclub VJ deck.
