# mizchi/astra-6-3-game — POWDER RUSH, Isles, Vow

> Source: https://github.com/mizchi/astra-6-3-game (a single squashed commit, `0d83ab3`). These are three browser games in one TypeScript repo, credited to GPT-6.3 Astra. All in-game text and the README are in **Japanese**. Code identifiers are short English words (`advance`, `weave`, `tick`, `ignite`).
> Live builds: `/` (POWDER RUSH), `/isles/` (環の海 Woven Tides), `/vow/` (灰燼の誓約 Vow of Cinders). Each one also ships as a single offline HTML file: `PowderRush.html`, `WovenTides.html`, `VowOfCinders.html`.

---

## 0. Repo overview

| Aspect | Detail |
| --- | --- |
| Language | TypeScript (strict, `erasableSyntaxOnly`, `allowImportingTsExtensions`; imports end in `.ts`) |
| Runtime deps | `three@^0.187`, `@fontsource/anton`, `@fontsource/barlow-condensed`. No other engine, physics or UI library |
| Dev deps | `vite@^8`, `typescript@^7`, `@playwright/test`, `prettier`, `@types/three`, `@types/node` |
| Package manager / tasks | `pnpm` + a `justfile` (`install`, `dev`, `build`, `test`, `e2e`, `check = test build e2e`) |
| Node | 24+. Unit tests use **`node --test tests/*.test.ts`**: Node runs the `.ts` files directly through type stripping, with no vitest or jest |
| Build | `tsc --noEmit && vite build --base=./ && vite build isles … --outDir ../dist/isles && vite build vow … --outDir ../dist/vow && node scripts/pack.mjs`. There is no `vite.config`: each game is its own Vite root (`index.html`, `isles/index.html`, `vow/index.html`), and each HTML file points at `../src/<game>/main.ts` |
| Deploy | `.github/workflows/pages.yml`: checkout → setup-node 24 → pnpm 12 → `pnpm test` → `pnpm build` → `upload-pages-artifact(dist)` → `deploy-pages` |
| Art | One ImageGen cover per game (`public/cover.png`, `src/vow/eclipse.png`). The README includes the full cover prompt. **Everything in-game is procedural**: meshes, terrain, sky shaders, music and SFX |
| Size | About 2.1k lines of TS for POWDER RUSH, 2.5k for Isles, 3.5k for Vow, 1.0k of tests, plus 0.8–1.1k lines of CSS per game |

### Single-file packing (`scripts/pack.mjs`, 39 lines)
After the Vite builds, `pack(folder, output)` reads each built `index.html` and makes it standalone:
- removes `<link rel="preload">`
- inlines the stylesheet as `<style>`, rewriting `url(./asset)` and `url(../cover.png)` into base64 `data:` URLs (fonts become `font/woff2` data URIs)
- inlines the module script as `<script type="module">`, escaping `</script` as `<\/script`
- appends the licenses of three, Anton and Barlow inside a `<template id="licenses">`
- **fails the build** if `/assets/` or `/cover.png` is still in the output: `throw new Error('Incomplete offline build')`

```js
// scripts/pack.mjs
.replace(
  /<script type="module"[^>]* src="([^"]+)"><\/script>/,
  (_, path) =>
    '<script type="module">' +
    read(folder + path).replaceAll('</script', '<\\/script') +
    '</script>',
)
.replace('</body>', () => '<template id="licenses">' + credits + '</template></body>')
if (html.includes('/assets/') || html.includes('/cover.png'))
  throw new Error('Incomplete offline build')
```

### Testing strategy (unusual for AI-generated games)
Every game puts its simulation in a **pure, DOM-free module**: `src/game.ts`, `src/isles/world.ts`, `flight.ts` and `stars.ts`, and `src/vow/battle.ts` with its helpers. That lets plain Node tests drive the simulation headless, with scripted "pilots".
- `tests/game.test.ts`: on every course, a steering bot that aims at the next bolt/ramp/gate and jumps logs must finish **in GOLD with zero crashes**. Also: a held flip scores only on landing, a flat jump cannot reach a sky ring, boost plus flip alone cannot earn gold, and a **persisted replay matches the original ride tick for tick** (`deepEqual` on x, s and height every step).
- `tests/isles.test.ts` and `tests/stars.test.ts`: XOR biome rules (two suns cancel, a third restores), dissolving a bridge splits a group, the world is deterministic far from the origin (`seedsNear(sea(key), p)` is equal on revisit), and **all 8 biomes can coexist using only circular flights**. Practice courses (3/6/9 stars) are clearable at 60 fps *and* at 12.5 fps (`dt = 0.08`).
- `tests/vow.test.ts`: a bot plays all 9 halls to `victory` and checks NG+ scaling. A roll timed into a telegraph gives 3 marks and no damage. Hitstop sizes are exactly `[0.036, 0.036, 0.086]` and appear only on contact. Every skill allocation reaches 8 choices, and capstones exclude their siblings.
- Playwright specs (`*.spec.ts`, Chromium with `--enable-unsafe-swiftshader`, served by `vite preview` on port 4178): menu flows, pause/resume keeping progress, a phone viewport with `hasTouch`, records surviving a reload, ghost "PB" appearing, and the **single HTML file working with `context.setOffline(true)`** (fonts load and the cover is a `data:image/png`). Every spec collects `pageerror` and asserts the list is empty.

---

# POWDER RUSH (パウダーラッシュ)

## POWDER RUSH: 1. At a glance

| | |
| --- | --- |
| Genre | 3D arcade freestyle snowboarding / score attack (an SSX-lite) |
| Pitch | Auto-scroll down a winding piste: thread orange gates, grab bolts, hit ramps and fly through gold sky rings while flipping, and chain everything into a ×5 combo before the 6.5 s streak timer runs out |
| Entry | `index.html` → `src/main.ts` |
| Controls | ←/→ or A/D steer (spin in the air), Space jump, ↑/W backflip in the air, Shift boost (hold), Esc/P pause, R retry, M mute. Touch: left/right arrows, JUMP (hold to flip), a bolt button for boost |
| Courses | BLUE PEAK 1,400 m (day, gold 32,000), EMBER RIDGE 1,800 m (sunset, 44,000), NIGHTFALL 2,200 m (night, 56,000) |
| LOC | game 317, rider 313, trail 403, main 331, view 257, landscape 237, audio 155, replay 68; style.css 885 |

## POWDER RUSH: 2. Prompt / design doc
There is no gameplay prompt in the repo. The README documents the rules (in Japanese) and contains the **cover-art ImageGen prompt** verbatim. Key directions from it:
- "kinetic Japanese anime / cel-shaded sports videogame box illustration with angular graphic cut-shadows"
- "IMPORTANT ASYMMETRIC COMPOSITION: reserve the entire LEFT 46 percent as calm open deep blue sky", which leaves room for the HTML title lockup
- the rider wears a "vivid vermilion orange technical jacket … dark ink navy snow pants … ice blue turquoise scarf". **The procedural in-game rider (`src/rider.ts`) copies this palette** (`navy #101d3d`, `orange #ff4b05`, `cyan #04bff8`, plus a 12-segment scarf), so the key art and the gameplay model match.

README rules, summarized: gates, CLOSE CALL near-misses, sky rings and trick landings each raise the multiplier (max ×5). A crash, or **6.5 s without a trick**, resets it. A time bonus is added at the finish. The personal best and its inputs are saved per course, and a **blue ghost** replays them, with a "PB" marker on the progress bar.

## POWDER RUSH: 3. Game design & direction
- **Core loop**: the rider always moves forward (speed lerps toward 21 m/s, or 35 m/s when boosting). The player only steers laterally (`x`) and chooses when to jump, flip, spin and boost. One run takes 80–116 s (`par`).
- **Course rhythm** (`markers()` in `game.ts`): every `interval` metres (96/88/81) there is a fixed *beat*. Three bolts lead into a **gate**, a rock or pine sits on the opposite side, three more bolts lead out, and 39 m after the gate comes either a **ramp + sky ring** (17 m past the lip, `ringHeight 6.9`) or a **log bar** that must be jumped. Lanes alternate sides (`side = i%2 ? -1 : 1`), and bolt lines are `lerp`ed from the previous lane to the next, so **the bolts themselves teach the racing line**. Harder courses (`bend > 1` / `> 2`) add extra pines, rocks and logs.
- **Scoring** (`award(type, base, charge, label)`): points are `base × combo`, and every award also refills boost fuel (`charge`). Bolt 30 (no combo bump), gate 150, CLOSE CALL 150, sky ring 260, landing 250/flip and 180/spin. Labels are built as `"DOUBLE FLIP + 360°"`. Finish bonus: `(par − time) × 120`. Medals: GOLD ≥ 100 % of `gold`, SILVER ≥ 65 %, BRONZE ≥ 35 %.
- **Risk/reward**: the near-miss band is `radius + 0.85` m around rocks, pines and logs, so scraping hazards pays. A collision sets `crash 0.52 s`, `invulnerable 1.6 s`, cuts speed ×0.32 and resets the combo. The piste edge (`halfWidth 11`) bounces the rider back and also counts as a crash.
- **Tricks are gated by remaining airtime**: a flip starts only if `remaining > 0.59 s`, a spin only if `remaining > 0.42 s`. This is computed analytically (see technique 3), so a trick never starts unless it can finish before landing. Points are scored **only at landing** and are lost on a crash.
- **Onboarding**: context tips appear by distance (`run.s < 23` → "pass between the orange flags", 31–65 → "jump the bar", 105–174 → "hold ↑ on the ramp!", 208–254 → "hold SHIFT to boost!"), with separate wording for touch and keyboard. The tests prove that course 1's first gate and bolts can be collected with **no steering at all**.
- **Camera**: a third-person chase. FOV `62 + portrait*26 + boost*10`, eased height and lean from `turn`, look-ahead to the course bend (`slope`). Shake comes from crashes and landing compression, scaled by `prefers-reduced-motion` (`motion = 0.1`).
- **Juice**: an instanced powder spray (340 octahedra) whose emission scales with carving and compression, colored bursts on gate/ring/bolt, board tracks (an instanced 100-segment ring buffer), a soft contact shadow that scales with height, and a CSS "rush" overlay and "impact" flash. Toasts use the Web Animations API with scale/rotate keyframes (`scale(1.12) rotate(-4deg)`).
- **Audio** (`audio.ts`): a 136 BPM 16-step sequencer (kick, snare noise, hats, a triangle bass through `[110, 87.31, 130.81, 98]`, arpeggio density that doubles while boosting), a looping low-pass wind noise whose gain tracks speed and carve, and one synth stinger per `GameEvent`.
- **Art direction**: flat-shaded vertex-colored low-poly. Three palettes (`day`, `sunset`, `night`) drive sky, fog, snow tint and mountain shading. A shader sky has a sun disc and, at night, an aurora band. Three parallax mountain layers are built from ridge noise, with faces lit by computing normals on the CPU.

## POWDER RUSH: 4. Architecture

| Module | Role |
| --- | --- |
| `game.ts` | Pure sim: `Course`, `Marker`, `Run` types; `courses`; LCG `random(seed)`; `center(c,s)` bend function; `markers()` course generator; `advance(run, controls, emit)` at a fixed 1/120 s step; `medal()`; `rampBelow()` |
| `replay.ts` | Input packing into 5 bits; `replay(course, best)` records changes and drives the ghost `Run`; `readRecord()` validates localStorage JSON |
| `landscape.ts` | `Batch`, a vertex-color triangle builder (one draw call); `palettes`; `background()` sky shader, clouds/stars and `peaks()` |
| `trail.ts` | Course props (`pine`, `rock`, `gate`, `skyRing`, `ramp`, `log`, `lift`, `finish`); `stretch(run,start)` builds a 60 m chunk; the `Trail` class streams chunks in and out and pools 20 bolt tokens; `dispose()` |
| `rider.ts` | Procedural rider from Lathe/Box/Sphere parts; two-bone IK-ish limbs via `between()`; `pose(run)` |
| `view.ts` | Scene, chase camera, `spray()`, `tracks()`, `makeGhost()`, `makeView()` with DPR clamping |
| `audio.ts` | `Sound` class: master bus, noise buffer, `tone()`, `hit()`, `event()`, the `update()` sequencer |
| `main.ts` | Screen state machine (`'title'|'riding'|'pause'|'results'|'help'|'error'`) on a single `<dialog id="panel">`, input, HUD, accumulator loop, persistence |

**Main loop** (`frame` in `main.ts`): `dt` is clamped to 0.1 s and goes into an accumulator. `while (accum >= step)` builds the input, calls `race.step(input)` (record and ghost), then `advance(run, input, notify)`. After the loop it calls `view.draw(run, dt)`, `updateHud()` and `sound.update(run)`. The one-shot `jump` flag is cleared after each sim step, so a tap is never lost or double-counted. The pause and blur handlers stop rAF and the audio.

**State**: one mutable `Run` object (position `s, x, height`, velocities, `combo/streak`, `trick`, counters). The sim talks to presentation only through `emit(GameEvent)`, which `notify()` fans out to sound, particles and toasts.

## POWDER RUSH: 5. Key techniques with code

**1. A fixed-step sim with event callbacks keeps game logic pure and testable.** `advance()` does not read the DOM, `Date` or `Math.random`. Randomness comes only from the seeded LCG used in `markers()`.
```ts
// src/game.ts
export const step = 1 / 120
const gravity = 21
export function random(seed: number) {
  return () => {
    seed = (Math.imul(1664525, seed) + 1013904223) >>> 0
    return seed / 4294967296
  }
}
export function center(c: Course, s: number) {
  return c.bend * (5.2 * Math.sin(s / 55) - 2.3 * Math.sin(s / 24))
}
```

**2. A combo/streak system with a single `award()` helper.** Every scoring source refills fuel and extends the streak, and only bolts skip the combo bump.
```ts
// src/game.ts (inside advance)
function award(type: GameEvent['type'], base: number, charge: number, label?: string) {
  const points = base * r.combo
  r.score += points
  r.fuel = Math.min(100, r.fuel + charge)
  if (type !== 'bolt') {
    r.streak = 6.5
    r.combo = Math.min(5, r.combo + 1)
    r.maxCombo = Math.max(r.maxCombo, r.combo)
  }
  emit({ type, label, points })
}
```

**3. Analytic remaining airtime gates trick starts**, so tricks never get cut off by the landing. This solves `h + vy·t − ½gt² = 0` for t.
```ts
// src/game.ts
const remaining = (r.vy + Math.sqrt(r.vy * r.vy + 2 * gravity * Math.max(0, r.height))) / gravity
if (!r.trick && !r.crash) {
  if (input.flip && remaining > 0.59) r.trick = { kind: 'flip', duration: 0.58, time: 0, dir: 1 }
  else if (Math.abs(steer) > 0.35 && remaining > 0.42)
    r.trick = { kind: 'spin', duration: 0.41, time: 0, dir: Math.sign(steer) }
}
```
A jump buffer (`jumpBuffer = 0.14` s) accepts presses made slightly before touching the ground. Ramps use `rampY(t) = rampHeight·t²` for a smooth lip, and `rampBelow()` gives the floor height under the rider.

**4. Ghost replay from change-only input logs.** Each entry is `tick*32 + bits`. Validation rejects anything not strictly increasing or longer than 60,000 entries. The ghost is a second `Run` advanced by the same `advance()`.
```ts
// src/replay.ts
function pack(input: Controls) {
  return (
    (input.steer < 0 ? 1 : input.steer > 0 ? 2 : 0) |
    (+input.jump << 2) |
    (+input.flip << 3) |
    (+input.boost << 4)
  )
}
// ...
step(current: Controls) {
  const bits = pack(current)
  if (bits !== last) {
    inputs.push(tick * 32 + bits)
    last = bits
  }
  if (ghost && previous && !ghost.finished) {
    const value = previous.inputs[ptr]
    if (Math.floor(value / 32) === tick) {
      control = unpack(value)
      ptr++
    }
    advance(ghost, control, () => {})
  }
  tick++
},
```
In `view.ts`, `makeGhost()` reuses `makeRider()` with a shared translucent blue `MeshBasicMaterial`. Its opacity fades with separation and distance, and it hides within 1.35 m of the player.

**5. The `Batch` vertex-color builder gives one draw call per chunk.** Every prop pushes triangles into flat arrays. `box()` gives each face a hand-tuned tint (top lighter, sides darker), so no lights are needed.
```ts
// src/landscape.ts
export class Batch {
  xyz: number[] = []
  rgb: number[] = []
  vertex(p: Point, paint: Paint) {
    const c = color(paint)
    this.xyz.push(...p)
    this.rgb.push(c.r, c.g, c.b)
  }
  tri(a: Point, b: Point, c: Point, paint: Paint) { /* 3× vertex */ }
  quad(a: Point, b: Point, c: Point, d: Point, p: Paint) {
    this.tri(a, b, c, p)
    this.tri(c, d, a, p)
  }
  mesh(fog = true, tint: Paint = '#ffffff') {
    const g = new T.BufferGeometry()
    g.setAttribute('position', new T.Float32BufferAttribute(this.xyz, 3))
    g.setAttribute('color', new T.Float32BufferAttribute(this.rgb, 3))
    return new T.Mesh(g, new T.MeshBasicMaterial({ color: color(tint), vertexColors: true, side: T.DoubleSide, fog }))
  }
}
```
Isles and Vow reuse this class (Vow subclasses it as `Forge`).

**6. Streaming 60 m chunks with disposal.** `Trail.update()` keeps chunks from `from` to `from+240` and disposes the rest. Bolt tokens come from a fixed pool of 20 meshes.
```ts
// src/trail.ts
update(run: Run) {
  const from = Math.floor((run.s - 12) / 60) * 60
  for (const [s, chunk] of this.chunks)
    if (s < from || s > from + 240) {
      this.root.remove(chunk)
      dispose(chunk)
      this.chunks.delete(s)
    }
  for (let s = from; s <= from + 240; s += 60) {
    if (this.chunks.has(s)) continue
    const chunk = stretch(run, s)
    this.chunks.set(s, chunk)
    this.root.add(chunk)
  }
  // ...pool: position up to 20 'bolt' tokens within 172 m, hide the rest
}
```

**7. Procedural rider rig: `between()` stretches a limb segment between two points.** Limbs are `LatheGeometry` "fabric" tubes. `pose()` computes knee, hip, elbow and hand positions from `turn`, `air`, `tuck` and `grab`, then places each segment with a quaternion.
```ts
// src/rider.ts
function between(g: Rig, a: T.Vector3, b: T.Vector3) {
  g.position.copy(a)
  const delta = b.clone().sub(a)
  g.scale.y = delta.length()
  g.quaternion.setFromUnitVectors(new T.Vector3(0, 1, 0), delta.normalize())
}
// pose(): tuck blends airtime, grab, landing compression, boost and a 9 Hz bounce
const tuck =
  0.14 + air * 0.32 + grab * 0.42 + r.compression * 0.55 + (r.boosting ? 0.26 : 0) + bounce
pivot.rotation.z =
  air * 0.23 + Math.sin(t * 19) * 0.01 + (trick?.kind === 'flip' ? spin : 0) + fall * 4.3
```

**8. A frame-rate-independent chase camera.** All smoothing uses `lerp(a, b, 1 - Math.exp(-dt*k))`. FOV widens on boost and in portrait.
```ts
// src/view.ts
leap = lerp(leap, r.height, 1 - Math.exp(-dt * 11))
turn = lerp(turn, r.vx / 13, 1 - Math.exp(-dt * 5))
field = lerp(field, r.boosting ? 1 : 0, 1 - Math.exp(-dt * 6))
const shake = (r.crash * 0.18 + r.compression * 0.054) * motion
const slope = (center(r.course, r.s + 24) - center(r.course, r.s)) / 24
const portrait = clamp(1.14 - aspect)
camera.fov = 62 + portrait * 26 + field * 10 * motion
camera.position.set(
  r.x - 1.05 * turn - slope * 1.8,
  3.24 + leap * 0.8 + 0.44 * portrait + shake * Math.sin(r.time * 57),
  -r.s + 5.46 + portrait * 2.8 + leap * 0.26,
)
```
The renderer pixel ratio is capped by a **pixel budget**: `Math.min(devicePixelRatio, 1.75, Math.sqrt(3300000 / (innerWidth * innerHeight)))`.

---

# Isles (環の海 ｜ Woven Tides)

## Isles: 1. At a glance

| | |
| --- | --- |
| Genre | Relaxed creative sandbox and collection game ("draw islands with a paper plane"), plus a timed "星渡り / Star Crossing" mini-race |
| Pitch | Fly a paper plane over an endless procedural sea. When your thread (a trail up to 118 m long) closes a loop around glowing seeds, the loop's outline becomes an island. Seed types combine by **XOR**, so linked islands change biome together. The goal is to discover all 8 biomes and make them coexist |
| Entry | `isles/index.html` → `src/isles/main.ts`. URL params: `?sea=<n>` picks the world seed, `?stars=3|6|9` opens a practice race |
| Controls | Tap a seed to auto-circle it. Drag to draw a route, or fly with WASD/arrows. Space boosts, X cuts the thread, Z undoes the last island, V toggles a wide view, M opens the chart, B the catalog, H help, G starts a race nearby, R retries, Esc leaves |
| LOC | main 540, view 473, scenery 333, world 310, ocean 217, stars 166, flight 147, map 120, lights 86, sound 70; style.css 814 |

## Isles: 2. Prompt / design doc
There is no prompt and no dedicated doc. The README section states the rules (paraphrased):
- If coastlines cross, the islands share all their seeds. An island fully inside another stays separate.
- Two seeds of the same kind cancel out. Sun + Leaf gives the Amber Forest; add another Sun and only Leaf remains, which turns everything into the Jade Forest.
- Sky rings (empty loops) act as bridges between distant islands. Unweaving a middle island from the chart splits the group and changes the seed combinations.
- Star Crossing: connected land reverses gravity. While the plane rises or stays at the ceiling, **sea time stops**. Leaving the land lets the plane sink and time run again. Temporarily unweave a bridge (★ in the chart), then collect 3 stars per resulting shore within 10 s of sea time. Clearing everything unlocks night flight.

## Isles: 3. Game design & direction
- **Core loop**: explore → circle seeds → an island grows (a cubic ease-out with a wobble on `scale.y`) → the biome theme, announcement and chime play → link or unlink islands to steer the XOR mask → fill the 8-entry catalog (`themes[0..7]`). Biome index = **XOR of the seed bits** in the connected component (`sun=1, leaf=2, bloom=4`), so `7` = 虹鯨の庭 (Rainbow Whale Garden, where a whale orbits the island) and `0` = 月白の砂洲 (moon-white sandbar, "two of each, everything vanished").
- **Puzzle depth from a tiny rule**: parity. You reach mask 0 by pairing identical seeds, and mask 3, 5 or 6 by pairing seeds of different types. The `mission()` text gives step-by-step goals ("connect sun, leaf and bloom to call the rainbow whale", "pair the same colours to erase them all", "keep all 8 at once: n / 8").
- **Thread mechanic** (`flight.ts`): the trail keeps the most recent 118 m (`threadLength`). A loop closes when the new segment crosses an older segment at least 11 m back along the path, or comes within 1.07 m of it. A loop needs area ≥ 9 m² and must either contain seeds or touch an existing island. Otherwise the game shows "EMPTY LOOP".
- **World**: infinite and deterministic. An integer hash `noise(key,x,z)` drives a jittered grid of "currents" with 5 climate regions, each with its own water/sky colors and favourite seed. Decorative reefs (`beacon`/`mill`/`grove`/`arch`) sit on a 48 m chunk grid, and seeds on a 16 m jittered grid (avoiding reefs). Home (0,0) always has the same three seeds and four landmarks, so every sea starts the same way.
- **Star Crossing**: `courses(s)` finds, for each island, how many separate shores its removal would create (a flood fill with the cut island pre-marked as visited). Each shore gets 3 stars orbiting it at constant arc-length speed. Stars above linked land sit at `ceiling` height. Clock rule: `if (!f.lifted) run.elapsed += step`.
- **Camera**: top-down-ish and eased. `zoom` goes 0 (idle close-up) → 1 (active) → 1.52 (wide, V). During a race it frames the whole course and pans only when the glider leaves the frame. While the player is drawing, the camera freezes so screen-to-world picking stays stable.
- **Art direction**: soft pastel "paper diorama". Faceted `spindle`/`orb` primitives, a shader ocean with value-noise wave banks, a sun glint and distance fog. A horizon ring of low-poly hills, clouds and birds follows the camera. Night mode adds a starfield and crescent moon in the sky shader. Each region cross-fades its palette (`lerp` with `1-exp(-dt*0.87)`).
- **Audio** (`sound.ts`): a "chime" voice made of 3 inharmonic partials (`[1, 2.006, 3.01]`), a melody `sing(mask)` built from the seed bits, an ambient chime every 1.71 s, and looping filtered noise whose cutoff swells with motion.
- **UI**: HTML overlays with a 2D-canvas radar and chart (`map.ts`) and a `<dialog>` with intro/map/catalog sections. Announcements use the Web Animations API. Saves go to localStorage per sea (`woven-tides.1.<key>`): on `pagehide`, and every 3 s after movement.

## Isles: 4. Architecture

| Module | Role |
| --- | --- |
| `world.ts` | Pure model: `Sea`, `Island`, `Seed`; `themes`, `regions`; `noise()` hash; `regionAt`, `reefs`, `seedsNear`; geometry (`contains` point-in-polygon, `crossing` segment intersection, `measure` shoelace area/centroid); `resonate` (link graph + XOR); `weave`, `dissolve`, `component`, `count` |
| `flight.ts` | `Flight` state, `fly()` (sub-stepped movement along keys or route, which records the trail), `record()` loop detection, `inField()` updraft test, `rise()` gravity, `circle()` auto-orbit route, `cut()` |
| `stars.ts` | Race mode: `courses()`, `bestCourse()`, `orbit()` arc-length sampling, `practice(3|6|9)`, `begin()` (simulates the cut on a **copy** of the sea), `advance()` with 1/60 substeps |
| `view.ts` | Three.js scene; chunked streaming of reefs, seeds and island gardens; seed "blossom" billboards; thread strokes; star sprites; camera; `at()` screen→plane, `pick()`/`pickStar()` screen-space picking |
| `ocean.ts` | Water and sky `ShaderMaterial`s, horizon hills, clouds, birds; `glider()` and `whale()` meshes |
| `scenery.ts` | `spindle`/`orb` primitives; `tree` (8 biome variants), `house`, `tower` (lighthouse or windmill with a named `'rotor'`), `reef`, `garden(island)` (triangulates the drawn outline with `T.ShapeUtils.triangulateShape` and scatters trees inside it) |
| `lights.ts` | `starlight` (a folded 5-point star), `sparks`, `updraft` (translucent walls + chevrons around linked islands) |
| `map.ts` | Canvas-2D `paint()` for the minimap (clipped circle with compass ticks) and the full chart |
| `sound.ts` | `Chimes` |
| `main.ts` | Glue: restore/save, `onClose` announcements, `unweave`, race lifecycle (`play`/`leave`/`finish`), pointer drag-vs-tap, keyboard, `frame()` |

**Main loop**: a variable `dt` (clamped to 0.08 s). In free flight it calls `fly(f, s, dt, dir, boost, onClose)`. In a race it calls `advance(run, dt, …)`, which sub-steps internally at 1/60. It then runs `renderer.draw(...)` and throttles HUD/radar updates to every 0.13 s.

## Isles: 5. Key techniques with code

**1. XOR biome resonance over a link graph.** Islands link only if their coastlines actually cross (nested islands don't). Each connected component XORs its seed bits into a mask, and `found` is a bitset of discovered masks.
```ts
// src/isles/world.ts
export function resonate(s: Sea) {
  s.links.clear()
  for (const a of s.islands) {
    const near: Island[] = []
    for (const [b, neighbours] of s.links) {
      if (!linked(a, b)) continue
      neighbours.push(a)
      near.push(b)
    }
    s.links.set(a, near)
  }
  const visited = new Set<Island>()
  let changed = 0
  for (const first of s.islands) {
    if (visited.has(first)) continue
    const group = component(s, first, visited)
    let mask = 0
    for (const island of group) for (const seed of island.seeds) mask ^= seed.bit
    for (const island of group) {
      if (island.biome !== -1 && island.biome !== mask) changed++
      island.group = first.id
      island.biome = mask
    }
    s.found |= 1 << mask
  }
  return changed
}
```

**2. Loop closure from a flown trail.** The code walks backwards along the trail, skipping the last 11 m so it can't self-close, and checks segment intersection (or proximity). The loop becomes `[intersection, ...rest]`.
```ts
// src/isles/flight.ts
function record(f: Flight, s: Sea, onClose: (change: Change | null) => void) {
  const end = f.pos
  const path = f.trail
  const prev = path[path.length - 1]
  const segment = length(prev, end)
  if (segment < 0.48) return
  let back = segment
  for (let i = path.length - 2; i >= 0; i--) {
    const a = path[i], b = path[i + 1]
    back += length(a, b)
    if (back < 11) continue
    const point = crossing(prev, end, a, b) ?? (length(end, a) < 1.07 ? a : null)
    if (!point) continue
    const loop = [point, ...path.slice(i + 1)]
    if (measure(loop).area < 9) continue
    const result = weave(s, loop)
    cut(f)
    onClose(result)
    return
  }
  path.push(end)
  f.distance += segment
  while (f.distance > threadLength && path.length > 1) {
    f.distance -= length(path[0], path[1])
    path.shift()
  }
}
```
`fly()` moves in chunks of at most 0.32 m, so even a boosted plane at low frame rates can't skip a crossing.

**3. A deterministic infinite world from an integer hash.** There is no stored world data: seeds, reefs and regions are pure functions of `(key, i, j)`. Only the player's islands are saved.
```ts
// src/isles/world.ts
export function noise(key: number, x: number, z: number) {
  let h = key ^ Math.imul(x, 0x1f1f1f1f) ^ Math.imul(z, 0x41c64e6d)
  h = Math.imul(h ^ (h >>> 16), 0x7feb352d)
  h = Math.imul(h ^ (h >>> 15), 0x846ca68b)
  return ((h ^ (h >>> 16)) >>> 0) / 4294967296
}
// seedsNear(): one seed per 16 m cell, jittered, skipped near reefs; the bit is biased toward the region's favourite
const x = (i + 0.18 + 0.64 * noise(s.key + 21, i, j)) * 16,
  z = (j + 0.18 + 0.64 * noise(s.key + 22, i, j)) * 16
```
Distinct salts (`key + 21`, `+22`, `+88`…) give each property its own independent stream.

**4. Field-gated gravity and time.** Linked land reverses gravity, and the race clock runs only while the plane is outside the field. A damped vertical velocity gives a floaty feel.
```ts
// src/isles/flight.ts
function rise(f: Flight, s: Sea, dt: number) {
  f.lifted = inField(s, f.pos)
  const gravity = f.lifted ? 30 : -30
  f.vertical = (f.vertical + gravity * dt) / (1 + 2.2 * dt)
  f.height += f.vertical * dt
  if (f.height >= ceiling || f.height <= cruise) {
    f.height = Math.min(ceiling, Math.max(cruise, f.height))
    f.vertical = 0
  }
}
// src/isles/stars.ts (advance)
fly(f, run.sea, step, dir, boost)
if (!f.lifted) run.elapsed = Math.min(duration, run.elapsed + step)
```
`inField()` also counts a 1.4 m band along the coastline, so "flying along a coast stays in the field".

**5. Constant-speed orbit on hand-drawn polygons.** Cumulative arc lengths are precomputed, and stars are sampled by distance rather than by vertex index.
```ts
// src/isles/stars.ts
export function orbit(star: Star, t: number) {
  const { path, distances, offset } = star
  const perimeter = distances[path.length]
  const d = (offset + t * Math.min(3.6, perimeter / 11) + perimeter) % perimeter
  let i = 0
  while (i + 1 < path.length && distances[i + 1] <= d) i++
  return along(
    path[i],
    path[(i + 1) % path.length],
    (d - distances[i]) / (distances[i + 1] - distances[i] || 1),
  )
}
```

**6. "What-if" simulation on a copy.** A race previews the effect of unweaving an island without touching the save.
```ts
// src/isles/stars.ts
export function begin(course: Course): Run {
  const original = course.source
  // Paths and seeds are immutable. Simulate the cut on a copy, never on the save.
  const s = sea(original.key)
  s.islands = original.islands.map((a) => ({ ...a }))
  s.taken = new Set(original.taken)
  dissolve(s, s.islands.find((a) => a.id === course.island.id)!)
  // ...3 stars per shore; height = ceiling if that shore is still linked
}
```
`courses()` pre-marks the cut island as visited and flood-fills from each neighbour, so a second bridge correctly keeps two shores as one.

**7. A shader ocean with value noise, glint and distance haze.** The sea plane follows the camera, and world-space `vPos.xz` keeps the pattern fixed in place.
```glsl
// src/isles/ocean.ts (fragment, excerpt)
float banks=noise(p*.054+t*.04)+noise(p*.174-t*.09)*.19;
vec3 c=mix(low,high,smoothstep(.06,.94,banks));
float wave=noise(p*vec2(.46,2.3)+vec2(t,t*.6))*.55+.45*noise(p*vec2(.78,3.8)+vec2(-t,t*.76));
float glint=pow(max(0.,dot(normalize(vec3(-.55,-.32,-1.)),dir)),16.);
c+=vec3(.12,.25,.25)*(wave-.4);
c+=vec3(.62,.68,.62)*smoothstep(.79-glint*.12,.85-glint*.086,wave)*(.45+.6*glint);
c=mix(c,vec3(.41,.79,.89),smoothstep(48.,167.,d));
c=mix(c,vec3(.89,.98,.97),smoothstep(155.,316.,d));
```
`low`, `high` and `heavens` uniforms cross-fade to the current `regionAt()` palette, and `night` blends to an ink palette.

**8. Islands from player-drawn outlines.** The outline is triangulated with `ShapeUtils`, extruded as a cliff band, and props are scattered with rejection sampling via `contains()`. The prop count scales with `radius²` and is capped at 550.
```ts
// src/isles/scenery.ts (garden)
const outline = path.map((q) => new T.Vector2(q.x, q.z))
const tris = T.ShapeUtils.triangulateShape(outline, [])
for (const tri of tris) {
  const [a, d, e] = tri.map((i) => path[i])
  b.tri([a.x, base, a.z], [d.x, base, d.z], [e.x, base, e.z], mix(p.grass, white, rand() * 0.078))
}
// ...
for (let j = 0; j < Math.min(550, spread * spread * 2.6); j++) {
  const x = (rand() - 0.5) * spread * 2, z = (rand() - 0.5) * spread * 2
  if (!contains(path, { x, z }) || Math.hypot(x - main.x, z - main.z) < 1.34) continue
  if (rand() < 0.22) tree(b, x, base, z, 1.45 + rand() * 2.03, island.biome, rand)
  else orb(b, x, base + 0.09, z, 0.09 + rand() * 0.17, rand() < 0.37 ? white : p.accent)
}
```
In `view.ts`, the player's glider renders with `depthTest = false` and `renderOrder = 5`, so it stays readable when it passes behind trees.

---

# Vow (灰燼の誓約 ｜ Vow of Cinders)

## Vow: 1. At a glance

| | |
| --- | --- |
| Genre | Isometric 3D hack-and-slash action RPG (Diablo/Hades-like room runs), 9 rooms per loop, NG+ loops |
| Pitch | A gold-crowned knight crosses 3 cathedrals with 3 chambers each. Every hit **marks** enemies. A marked enemy that dies leaves a 6 s ember on the ground. **Ash Burial (灰葬)** detonates all marks and embers at once, and overlapping blasts stack on the same enemy. "Where you killed becomes your next attack." |
| Entry | `vow/index.html` → `src/vow/main.ts` |
| Controls | WASD/arrows or click ground to move; hold J or click an enemy for the auto-approach combo (3rd hit spins); K or right-click Ash Burial; E Frost Ring; Space dodge (a perfect dodge gives 3 marks); Q flask (+47 % HP); R melee/ranged toggle (after Meteor Shower); T skill tree; M map; I gear; Esc pause. Touch: virtual joystick and ability buttons |
| LOC | main 797, battle 669, render 474, chapel 467, figures 300, forge 203, types 177, music 119, loot 115, skills 82, dungeon 67; style.css 1127 |

## Vow: 2. Prompt / design doc (`docs/vow-design.md`, Japanese)
This is the only real design doc in the repo, and it is written like a player-facing GDD. Key lines, translated:
- Hook (bold in the doc): **"Where you killed becomes your next attack."** The doc frames the central decision as: kill a hollow at the gate, fire stays on the floor, a guard comes from behind. Do you fire Ash Burial now, or draw them one step closer?
- **The loop of one fight**: 1) *Carve*: normal attacks put up to 3 marks on an enemy. 2) *Gather*: a marked enemy that dies leaves a 6 s ember; lure the next pack onto it and freeze them with Frost Ring. 3) *Burn*: Ash Burial consumes every mark and ember, with a cooldown of 1.65 s. 4) *Counter*: dodging exactly as the telegraph circle fills puts 3 marks on the attacker and restores 14 spirit.
- **Same button, different feel** (melee vs Meteor Shower): melee stops combat for **36 ms on hit, 51 ms on a multi-hit, 86 ms on the third strike, and never on a whiff**. Meteor volleys of 3/3/5 homing shots spread across enemies or focus a single one, and never hitstop.
- **Three skill trees** (燼火 Ember, 霜星 Frost-star, 影刃 Shadow-blade). Each has 1 root, 2 branches, and 2 capstones of which only one can be chosen. 8 picks per run. A table gives the fantasy and the tactical change for each branch (for example, Pyre widens the blast radius from 2.95 m to 4 m and leaves fire for 3 s, so "place fire in their path, then back off").
- **Map**: a mermaid flowchart: act entrance (2 waves) → blessing → fork: **Crypt** (narrow 9.2 m aisle with sarcophagi; elites drop rare+ blades; *blocks boss reinforcements*) or **Spire** (open plaza, star-seers, 3 one-use healing fountains; elites drop rings; *halves boss volleys and stops ground eruptions*) → act boss (enrages once at 50 % HP: telegraphs 22 % shorter, summons adds unless Crypt was taken). 2³ = 8 possible paths.
- **"What each enemy teaches"**: a table of tells and answers. Hollow: fast, small circle, your first ember. Guard: wide frontal telegraph, slip behind it. Seer: purple dotted line, sidestep or freeze it. Gol: a two-stage shockwave along the slam line, escape sideways. Sera: fan plus falling stars, escape forward or back. Vald: a circle, then 4 delayed eruptions, find the gap.
- **Failure & retry**: passing a gate heals 22 % of max HP and autosaves at the next room's entrance. Death restarts that room with full HP and 2 flasks. Winning the final fight carries level and gear into the next loop with a new seed and tougher enemies.

## Vow: 3. Game design & direction
- **Combat economy**: spirit (`soul`, 0–100) regenerates at 2.6/s, +7 per melee hit, +2 per missile hit, +5 per kill and +14 per perfect dodge. Frost costs 45 (25 with `ice`) and has a 4.5 s cooldown. Ash Burial is gated by its own cooldown (`burst`, 1.65 s, or 0.55 s with `harvest` when embers were used). Flasks: max 3, +1 every 14 kills and on each room transition.
- **Ash Burial math** (`ignite`): every enemy takes `min(weight, 9) × damage × blast`, where `weight` sums `0.68 + 0.78×marks` over every hot spot within `radius + 0.27×size`. That is the stacking the doc describes. A "n 連鎖" (n-chain) text pops up when more than 2 marks are consumed.
- **Telegraphs**: each enemy attack creates a `Warning` (circle or line) with a `duration` (claw 0.57, volley 0.91, slam 0.94, stars 1.15, nova 1.22 s; ×0.78 when enraged). It resolves when the warning reaches 0. Bosses cycle per-act move lists (`[['slam','nova','slam','stars'], …]`) and add **echo omens** at the cast location ("so a planned escape stays safe"). From act II, the floor also erupts under the player every 4.6 s (3.3 s in act III).
- **Perfect dodge**: `roll` lasts 0.31 s with 0.39 s of i-frames. If an attack resolves while the roll is between 0.1 and 0.31 s and the circle covers the roll's **origin**, the hit is routed into `hurt()`, which during invincibility converts it into a parry (3 marks, +14 spirit, and an optional `reaper` counter).
- **Loot**: 3 slots (blade/mail/seal) and 4 rarities (鉄 iron / 魔法 magic / 希少 rare / 伝説 legendary, colors `inks`). Each rank adds an affix (critical, haste, drain). Items are auto-equipped if `quality()` is higher, and the bag keeps the top 15. Route-dependent elite drops. XP curve: `level = floor(sqrt(xp/25)) + 1`.
- **Waves**: normal rooms have 2 waves. The second spawns 1.1 s after the first is cleared, in a ring around the arena, and always includes an elite. Spawning in place emits a `seal` effect.
- **Game feel**: hitstop is handled in the frame loop and freezes only the sim clock, while input sampling and VFX keep running. Camera shake is set by events (`wound` 0.19, crit/ember/ash 0.105). A red vignette shows on hit or below 30 % HP. Hit flash and frozen tint are shader uniforms. Damage numbers jitter sideways and rise.
- **Camera**: a fixed-angle high 3/4 view (`fov 40`), following with `1-exp(-11dt)`. It pulls back (`far`) when a boss is ahead of the player. Portrait screens get a higher camera (`high`).
- **Art direction**: dark gothic. A custom faceted `ShaderMaterial` (`solid()` in `forge.ts`) computes flat normals with `dFdx/dFdy`, plus rim light, warm brazier light from 4 fixed corners, a hero "lamp" falloff, per-voxel grit noise, and darkness beyond 13–24 m from the hero. The floor is a 1280² canvas texture of cracked flagstones (`mosaic`). Fire is additive sprites flickering via `scale.y`. Each act changes palette (`flames = ['#ff691e','#51caff','#ff3922']`, `skies`). The exit portcullis sinks when the room is cleared.
- **VFX layer**: everything 2D (telegraph rings projected onto the floor, slash arcs, flares, missile trails, health bars, ♦ mark pips, loot beams and labels) is drawn each frame on a **separate 2D canvas overlay** (`#fx`), using `project()` from world to screen.
- **Audio** (`music.ts`): a drone (root plus a fifth, 4 s triangle notes) stepping every 0.54 s through `[55, 55, 65.41, 51.91]`, a low pulse, and noise sweeps. SFX per `Pulse` type (for example, `hitstop` plays a thump whose volume is ∝ the hitstop size).

## Vow: 4. Architecture

| Module | Role |
| --- | --- |
| `types.ts` | All data types: `Foe`, `Warning`, `Hero`, `Item`, `Trait`, `Tree`, `Save`, `Battle` (= Save + runtime), `Input`, `Effect`/`Pulse` |
| `battle.ts` | Pure sim at 60 Hz: `enter(save)`, `tick(b, input, dt)`, `pilot` (player), `foeTurn`/`attack` (AI and telegraphs), `strike`/`salvo`/`missiles`, `ignite`, `frost`, `hurt`, `damage`, `fields`, `wave`, `choose`, `pickRoute`, `nextHall`, `ascend`, `save` |
| `dungeon.ts` | Layout math: `hall(seed, depth)` positions rooms 25 m apart along −Z; `inside`/`walk`/`confine` octagonal arena collision (narrow aisle for the crypt); `routes`, `itinerary`, `branch`, `arena` |
| `loot.ts` | `fresh(seed)`, `stats(save)`, `level`/`needed`, `rollItem`, `collect` (auto-equip), `equip`, `refresh` |
| `skills.ts` | `traits` table `[name, desc, icon]`; `trees`; `branches(learned)` → node states `learned/open/locked/sealed`; `options()` |
| `forge.ts` | `Forge extends Batch` (`band`, `ball`, `rod`); the shared `uniforms`; `solid()` faceted shader; `glow()` additive sprite; `shadow()`; `dispose()` |
| `figures.ts` | `figure(kind, act, elite)` → `{root, pose(face, walk, t, action, combo, roll, flash, frozen)}` for knight, hollow, seer, guard and lord (crowns, antlers, halos per act) |
| `chapel.ts` | `chapel(seed, index, narrow)`: floor mosaic, braziers, columns, sarcophagi, act-specific crystals or spikes, the exit arch and portcullis |
| `render.ts` | Three.js scene + 2D overlay; `draw(b, dt, hover, cursor)`; `push(effect)`; `pick` (screen→foe); `ground` (screen→floor) |
| `music.ts` | `Music` |
| `main.ts` | DOM UI (modal dialog builder, skill tree, gear, atlas), input mapping (keys, mouse click-to-move/attack, touch joystick), save slot `vow-of-cinders.save.1`, the frame loop with hitstop |

**Main loop** (`frame` in `main.ts`): `controls(b)` turns keys, destination, focus and joystick into `Input`. A fixed **1/60 s accumulator** calls `tick()`. After each tick it scans the new `b.events` for `hitstop` and sets `freeze`. While `freeze > 0` the accumulator doesn't advance, but `view.draw` still runs every frame. Then events are drained into `view.push` and `audio.sound`, the HUD is throttled to 70 ms, and phases `choice`/`fallen`/`victory` open the modals.

**State**: a single `Battle` object. `Save` is a strict subset (`save(b)` copies only the persistent fields), so checkpointing at a room entrance is just `JSON.stringify(save(b))`. Phases: `'ready' | 'fight' | 'clear' | 'choice' | 'route' | 'fallen' | 'victory'`. `ready` waits for the first input, so a room never starts while the player is in a menu.

## Vow: 5. Key techniques with code

**1. Hitstop emitted as an event, applied by the loop.** The sim stays pure: it just emits `hitstop` with a size in seconds. The loop pauses only the sim clock.
```ts
// src/vow/battle.ts (strike)
if (hits) emit(b, p, 'hitstop', finisher ? 0.086 : hits > 1 ? 0.051 : 0.036)

// src/vow/main.ts (frame)
// Keep sampling inputs and showing hit sparks while the combat clock is stopped.
const heldTime = Math.min(freeze, dt)
freeze -= heldTime
buffer += dt - heldTime
while (buffer >= 1 / 60) {
  const first = b.events.length
  tick(b, input, 1 / 60)
  for (let i = first; i < b.events.length; i++) {
    const event = b.events[i]
    if (event.type === 'hitstop') freeze = event.size!
  }
  if (b.player.pending) queued = false
  clearActions()
  buffer -= 1 / 60
  if (freeze > 0) {
    buffer = 0
    break
  }
  // ...room change handling
}
```
`render.push` also turns the hitstop size into camera shake (`shake = size * 2.1`).

**2. Mark → ember → detonate with stacking weights.** This is the signature mechanic in about 25 lines.
```ts
// src/vow/battle.ts
function ignite(b: Battle) {
  const p = b.player
  const hot = [...b.ash, ...b.foes.filter((f) => f.marks && f.hp > 0)].map((f) => ({
    x: f.x, z: f.z, marks: f.marks,
  }))
  if (!hot.length || p.burst > 0) return
  p.burst = b.ash.length && b.traits.includes('harvest') ? 0.55 : 1.65
  b.ash = []
  for (const f of b.foes) f.marks = 0
  const radius = b.traits.includes('inferno') ? 4 : 2.95
  const marks = hot.reduce((sum, f) => sum + f.marks, 0)
  if (b.traits.includes('leech')) p.hp = Math.min(b.stats.hp, p.hp + marks * 2)
  for (const q of hot) {
    emit(b, q, 'ember', radius)
    if (b.traits.includes('pyre')) b.fields.push({ x: q.x, z: q.z, type: 'pyre', left: 3, radius: 2.6 })
  }
  emit(b, p, 'rain', 2, marks > 2 ? marks + ' 連鎖' : undefined)
  for (const f of b.foes) {
    let weight = 0
    for (const q of hot) if (dist(q, f) < radius + 0.27 * f.size) weight += 0.68 + 0.78 * q.marks
    if (weight > 0) damage(b, f, Math.min(weight, 9) * b.stats.damage * b.stats.blast, 0, 0.26)
  }
}
// in damage(): on death  -> if (f.marks) b.ash.push({ x: f.x, z: f.z, marks: f.marks, life: 6 })
```
Traits are plain string checks (`b.traits.includes('inferno')`) scattered through the sim. That keeps the code simple, and every trait stays easy to find with grep.

**3. Telegraphed attacks with planned-escape echoes.** An attack is a `signal` on the foe that counts down. The boss's extra impacts are queued as `omens` aimed at the cast location rather than at the player's current position.
```ts
// src/vow/battle.ts (attack)
f.signal = { x: target.x, z: target.z, type, radius, angle, duration, left: duration }
if (boss) {
  // Secondary impacts target the cast location, so a planned escape stays safe.
  const echo = (where: Point, r: number, delay: number) => {
    const span = duration + delay
    b.omens.push({ x: where.x, z: where.z, radius: r, angle, type, left: span, duration: span })
  }
  if (b.depth === 2 && type === 'slam') {
    echo(step(f, angle, 6.7), 2.3, 0.25)
    echo(step(f, angle, 9.5), 1.9, 0.45)
  }
  if (b.depth === 5 && type === 'stars') {
    for (const side of [-1, 1]) echo(step(target, angle + (side * Math.PI) / 2, 3.8), 2, 0.18)
  }
  if (b.depth === 8 && type === 'nova') {
    for (let i = 0; i < 4; i++) echo(step(f, angle + (i * tau) / 4, 5.9), 2.35, 0.51)
  }
}
```
The renderer draws two rings per warning: the full radius, and a fill growing with `1 - left/duration`. When the fill reaches the edge, the attack lands. That is the "circle fills" timing cue for the perfect dodge.

**4. Perfect dodge via the roll origin plus i-frames.**
```ts
// src/vow/battle.ts (foeTurn, on signal resolve)
const dodged = p.roll > 0 && p.roll < 0.31 && p.roll > 0.1 && dist(a, p.origin) < a.radius + 0.23
if (dodged || dist(a, p) < a.radius + 0.23)
  hurt(b, (boss ? 36 : f.kind === 'guard' ? 21 : 11) * power, f)

// hurt(): while invincible, a hit during a roll becomes a parry
if (p.invincible > 0) {
  if (p.roll > 0 && by) {
    by.marks = 3
    p.soul = Math.min(100, p.soul + 14)
    emit(b, p, 'parry', 1.7, '見切り')
    if (b.traits.includes('reaper')) { p.cooldown = 0; damage(b, by, b.stats.damage * 2) }
  }
  return
}
```

**5. Homing volleys on quadratic Bézier curves.** Missiles fan out using a perpendicular control point. If the target dies, a missile retargets to the nearest living foe within 5 m, and the curve is re-evaluated each tick against the target's live position.
```ts
// src/vow/battle.ts
const spread = (i - (count - 1) / 2) * (finisher ? 2.65 : 3.45)
const bend = step(p, p.face + Math.PI / 2, spread)
b.missiles.push({
  ...origin, origin,
  bend: step(bend, dir(p, f), d * 0.35),
  target: f.id, time: 0,
  duration: 0.15 + d / 29 + i * 0.039,
  power: 0.34 * b.stats.damage, trail: [origin],
})
// missiles():
const target =
  b.foes.find((f) => f.id === m.target && f.hp > 0) ?? b.foes.find((f) => f.hp > 0 && dist(f, m) < 5)
if (!target) return false
const t = Math.min(1, m.time / m.duration)
for (const k of ['x', 'z'] as const)
  m[k] = (1 - t) ** 2 * m.origin[k] + 2 * t * (1 - t) * m.bend[k] + t * t * target[k]
```
In the overlay, missile height is faked as `1.02 + 0.82·sin(π·t/duration)`, which gives the shots an arc without simulating 3D.

**6. A skill tree as data plus a state derivation.** This needs about 30 lines and no UI framework.
```ts
// src/vow/skills.ts
// Each path needs its parent. The final vow excludes only its sibling final vow.
export function branches(learned: Trait[]) {
  return trees.flatMap((tree) => {
    const [left, right] = tree.paths
    const node = (key: Trait, parent?: Trait, rival?: Trait) => ({
      key, tree, parent, rival,
      state: learned.includes(key)
        ? 'learned'
        : rival && learned.includes(rival)
          ? 'sealed'
          : parent && !learned.includes(parent)
            ? 'locked'
            : 'open',
    })
    return [
      node(tree.root),
      node(left[0], tree.root),
      node(right[0], tree.root),
      node(left[1], left[0], right[1]),
      node(right[1], right[0], left[1]),
    ]
  })
}
export function options(learned: Trait[]) {
  return branches(learned).filter((n) => n.state === 'open').map((n) => n.key)
}
```
After a room is cleared, `b.offers = options(b.traits)` offers *every* open node rather than a random 3.

**7. The faceted "forge" shader: flat normals from screen-space derivatives.** No normal attribute is needed, and one material lights the whole scene with fake lights.
```glsl
// src/vow/forge.ts (solid() fragment, excerpt)
vec3 n=normalize(cross(dFdx(vPos),dFdy(vPos)));
vec3 e=normalize(cameraPosition-vPos);
vec3 light=normalize(vec3(-.56,.79,-.32));
float rim=pow(1.-abs(dot(n,e)),3.);
vec3 d=vPos-centre;
vec3 t=vec3(abs(d.x)-7.55,d.y-1.75,abs(d.z)-5.65);       // 4 mirrored brazier positions
float warm=(1.1+.13*sin(clock*8.7+d.z*.36))/(.66+dot(t,t)*.19);
float lamp=1./(1.+.32*distance(vPos,hero));
float grit=hash(floor(vPos*22.))-.5;
vec3 c=vColor*(.34+actor*.29 + sky*(.14+.65*max(0.,dot(n,light)))+warm*flame*.94+lamp*vec3(.39,.24,.08));
c=mix(c,vec3(.42,.82,1.),ice*.65);
c+=vec3(1.,.75,.48)*flash;
c=mix(c,vec3(.057,.061,.084),smoothstep(13.,24.,length(vPos-hero))*.91);
```
The `uniforms` object is shared by reference across every material, so updating `uniforms.hero` and `uniforms.clock` once per frame relights the whole scene. Per-actor `flash` and `ice` uniforms are spread in separately.

**8. A pure-data checkpoint and NG+.** `Battle = Save & runtime`. Room transitions rebuild the battle from the save and keep only selected carry-over values.
```ts
// src/vow/battle.ts
export function nextHall(b: Battle) {
  if (b.phase !== 'clear' || b.depth >= 8) return
  const next = enter({ ...b, depth: b.depth + 1 })
  next.player.hp = Math.min(next.stats.hp, b.player.hp + Math.round(next.stats.hp * 0.22))
  next.player.soul = Math.max(50, b.player.soul)
  next.player.flasks = Math.min(3, b.player.flasks + 1)
  Object.assign(b, next)
}
export function ascend(b: Battle) {
  return enter({
    ...save(b), seed: b.seed + 37, depth: 0, loop: b.loop + 1,
    traits: [], routes: [], ranged: false,
  })
}
```
`enter()` seeds a fresh RNG with `seed + depth*919 + loop*10013`, so a retried room replays the same encounter. Enemy HP scales by `(1 + tier*0.22) × (1 + loop*0.85)`, and incoming damage by `(1 + loop*0.25)`.

---

## Reusable patterns & lessons (across all three)

1. **Split the sim from the view.** Each game has a pure `advance`/`tick`/`fly` over a plain data object, which presentation reaches only through an `emit(event)` channel or an `events[]` array. That makes it possible to (a) run headless bots in `node --test`, (b) build ghosts and replays, (c) add hitstop without touching game logic, and (d) drive audio, particles and toasts from one event stream.
2. **Use a fixed timestep plus an accumulator and clamp `dt`.** POWDER RUSH steps at 120 Hz (`dt ≤ 0.1`), Vow at 60 Hz (`dt ≤ 0.085`), and Isles races sub-step at 1/60. Single-shot inputs (jump, dash, burst) are latched and cleared after each sim step, so a tap is never lost and never counted twice.
3. **Get determinism from seeded generators.** POWDER RUSH uses an LCG `random(seed)` (in `game.ts`, imported by the other two games). Isles uses an integer avalanche hash `noise(key, i, j)` with per-property salts, which gives infinite worlds with no storage. Saves contain only player-made data and seeds.
4. **Write bot playthroughs as balance tests.** A bot finishing every course in GOLD with zero crashes, finishing all 9 Vow halls, or reaching all 8 biomes using only taps turns "is this beatable / does this feel fair" into CI. Copy this whenever you generate a game.
5. **Build everything procedurally with one vertex-color `Batch`.** Every prop is `tri`/`quad`/`box` into flat arrays, giving **one mesh and one draw call** per chunk or actor. Faces are tinted by hand (light top, dark side) instead of lit. Vow extends this as `Forge` with `band`, `ball` and `rod` (tapered n-gon prisms), which covers knights, columns and braziers.
6. **Ease with `lerp(a, b, 1 - Math.exp(-dt * k))`** for camera, FOV, wind, palette cross-fades and night blending. It is frame-rate independent and appears in all three games.
7. **Budget the pixel ratio** with `Math.min(devicePixelRatio, 1.7–1.75, Math.sqrt(budget / (w*h)))`, which keeps 4K and mobile performance sane.
8. **Use a 2D canvas overlay for game-feel VFX** (Vow): projected rings, arcs, flares and damage text are cheap, crisp and easy to iterate on, compared with building 3D VFX meshes.
9. **Synthesize audio with Web Audio**: a short oscillator with exponential ramps (`tone`), filtered noise bursts (`hit`), a look-ahead sequencer (`while (nextBeat < now + 0.12)`), and an ambient noise bed whose gain follows speed. The `AudioContext` is created lazily on the first gesture (`unlock()`/`open()`), and mute fades the master gain with `setTargetAtTime`.
10. **Use a single `<dialog>` for every menu**, with `showModal()`, `oncancel` routing Esc, focus on the first button, and `panel.open` gating input and the sim. Pause on `blur` and `visibilitychange`.
11. **Make onboarding contextual**: tips keyed to position or state (POWDER RUSH by distance, Isles `mission()`, Vow `hint` by phase and resources), with separate keyboard and touch wording (`matchMedia('(pointer:coarse)')`).
12. **Treat readability as a design rule**: the player glider ignores depth (`depthTest=false`); telegraphs fill up toward impact; bolt lines lerp between lanes to show the racing line; marks appear as ♦ pips above enemies; the Ash Burial button shows `♦n` and a ready state.
13. **Write design docs that state decisions.** `docs/vow-design.md` describes each mechanic as a player decision ("fire now, or draw them one more step?") and adds a per-enemy "what it teaches" table. It is a good template to hand an AI before it codes.
14. **Ship a single-file offline build** by inlining JS, CSS, fonts and images as `data:` URLs, and fail the build if any external asset reference is left. Then e2e-test it with the network turned off.

## Weak spots / gotchas

- **Replay determinism relies on `Math.sin`/`Math.sqrt` matching across engines.** `center()` and the airtime math use transcendental functions, and the ECMAScript spec doesn't require `Math.sin` to be bit-exact across browsers. A ghost recorded in Chrome could drift in Safari or Firefox. The test only checks replay within one Node run.
- **Isles free flight is variable-`dt`.** `fly(f, s, dt, …)` is called with the frame `dt`, which is only chunked spatially (0.32 m). It is fine for a sandbox, but it isn't replayable. Only races sub-step.
- **Vow's save load does no validation.** `checkpoint = JSON.parse(raw)` is trusted as-is, unlike POWDER RUSH's careful `readRecord()`. A corrupt or old save can crash `enter()`. The Isles `restore()` checks only `pos` and `islands` being an array.
- **Main files mix a lot of DOM UI.** `src/vow/main.ts` (797 lines) builds modals with `innerHTML` string concatenation (the data is static, but it's brittle), and the HUD, input, loop and persistence all live there. The sim modules are clean; the glue is not.
- **Allocations per frame**: `rider.pose()` creates new `T.Vector3`s for every limb every frame. The Isles thread outline is **rebuilt as new geometry every frame while moving** (`remove(outline); outline = new T.Group()`). Vow's overlay calls `createRadialGradient` for every flare every frame. This is fine on desktop and a likely source of GC jank on low-end phones.
- **Cross-game coupling**: Isles and Vow import `clamp`, `lerp` and `random` from POWDER RUSH's `src/game.ts`, and `Batch`, `mix` and `color` from `src/landscape.ts`. A refactor of the snowboard game can break the other two.
- **Traits are stringly-typed checks** spread through `battle.ts` (`b.traits.includes('…')` appears in many places). That's easy to read, but adding a trait means editing scattered sites. There is no effect registry.
- **Magic numbers everywhere** (for example `0.68 + 0.78 * marks`, `remaining > 0.59`, `13 + rand() * (i ? 23 : 3)`). The numbers are tuned and tested, but they are rarely named constants. The design doc is the only place they're explained (Vow only).
- **Japanese-only UI.** Labels, toasts and tips are hard-coded Japanese strings in TS and HTML, with no i18n layer. Playwright tests select by Japanese accessible names (`'スタート'`, `'次のコース'`).
- **There is no `vite.config`.** The multi-page build depends on CLI roots (`vite build isles`) and on relative `../src/...` paths in the sub-HTML files. `pack.mjs` uses regexes on the built HTML: it assumes exactly one stylesheet and one module script per page.
- **Hitstop freezes the whole sim**, including enemy missiles and boss timers, which is intended. Because `buffer = 0` on freeze, sub-frame time is dropped, so long sessions drift slightly from wall-clock time (irrelevant here, but it matters if you add timed scoring).
- **`Object.assign(b, next)` in `nextHall`** replaces the battle's contents in place, because the UI holds a reference to `game`. If you copy this pattern, make sure no system caches sub-objects (foes, player) across a room change. `render.ts` handles it by diffing `actors` against `b.foes` every frame.
