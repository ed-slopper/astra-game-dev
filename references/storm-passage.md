# Storm Passage (0xGoldTooth/storm-passage)

## 1. At a glance

| Field | Value |
| --- | --- |
| Genre | Atmospheric sandbox / "vibe" boat sim. You drive with no goals, score or fail state. The draw is the spectacle, plus rare encounters you find while exploring. |
| One-line pitch | Pilot a small orange work boat through a night storm at sea. Lightning lights up the waves, spray tears off the bow, and on rare occasions whales, glowing jellyfish, sunken ruins or a 120 m rogue wave appear. |
| Tech stack | TypeScript 5.9 (strict, ES2022, ESM), **Three.js 0.180 `WebGLRenderer` (WebGL 2)** with hand-written GLSL `ShaderMaterial`s only (no built-in lit materials), Vite 7 build, Web Audio API (fully synthesized, no audio files), Node `--experimental-strip-types` + `node:test` for tests. The only runtime dependency is `three`. |
| Size | 45 source files in `src/`: about 4,120 lines of TS and 944 lines of GLSL. Add `index.html` (490 lines of UI, CSS and loader) and 2 test files (~500 lines). Four JPG textures (sky, spray, foam, metal; ~1.8 MB) plus a cover image. |
| Entry point | `index.html` → `src/main.ts` (`launch()`). In production, `vite.config.ts` inlines everything into a **single self-contained HTML file**. |
| Controls | Desktop: WASD/arrows (W throttle, S slow/reverse, A/D steer). Drag to orbit, wheel to zoom, double-click for pointer-lock free look, R reset view, Space pause, M sound, L lightning, E rare encounters, F fullscreen, H help. URL params: `?lightning=off`, `?event=on/off`, `?controls=touch`. |
| Platforms | Desktop and touch. With `(pointer:coarse)` you get a virtual joystick on the left and a zoom ruler on the right, and two-finger pinch zooms. Lower particle, mesh and resolution budgets apply when `compact`. Respects `prefers-reduced-motion` (disables lightning flashes). |
| License | MIT (© 2026 Heldeneye) |
| Repo | https://github.com/0xGoldTooth/storm-passage (live at storm-passage.pages.dev) |

## 2. Original prompt

`prompt.md` is 87 lines, mostly boilerplate setup. The creative brief and blueprint follow verbatim. The trailing `<details>` block, which holds the fresh-project `npm install` commands and the `package.json`/`tsconfig.json` for a WebGPU starter, is summarized after the block.

```markdown
# Storm Passage — Original Prompt

Build a playable 3D scene in the browser where I can pilot a boat across a raging sea. Let me control the boat with **WASD** and use the **mouse** to look around as I steer.

I want the storm to feel real down to the smallest splash. Vary the height, spacing, and force of the waves so the sea feels unpredictable. When the bow slams into a wave, I want to see water break over the deck and the wind carry away the fine spray. Give the scene strong, high-contrast lighting, with lightning that briefly reveals the shape of the waves in the dark.

Use the WebGPU blueprint as a reference. You have the freedom to change any part of the approach if it makes the result more convincing.

Play it yourself and watch how the boat, water, and light interact from different angles. Keep refining anything that gives away the simulation. Only show me the finished scene when, in your judgment, it's virtually indistinguishable from real footage.

## Original WebGPU blueprint

The following stack and version pins come from the original design brief. For the current WebGL 2 game, follow the [README](README.md).

### Proposed tech stack

| Area | Tools and techniques |
| --- | --- |
| Language and build | TypeScript 5.7.2 in strict mode, ES2022, ES modules, Vite 6.0.5, npm |
| Rendering | Three.js 0.172.0 (`WebGPURenderer`), `@types/three` 0.172.0, WebGPU, WGSL compute shaders, and Three.js Shading Language (TSL) for materials |
| Ocean | JONSWAP wave spectrum, three 256 × 256 inverse FFT grids spanning 280 m, 48 m, and 8 m, and a clipmap mesh that follows the camera |
| Foam and spray | Detect breaking waves from the displacement Jacobian, preserve foam across frames with two alternating buffers, and simulate up to 65,536 spray droplets on the GPU |
| Boat | A procedurally modeled hull with wet PBR materials, 24 buoyancy probes, asynchronous GPU readback, and rigid-body physics for thrust, steering, drag, and stability |
| Lighting and optics | Branching 3D lightning, Fresnel reflections, subsurface scattering through wave crests, lens droplet refraction, automatic exposure, and ACES filmic tone mapping |
| Camera | Mouse orbit and wheel zoom with a level horizon and at least 0.85 m of clearance above the local wave surface |
| Audio | Web Audio API for synthesized wind, hull impacts, and distance-delayed thunder |

### Design goals

- **Ocean** — Layer long swells, steep wind waves, and fine ripples. Let foam linger and disperse after a crest breaks. The blueprint suggests a JONSWAP spectrum and a three-scale inverse FFT.
- **Boat and camera** — Sample the water at multiple points along the hull so the boat pitches, rolls, and recovers with the waves. Let the mouse orbit the boat and the wheel control zoom. Keep the horizon level and the camera above the water.
- **Light and sound** — Reflect the boat's warm lantern on the dark sea. Let lightning shine through thin wave crests and refract through droplets on the lens. Delay the thunder according to the distance of the strike.
- **Performance** — The blueprint targets 60–120 FPS and an initial load time under two seconds, with minimal reliance on large external assets.
```

(Omitted: a collapsed "Original project setup" section containing `npm init`/`npm install three@0.172.0 …`, a sample `package.json` with `dev`/`build`/`preview` scripts, and a strict `tsconfig.json`.)

**How the wording seems to have shaped the result:**

- **"Indistinguishable from real footage" plus "play it yourself… keep refining anything that gives away the simulation."** This explains the code's obsessive, camera-centric polish. Comments like "At a silhouette, one pixel may straddle two surfaces metres apart" (`surface.frag.glsl`) and "A breaking crest can be much thinner than the waterplane" (`vessel.ts`) show fixes for artefacts found by looking at the scene. The film pass (lens droplets, edge AA, grain, auto-exposure) exists because "footage" implies a camera.
- **"You have the freedom to change any part of the approach."** The model dropped WebGPU/WGSL/TSL for WebGL 2 with raw GLSL, and moved the FFT to the **CPU** (128² rather than 256²). That gave it synchronous height queries for buoyancy and the camera with no async GPU readback, plus broad device support. Everything else on the blueprint list is still there in some form: JONSWAP, 3 bands, Jacobian foam, 65,536 droplets, 24 probes, ACES, delayed thunder.
- **"Vary the height, spacing, and force of the waves so the sea feels unpredictable."** This became `Sea.surge`, a slow two-cosine "wave group" envelope that rescales each band, plus the `RogueWave` system: a 121–144 m travelling front at seeded, irregular spacing.
- **"When the bow slams into a wave… water break over the deck and the wind carry away the fine spray."** This produced the dedicated slam detector in `Vessel.step` (`slam`, `impact`, `bowContact`). 28 hull-side spray stations each track their own entry speed, and the spray shader includes wind drag and "windage".
- **"Lightning that briefly reveals the shape of the waves."** `uFlash` and `uBolt` go into every shader as a second light. Waves get a `glint(refl,uBolt,…)` specular term and crest transmission (`scatter *= 1+uFlash*(.72+2.15*curl)`). The game also borrows the idea: some deep strikes `reveal` the underwater ruins.
- **"Reflect the boat's warm lantern on the dark sea."** Several point "floods" (`uDeckL/R`, `uStern`, `uCabin`, plus a searchlight cone `uSearch`) are evaluated analytically in the water, rain, spray and hull shaders. Against the cold blue storm palette they give the image its warm-orange-vs-cold-blue look.

## 3. Game design & direction

- **Core loop:** steer, watch, react. The boat starts already moving (`autoCruise` throttle 0.54 until the player touches thrust). You choose a heading through endless procedural seas and enjoy how the boat rides, slams, and throws spray. There is no score, timer, health, map or objective.
- **Player goal:** self-directed exploration and sightseeing. The README frames it as "Watch for whales and drifting jellyfish beneath the waves. A flash of lightning might reveal the ruins far below."
- **Win/lose/progression:** none. The boat cannot capsize or sink. `Vessel.step` clamps pitch and roll and softly limits separation from and submersion below the waterline ("A full storm group never ejects the hull" is a test). Progression is spatial: the further you sail, the more seeded encounter cells you cross.
- **Encounters/events** (`simulation/encounters.ts`, `ocean/rogue.ts`). All are deterministic from a per-session `seed` and live in **world-space cells that drift with a current**:
  - *Whale*: cells of 770 m at 20 m depth. It swims at 8.7 m/s with a sinusoidal drift and gets a pitch-descending whale "call" in the audio.
  - *Jellyfish swarm*: 540 m cells at 7 m depth, 83–117 instanced glowing bells.
  - *Abyss ruins*: 1,060 m cells at 182 m depth. These are visible **only** while a "deep" lightning strike (15.6% chance, `illuminate`) lights them via `Lightning.reveal`, accompanied by a low-pass "pressure" rumble.
  - *Rogue wave*: a front 121–144 m tall, travelling at 29 m/s, with packets 4,800–8,250 m apart. Its foamy near-vertical face has falling streamers, and spindrift blows off the crest. When it passes, the camera and boat ride it smoothly (`carrier` frame).
  - All four can be toggled together (E key or the settings switch, persisted in `localStorage`).
- **Pacing:** layered timescales.
  - Lightning every 5.2–12.9 s (deep strikes ≥ 9 s).
  - Wave-group surge on a ~20–35 s beat (`cos(t*.177)`, `cos(t*.318)`).
  - Wildlife and ruins only after hundreds of metres of travel. Rogue packets arrive every few minutes depending on course.
  - The first lightning strike is scripted (`first`: azimuth −0.248, 726 m) so the opening frames are dramatic.
- **Difficulty:** none per se. Handling is tuned for feel:
  - Steering authority scales with speed (`steer = clamp(|pace|/7, .155, 1.15)`), and reversing flips the rudder sign.
  - Pitching into a wave face costs momentum (`entryDrag`).
- **Game feel / juice:**
  - Slam impacts spike `impact`, which drives spray bursts and lens wetness (`uAxis.w`, then `Lens.wet`), and triggers paired low/high noise "hits" in audio.
  - Bow spray sheets and droplet clouds, prop wash and diverging Kelvin-like wake arms stamped into a texture, and hull parting/bow-wave displacement in the ocean vertex shader.
  - Small touches: rotating radar, animated windshield wipers whose cleared arc is computed analytically in the glass shader, and rain splashes on deck and sea.
- **Camera** (`simulation/camera.ts` `Chase`):
  - A third-person orbit with damped yaw, tilt and range. It slowly follows the boat heading (`track` damp 4.8), and zoom is logarithmic between 8.8 and 55 m.
  - The horizon stays level: there is no camera roll, and `lookAt` targets a smoothed height.
  - Clearance: it samples sea height at the camera and at 6 points along the line to the boat, then lifts the camera so no wave blocks the view (fast rise, slow fall).
  - FOV widens on portrait aspect ratios.
- **Audio design** (`atmosphere/audio.ts`), 100% procedural:
  - **Beds:** one 6 s white-noise buffer and one brown-noise buffer, run through filters to make rain hiss, wind gusts, stern wash, bow hiss and undertow.
  - **Motor:** five harmonic oscillators.
  - **Thunder:** a crack plus 10 staggered low rumbles, delayed by `distance/343` s and panned to the strike.
  - **Slams:** paired low and high hits.
  - **Whale call:** 3 oscillators.
  - **Spatialization:** stereo panners place sources at bow, stern, sky and below, panned by projecting onto the camera's right vector.
  - **Mixing and lifecycle:** a master compressor acts as limiter. The `AudioContext` is created early but suspended until a gesture (`unlock`).
- **UI/HUD:** deliberately almost none.
  - A full-bleed loading screen shows the cover art, a serif "STORM PASSAGE" title and a thin progress bar fed by streamed texture chunks.
  - In play there is only a gear button with one "Rare encounters" switch and a transient centered `#notice` toast for key feedback and help. The cursor hides after 2 s idle.
  - Accessible: ARIA roles, focus-visible outlines, keyboard-operable zoom slider, `role="application"` canvas with a control description.
- **Art direction & mood:**
  - Night storm, near-monochrome desaturated blue-steel (`mist`: `vec3(.036,.06,.096)`), with cold white-blue lightning (`whiteFlash = vec3(.69,.82,1.)`).
  - Against that, warm incandescent sodium-orange boat lights (`incandescent = vec3(1.,.316,.041)`) and a safety-orange hull.
  - High contrast, heavy fog falloff, lens drops, film grain and vignette. It reads like a documentary shot on a wet lens.
- **What makes it memorable:**
  - The lightning flash briefly reveals the whole wave field in white-blue.
  - Thunder rolls in seconds later from the right direction.
  - Spray tears off the bow when you slam a wave.
  - A ghostly bioluminescent whale or a lit stone abyss is glimpsed *through* the refracting water surface.
  - A skyscraper-sized rogue wave lifts you.

## 4. Architecture

| File | Responsibility |
| --- | --- |
| `src/main.ts` | Bootstraps the renderer, feature-detects HDR float targets and `compact` (touch), and builds all systems. Pre-warms the simulation with 12 sub-steps so the scene starts mid-voyage. Runs the RAF `tick`, handles resize (pixel-budgeted DPR) and pause. |
| `src/render/world.ts` | **Shared uniform bag** `worldUniforms()` (`uTime`, `uFlash`, `uBolt`, `uLight`, hull and light positions, rogue params, encounter textures, textures, `uSize`). Also `loadMaps()`, `placeLights()` (puts named light points into hull-local positions each frame), the `fullScreen()` triangle helper and `clipCamera`. |
| `src/render/common.glsl` | Shared GLSL prepended to most shaders: `sat`/`sq`/`fifth`, `searchlight()` cone, `beamMist()` volumetric beam, `hullSpace()`, `glint()`, `lightPath()`, `mist()` sky-fog colour, `air()` fog with beam. |
| `src/render/post.ts` + `film.glsl` | `Lens`: 4× MSAA HDR frame, a 5-level half-res bloom pyramid with threshold on the first level, then the final film pass: lens droplet refraction, edge AA, 3-radius bloom, iris (auto-exposure after flashes), vignette, ACES-fit tonemap, gamma, grain. |
| `src/ocean/spectrum.ts` | CPU ocean: JONSWAP mode generation (`modesFor`), a custom radix-2 128² complex inverse FFT packing 4 real fields in 2 transforms, three `WaveBand`s (swell 318 m, chop 43.7 m, ripple 5.97 m), Jacobian whitecap persistence, CPU height queries with horizontal-displacement inversion (`height`, `smoothHeight` cubic B-spline), and `Sea.surge` grouping. |
| `src/ocean/grid.ts` | `Ocean`: uploads band data as `DataTexture`s (float, or 8-bit encoded fallback). A derivative pass bakes slope and Jacobian into mipmapped normal render targets. Builds the camera-following **polar clipmap** mesh and the ocean `ShaderMaterial`. |
| `src/ocean/surface.vert.glsl` | Polar-grid vertex placement rotated to camera yaw; cascaded displacement (swell via 4-tap cubic B-spline, chop, ripple); bow wave and hull recess; analytic rogue wave plus derivatives; 3-tap swell self-shadow (`vLight`). |
| `src/ocean/surface.frag.glsl` | Water shading: footprint-limited mip selection, 3-band and wind/rain micro normals, grazing-angle fix, Fresnel sky reflection, subsurface "scatter" at crests, foam (Jacobian remnant, caps, lace), wake churn, rogue-wall foam, refracted underwater layers, lamp and searchlight highlights, fog. |
| `src/ocean/wake.ts` | `Wash`: a 320² CPU `DataTexture` (128 m × 128 m), boat-centred, into which a trail of past stern positions stamps prop wash (R), diverging wake arms (G) and turbulence (B). |
| `src/ocean/rogue.ts` | `RogueWave`: seeded travelling front with an asymmetric Gaussian profile (steep face, long back, trough), lateral `bend`, `velocity()` for spray. Mirrored exactly in the vertex shader. |
| `src/simulation/vessel.ts` | `Vessel`: helm to throttle/rudder/yaw; 24 weighted buoyancy probes produce target heave, pitch and roll; sub-stepped spring-damper integration; slam and bow-contact detection; `local()` hull→world helper. |
| `src/simulation/camera.ts` | `Chase` orbit camera with wave clearance (see above). |
| `src/simulation/controls.ts`, `touch.ts` | Keyboard, pointer, pinch, wheel, pointer-lock, settings panel, toasts (`notify`), pause/visibility, encounter persistence; virtual joystick and zoom ruler. |
| `src/simulation/encounters.ts` | `OffshoreField` (drifting hashed cells → position, angle, `visibility`) and `Encounters` aggregator (owns rogue wave weather). |
| `src/simulation/math.ts` | `clamp`, frame-rate-independent `damp`, `smooth` (smoothstep), `randomStream` (mulberry32-style PRNG). |
| `src/atmosphere/lightning.ts` | `Lightning`: recursive midpoint-displacement branching bolt as camera-facing ribbon geometry; `pulse()` light curve (leader, return stroke, re-strike); sets `uFlash` and `uBolt`; returns thunder delay; deep strikes `reveal` ruins. |
| `src/atmosphere/rain.ts` | 37,100 (20,700 compact) instanced streak quads wrapped in a camera-relative 54×31×54 m box, velocity-aligned in view space. |
| `src/atmosphere/spray.ts` + `spindrift.*.glsl` | `Droplets` ring buffers (GPU-evaluated ballistic particles with partial uploads). `Spray` emitters: hull stations (bow sheets, jets), swell breakers (Jacobian-driven), rogue crest spindrift, rain splashes. |
| `src/atmosphere/sky.ts`, `sky.glsl` | Back-face sphere sky: panoramic cloud texture plus scud layer, cloud banks, rain curtains, light break, lightning glow, horizon mist, beam mist. |
| `src/atmosphere/audio.ts` | `Mixer` and `StormAudio` (see §3). |
| `src/boat/yard.ts` | `Yard`: procedural mesh batcher. `box`/`rod`/`wire`/`sphere`/`ring`/`panel` merge into ONE indexed geometry with per-vertex `albedo` and `surface` (roughness, metalness, emissive). |
| `src/boat/hull.ts`, `cabin.ts`, `details.ts` | Hundreds of hand-placed procedural parts: hull lofted from `beam(z)`/`freeboard(z)` stations, cabin, portholes, rails, ropes, fenders, life ring, winch, mast, radar, wipers. |
| `src/boat/finish.glsl`, `shadow.glsl`, `shadows.ts`, `boat.ts` | Weathered wet-paint PBR (GGX), triplanar-ish hull-space texturing from one `metal.jpg`, procedural rust/chips/puddles, interior parallax through glass, wiper-cleared glass. Three shadow maps: 2 static deck floods, 1 per-frame sky, all in hull space. |
| `src/depth/*` | Underwater layers rendered to offscreen mip-mapped targets only when visible (`Layer`). Parametric `Surface` builder; `whale.ts` (lofted stations, flukes, pectorals), `jellyfish.ts` (instanced), `abyss.ts` (procedural ruin rings, seabed); `refraction.glsl` `projectBelow()` (Snell apparent depth). |
| `vite.config.ts` | Build plugins: textures become base64 chunks in inert `<script type="application/octet-stream">` blocks with `loadingProgress(n)` calls between them (streaming progress bar); JS is inlined into a single offline-playable `index.html`. |

**Frame order** (`main.ts` `tick`):
1. `delta` is clamped to ≤ 0.067 s. If paused and no input in the last 690 ms (`needsDraw`), skip rendering entirely.
2. `time += dt`, then `world.uTime`.
3. `events.update` (rogue wave and wildlife cells).
4. `ocean.sea.update(time, dt)`, the CPU FFT for 3 bands.
5. `vessel.step(dt, sea, controls.sample())`.
6. `boat.update` (sky shadow map render, transform, radar, wipers).
7. `placeLights`.
8. `ocean.upload` (rogue uniforms, wash texture, band textures, derivative passes).
9. `uStorm = sea.surge`.
10. `camera.update`.
11. `storm.update` (lightning), which returns the thunder delay.
12. `spray.update` and `sound.update`.
13. `depth.render` (offscreen underwater layers, if any are visible).
14. `post.render` (scene → MSAA HDR → bloom pyramid → film → screen).

**State management:** plain classes with public mutable fields, wired together in `main.ts`; no ECS or event bus. Rendering communicates almost entirely through the **single shared `world` uniforms object**: every `ShaderMaterial` spreads `...world` into its uniforms, so writing `world.uFlash.value` once updates every shader. Simulation-to-render data flows through `Vessel` fields (`impact`, `slam`, `speed`) packed into `uAxis` (`cos h, sin h, speed, impact`).

**Asset loading:** 4 JPGs via `TextureLoader.loadAsync` (`loadMaps`). In dev they are Vite URLs. In build, the plugin replaces each import with code that concatenates the `textContent` of matching `data-texture` script blocks into a data URL. All geometry is procedural; no models.

**Render pipeline:**
- Shadow pre-passes: 2 deck-flood depth maps rendered once at startup, plus 1 orthographic sky-light depth map per frame (1024²).
- Ocean derivative passes: 3 × 128² full-screen passes that bake normals and Jacobian, mipmapped.
- Optional underwater layer passes: whale, jellies and ruins, each at 0.48–0.79 × screen resolution with mips.
- The main scene renders into a 4×MSAA HalfFloat target. Order: sky −10, ocean/boat, lightning 1, spray cloud 3, drops 4, rain 5.
- A 5-level bloom downsample, then the final film composite onto the canvas.
- Tone mapping is manual (`grade()`, the Narkowicz ACES fit) because the renderer's output is just the raw target.

## 5. Key techniques (with code)

### 5.1 CPU JONSWAP spectrum + packed inverse FFT (3 cascades)
Three `WaveBand`s each own a 128² grid. `modesFor` integrates a JONSWAP spectrum (γ = 3.2 peak enhancement, σ 0.07/0.09) with a custom two-lobe directional spread, band-limits it between `minLength` and `maxLength` with smooth edges, then **renormalizes the total variance to a target RMS**. Wave heights are therefore authored in metres, not spectral constants. Each frame, `update` evaluates H(k,t) and packs **four real fields (height, Dx, Dz, −div D) into two complex FFTs** using Hermitian symmetry. Two 1-D passes (rows, then columns) run in place over a bit-reversed layout. Band periods are non-commensurate (318 / 43.7 / 5.97 m) to hide tiling.

```ts
// src/ocean/spectrum.ts — WaveBand.update
for (let q = 0; q < m.length; q += 10) {
  const p = m[q]
  const n = m[q + 1]
  const angle = time * m[q + 2]
  const c = Math.cos(angle) * scale
  const s = Math.sin(angle) * scale
  // H(k,t) = h0(k)e^-iwt + conj(h0(-k))e^iwt.
  const hr = (m[q + 6] + m[q + 8]) * c + (m[q + 7] + m[q + 9]) * s
  const hi = (m[q + 7] - m[q + 9]) * c + (m[q + 8] - m[q + 6]) * s
  const x = m[q + 3]
  const z = m[q + 4]
  const compress = m[q + 5]
  // Pack H + i Dx and Dz + i C, where C = -div(D). Each is Hermitian
  // before packing, so the four spatial fields are all real-valued.
  a[p] = hr * (1 - x)
  a[p + 1] = hi * (1 - x)
  a[n] = hr * (1 + x)
  a[n + 1] = -hi * (1 + x)
  a[p + 2] = -hi * (z + compress)
  a[p + 3] = hr * (z + compress)
  a[n + 2] = -hi * (z - compress)
  a[n + 3] = -hr * (z - compress)
}
inverseFFT(a, 4, N * 4)
inverseFFT(a, N * 4, 4)
const decay = Math.exp(-dt / this.band.life)
for (let i = 0; i < CELLS; i++) {
  const k = i * 4 + 3
  const live = clamp((a[k] - threshold) * 3.6, 0, 1)
  this.white[i] = Math.max(this.white[i] * decay, live)   // persistent whitecaps
  a[k] = this.white[i]
}
```
The 4th channel (compression ≈ 1 − Jacobian) becomes a **foam mask with exponential memory** (`life` 1.75 s / 0.81 s / 0.26 s per band). This replaces the blueprint's ping-pong buffers with a single `Float32Array`.

### 5.2 Exact CPU height queries on a Choppy (Lagrangian) sea
Choppy waves move vertices horizontally, so the grid cell above a world point isn't the one that ended up there. `height()` / `smoothHeight()` run fixed-point iterations that subtract the sampled horizontal displacement until they find the material point that lands at (x,z). `smoothHeight` uses the **same cubic B-spline basis** as the vertex shader's `swell()`, so boat, camera and rendered water agree. There is a unit test for that.

```ts
// src/ocean/spectrum.ts — WaveBand.height (bilinear version)
for (let i = 0; ; i++) {
  const ix = Math.floor(u), iz = Math.floor(v)
  const fx = u - ix, fz = v - iz
  const x1 = (ix & MASK) * 4, x2 = ((ix + 1) & MASK) * 4
  const z1 = (iz & MASK) * N * 4, z2 = ((iz + 1) & MASK) * N * 4
  const p = z1 + x1, q = z1 + x2, r = z2 + x1, s = z2 + x2
  const w = (1 - fx) * (1 - fz), b = fx * (1 - fz)
  const c = (1 - fx) * fz, d = fx * fz
  if (i === iterations) return a[p] * w + a[q] * b + a[r] * c + a[s] * d
  u = x0 - scale * (a[p + 1] * w + a[q + 1] * b + a[r + 1] * c + a[s + 1] * d)
  v = z0 - scale * (a[p + 2] * w + a[q + 2] * b + a[r + 2] * c + a[s + 2] * d)
}
```
`Sea.height(x,z) = swell.smoothHeight + chop.height(…,1) + rogue.height`. Ripples are skipped on the CPU because they are too small to matter for physics.

### 5.3 Horizon-reaching polar clipmap + B-spline from 4 bilinear taps
The ocean is a single static fan mesh (`polarGrid(512, 320)`). Its radius grows as `29t + 47t² + 1420t⁹`, so it stays dense near the lens and reaches ~1.5 km. Azimuthal samples bunch towards the view direction (`u*(1.59 + (π−1.59)u⁶)`). The vertex shader re-centres it on `cameraPosition.xz` and rotates it to camera yaw, so there is no CPU-side LOD. Because the 128² swell grid is coarse, bilinear sampling would crease at cell edges, so `swell()` reconstructs a **cubic B-spline using only 4 hardware-filtered taps**: the classic GPU Gems 2 "fast third-order filtering" trick.

```glsl
// src/ocean/surface.vert.glsl
vec3 swell(vec2 uv) {
  vec2 grid = uv*128.;
  vec2 t = fract(grid), s=1.-t;
  vec2 a = s*s*s/6., d = t*t*t/6.;
  vec2 b = (4.-6.*t*t+3.*t*t*t)/6.;
  vec2 w = a+b;
  vec2 first = (floor(grid)-a/w+.5)/128.;
  vec2 last = (floor(grid)+d/(1.-w)+1.5)/128.;
  vec3 lo = mix(texture2D(uSw,vec2(last.x,first.y)).grb,texture2D(uSw,first).grb,w.x);
  vec3 hi = mix(texture2D(uSw,last).grb,texture2D(uSw,vec2(first.x,last.y)).grb,w.x);
  vec3 v = mix(hi,lo,w.y);
  ...
}
void main() {
  vec2 right = normalize(vec2(viewMatrix[0][0],viewMatrix[2][0]));
  vec2 p = cameraPosition.xz + mat2(right, vec2(-right.y,right.x)) * position.xz;
  float dist = length(position.xz);
  vec3 large = swell(p / SPAN0);
  vec2 q = p + large.xz;
  vec3 chop = displace(uCh, q / SPAN1, 1) * (1.-smoothstep(68.,270.,dist));
  vec2 fine = q + chop.xz;
  vec3 rip = displace(uRi, fine / SPAN2, 2) * (1.-smoothstep(5.,33.,dist));
```
Note the **cascade chaining**: each finer band is sampled at the position already displaced by the coarser ones, and fades out with distance to avoid aliasing. A fallback path packs data in `UnsignedByte` with per-band `SCALES` when `OES_texture_float_linear` is missing.

### 5.4 Probe-based buoyancy with slam detection
24 probes (6 stations × 4 across the beam, weighted) sample `sea.height`. The weighted mean gives target heave, and the first moments (`xx`, `zz`) divided by second moments give a least-squares plane, i.e. target roll and pitch. The hull then **chases** those targets with sub-stepped (≤ 10 ms) spring-dampers. Heave is gravity-limited on the way down, and there is a soft ceiling on lift-off. Slamming is detected from the bow's relative vertical velocity against the water.

```ts
// src/simulation/vessel.ts — Vessel.step (excerpt)
for (const probe of probes) {
  const { x, z, weight } = probe
  const h = sea.height(p.x + cs * x - sn * z, p.z + sn * x + cs * z)
  mean += weight * h
  xx += weight * x * h
  zz += weight * z * h
  if (z < -5) bow += h * 0.25
}
const water = mean / area
const planing = smooth(3, 12, this.speed / speedScale)
const targetLevel = water - 0.153 + planing * 0.082
const targetPitch = clamp(Math.atan(-zz / momentZ) * 0.94 + planing * 0.058, -0.52 - 0.49 * steep, 0.55 + 0.5 * steep)
...
const steps = Math.max(1, Math.ceil(dt * 100))
const h = dt / steps
for (let i = 0; i < steps; i++) {
  const submerged = targetLevel - p.y
  const lift = submerged * 88 + (rise * 0.69 - this.heaveVelocity) * 12.7
  this.heaveVelocity += clamp(lift, -9.81 - 13 * smooth(0.1, 1.2, -submerged), 38) * h
  this.heaveVelocity = clamp(this.heaveVelocity, -10.5, 8.5)
  p.y += this.heaveVelocity * h
  this.pitchRate += ((targetPitch - this.pitch) * 77 - this.pitchRate * 11.45) * h
  this.rollRate += ((targetRoll - this.roll) * 34 - this.rollRate * 6.1) * h
  this.pitch += this.pitchRate * h
  this.roll += this.rollRate * h
}
```
The rogue wave is handled in a **moving "carrier" frame** (`followWave`): the huge wave's height delta is added directly, and only the short-period sea is integrated dynamically. That prevents the 100 m+ rise from tripping the slam limiter.

### 5.5 GPU-evaluated ballistic spray with ring-buffer partial uploads
The CPU only writes **new** particles: 12 floats each (position, birth time, velocity, life, size, alpha, angle, windage) into an `InterleavedBuffer`. `flush()` uploads just the dirty range(s) of the ring buffer via `addUpdateRange`. All motion is closed-form in the vertex shader: exponential air drag towards a wind vector, gravity reduced by windage, and age-based fade and size. A course change therefore never needs a CPU re-simulation. Two pools: 2,304 large textured "plume" sprites (`PLUME` define) and 65,536 tiny droplets.

```glsl
// src/atmosphere/spindrift.vert.glsl
float age = uTime-birth;
float progress = age/flight.w;
if (age<0. || progress>=1.) { gl_Position = vec4(2.,2.,2.,1.); gl_PointSize = 1.; return; }
float windage = appearance.w;
float drag = 1.32*windage + .16;
float elapsed = (1.-exp(-age*drag))/drag;          // integral of e^{-drag t}
vec3 breeze = vec3(-6.4,-.41,6.8);
vec3 p = position + elapsed * flight.xyz + (age-elapsed)*breeze;
p.y -= (4.905-windage*1.68)*age*age;
vec4 cam = viewMatrix*vec4(p,1.);
float dist = -cam.z;
float pixels = uSize.y*projectionMatrix[1][1]*.5 / max(.75,dist);
...
gl_PointSize = clamp(size*pixels,1.2,512.);
```
```ts
// src/atmosphere/spray.ts — Droplets.flush
if (this.cursor < this.uploaded) {
  this.stream.addUpdateRange(this.uploaded * 12, (this.capacity - this.uploaded) * 12)
  this.uploaded = 0
}
this.stream.addUpdateRange(this.uploaded * 12, (this.cursor - this.uploaded) * 12)
this.stream.needsUpdate = true
```
There are four emitters, all in `spray.ts`:
- **Hull stations:** 2 sides × 14 stations, each with its own entry-speed slam memory.
- **`breakers`:** random cells within ~114 m whose whitecap value > 0.35, filtered to local peaks.
- **`crest`:** spindrift along the rogue wave's lip.
- **`rainHits`:** 3-droplet splashes on the deck and sea.

Spray inherits `rogue.velocity()`, so a rising wave face throws water upward.

### 5.6 Branching lightning ribbon + physically-timed light pulse
`channel()` builds the bolt by recursive midpoint displacement (depth 7 means 128 segments per branch), with forks that thin and attenuate. It is emitted as a flat ribbon with a `side` attribute (−1/+1), so the fragment shader can draw a hot core and soft glow with no textures. `pulse(age)` models the stepped leader, return stroke and a re-strike "echo". The same value drives `uFlash`, which every shader uses as a global light; `uBolt` is the direction to the strike. Thunder delay is `distance / 343`.

```ts
// src/atmosphere/lightning.ts
function segment(a: Point, b: Point, depth: number, points: Point[]) {
  if (depth === 0) { points.push(b); return }
  const dx = b[0] - a[0], dy = b[1] - a[1]
  const shift = (rand() + rand() - 1) * 0.312
  const center: Point = [
    (a[0] + b[0]) * 0.5 - dy * shift,
    (a[1] + b[1]) * 0.5 + dx * shift,
    (a[2] + b[2]) * 0.5 + Math.hypot(dx, dy) * (rand() - 0.5) * 0.39,
  ]
  segment(a, center, depth - 1, points)
  segment(center, b, depth - 1, points)
}
function pulse(age: number) {
  if (age < 0 || age > 1.6) return 0
  const lead = 0.48 * smooth(0, 0.031, age) * (1 - smooth(0.043, 0.115, age))
  const strike = Math.max(0, age - 0.108)
  const glow = Math.exp(-4.25 * strike) * smooth(0.089, 0.117, age)
  const echo = 0.24 * smooth(0.305, 0.343, age) * Math.exp(-6.83 * Math.max(0, age - 0.343))
  return lead + glow + echo
}
// fragment: float glow=.11*exp(-4.*vSide*vSide)+2.43*exp(-50.*vSide*vSide);
```
Post-processing reacts as well. `Lens.render` keeps a decaying `shadow = max(flash, shadow*exp(-2.32dt))` and sets `iris = 1/(1+.265*shadow)`, a cheap **auto-exposure** that briefly darkens the scene after each flash, as a real camera would.

### 5.7 Water shading: Fresnel sky, crest subsurface, Jacobian foam, footprint-limited mips
The water fragment shader layers several terms:
- An analytic `reflectedSky()` (dark storm gradient, light-break glint and bolt glint), sampling the sky texture at a high LOD so reflections are blurry.
- Schlick Fresnel `.023 + .92*(1-n·v)^5`.
- A teal **subsurface scatter** term that grows at wave tops and with `curl` (Jacobian compression), boosted by back-lighting and flashes.
- Foam built from persistent whitecap channels (`w*.a`), the instantaneous compression (`w*.b`), and three advected samples of a foam texture.
- A self-shadow term from the vertex shader (`vLight`: does a taller swell block the low light?).

Mip selection clamps the derivative footprint to between 0.85 and 5.1 pixels, which keeps the far sea from flickering.

```glsl
// src/ocean/surface.frag.glsl (excerpt)
float px = dist / uSize.y;
float area = max(length(dFdx(vWater.xy)),length(dFdy(vWater.xy)));
float mip = log2(128. * clamp(area,.85*px,5.1*px));
vec4 w0 = textureLod(uN0,vWater.xy/SPAN0 + .5/128.,mip-log2(SPAN0));
...
float top = smoothstep(-2.8,4.3,vWorld.y);
float curl = smoothstep(.34,.89,w0.b*.77 + w1.b*.53 + vChop*.3);
float back = pow(sat(dot(-eye,normalize(uLight+vec3(0.,-.15,0.)))),5.);
vec3 scatter = vec3(.0021,.009,.017) + vec3(.002,.018,.024)*top;
scatter += vec3(.001,.071,.068) * (curl*(.39+.61*top)+.22*top) * (.47+1.5*back);
scatter *= (.42+.69*shadow) * (1.+uFlash*(.72+2.15*curl));
float fresnel = .023 + .92*fifth(1.-noV);
vec3 mirror = reflectedSky(refl);
vec3 water = mix(scatter,mirror,fresnel) + whiteFlash*(sun+strike)*(.09+fresnel);
```
A **grazing-angle fix** (`grazing`, `frontFace`/`sideFace`) helps at shallow angles. There the horizontal ripple map squashes into stripes, so the shader re-projects ripple normals onto the vertical wave face (`vWorld.xy` / `vWorld.zy`).

### 5.8 Seeing below the surface: Snell apparent-depth projection + offscreen layers
Underwater objects are not rendered in the main scene. Each (whale, jellyfish, ruins) renders into its own mip-mapped offscreen target, only when its `visibility > 0`, using a vertex function that moves each vertex to its **apparent** depth under a flat interface (Snell's law, solved with 4 Newton steps). The ocean fragment shader then samples those textures at `gl_FragCoord`, offset by the live wave normal (`shift`), and blends them in with several mip levels to fake scattering blur and halos.

```glsl
// src/depth/refraction.glsl
vec4 projectBelow(vec3 local) {
  vec3 p=(modelMatrix*vec4(local,1.)).xyz;
  float plane = min(cameraPosition.y-1.,uHull.y*.53);
  float h=cameraPosition.y-plane;
  float depth=max(.001,plane-p.y);
  vec2 horizontal=p.xz-cameraPosition.xz;
  float k=(1.-.75*.75)*dot(horizontal,horizontal);
  float apparent=.75*depth;
  for (int i=0; i<4; i++) {
    float a=h+apparent;
    float den=1./(a*a+k);
    float q=.75*depth*sqrt(den);
    apparent=clamp(apparent-(apparent-q*a)/max(.07,1.-q*k*den),0.,depth);
  }
  p.y=plane-apparent;
  return projectionMatrix*viewMatrix*vec4(p,1.);
}
```

### 5.9 Film/lens post: procedural water beads, edge AA, bloom, ACES
`film.glsl` simulates a camera:
- **Lens drops:** `bead()` is a cell-hashed droplet that swells, slides down and fades. It outputs a refraction offset (applied *before* tonemapping, so drops refract HDR highlights), a blur mask and a sparkle. Drop density rises with `uWet`, which spikes on bow slams and decays at 0.65/s. Drops are weighted towards the frame edges.
- **Edge AA:** an FXAA-like `resolveEdges` pass smooths only high-contrast diagonals, for specular glints that MSAA can't resolve.
- **Bloom:** three soft-sampled bloom levels.
- **Finishing:** iris auto-exposure, vignette, the Narkowicz ACES curve, gamma 1/2.2, and ±0.9% grain.

```glsl
// src/render/film.glsl — main
vec2 v = vUv*2.-1.;
vec2 lens = vUv*vec2(uSize.x/uSize.y,1.);
vec4 wet = bead(lens+12.,5.9,.91,.785) + bead(lens,15.,1.44,.884)*.61;
wet *= (.23+.77*smoothstep(.1,.77,dot(v,v)));
vec2 uv=vUv-wet.xy*vec2(uSize.y/uSize.x,1.);
vec3 col=resolveEdges(uv);
if(wet.z>.001) {
  col = mix(col,soft(frame,uv,3.3),min(.86,wet.z*1.6));
  col = col*(1.-.14*wet.z)+vec3(.078,.105,.133)*wet.w*(1.+2.1*uFlash);
}
col += soft(tight,uv,3.7)*.113 + soft(broad,uv,12.)*.201 + soft(halo,uv,28.)*.27;
col *= uIris*(1.-.186*dot(v,v));
vec3 c = grade(col);   // (c*(2.51c+.055))/(c*(2.43c+.59)+.165), then pow .4545
c += (hash(gl_FragCoord.xy+fract(uTime)*173.)-.5) * .018;
```

### 5.10 Camera-relative wrapped rain streaks
Rain uses 37k instanced quads, but the scene never stores their positions. Each drop is `seed*extent + fall*uTime − cameraPosition`, wrapped with `mod` into a box around the camera, so rain is infinite and free to update. The quad is stretched along the **view-space velocity** over a fixed exposure `duration`, and its width is clamped to about 1 pixel (`pixel = d/(uSize.y*proj[1][1])`), so distant drops don't vanish or alias. Drops near the deck floods or in the searchlight cone pick up warm light, which makes the light shafts visible.

```glsl
// src/atmosphere/rain.ts (vertex shader)
vec3 extent=vec3(54.,31.,54.);
vec3 fall=vec3(-9.-seed.w*2.1,-19.-seed.w*6.,6.2+seed.w*2.);
vec3 delta = seed.xyz*extent + fall*uTime - cameraPosition;
vec3 center=mod(delta,extent)-extent*.5;
vec3 world=cameraPosition+center;
vec3 pos=mat3(viewMatrix)*center;
vec3 vel=mat3(viewMatrix)*fall;
float d=-pos.z;
float duration=.006 + seed.w*seed.w*.008;
vec2 hat = normalize(vec2(vel.y,-vel.x)+.0001);
vec3 p = pos + vel * (position.y*duration*.5);
float pixel = max(.01,d)/(uSize.y*projectionMatrix[1][1]);
float radius = max(.0021,pixel*(.9+seed.w*.66));
p.xy+=hat*position.x*radius;
...
tint.rgb+=searchlight(world)*searchColor*5.32;
```

### 5.11 (Bonus) Stateless, route-independent encounter placement
`OffshoreField.sample` treats the ocean as an infinite grid of cells translating with a current. The cell containing the observer is hashed (`seed ^ imul(i,73856093) ^ imul(j,19349663)`) to get a jittered position and phase. Visibility fades to zero before the cell boundary, so no "visited" list is needed, and the same patch of sea always holds the same animal whatever route you took. The tests cover exactly this. The rogue wave uses the same idea along a 1-D axis (`id = round((along − leading)/spacing)`).

## 6. Reusable patterns & lessons

- **One shared uniforms object for the whole world** (`worldUniforms()` spread into every `ShaderMaterial`). Global lighting state (flash, bolt direction, lamp positions, time, screen size) is set once per frame and every shader sees it. This is great for weather and lighting events.
- **A common GLSL prelude** (`common.glsl` prepended via `?raw` imports) with shared lights (`searchlight`, `beamMist`) and fog (`air`). Water, rain, spray, hull and sky all use the *same* analytic lights, so lighting is consistent with zero light objects.
- **Named analytic point lights instead of Three.js lights.** `placeLights` computes hull-local positions for each flood every frame; each shader evaluates only the lights it needs, often behind a distance or region guard (`if (dist < 106.)`, `if (vLocal.z<-2.4)`).
- **Simulate on the CPU when gameplay needs to query it.** A 128² FFT × 3 in JS is cheap enough and avoids async GPU readback. Keep the CPU sampler *bit-compatible* with the shader (same B-spline basis) and unit-test it.
- **Author wave heights in metres.** Generate any spectrum, then renormalize its variance to a target RMS (`scale = rms / sqrt(variance)`).
- **Frame-rate-independent smoothing everywhere:** `damp(x, target, rate, dt) = x + (target-x)*(1-exp(-rate*dt))`. Use asymmetric rates for "fast up, slow down" behaviour (camera lift, throttle).
- **Sub-step only the stiff parts** (`steps = ceil(dt*100)` for the hull springs) and clamp the global `dt` (≤ 0.067).
- **Pre-warm the simulation** before the first frame, so the game opens mid-action with spray and wake already established and no particle burst.
- **Particles: CPU emits, GPU integrates.** Write only new records into a ring buffer, upload just the dirty ranges, and make motion closed-form in `age` (exp drag plus gravity). It scales to 65k particles at near-zero CPU cost.
- **Pixel-aware sizing** (`uSize.y*projectionMatrix[1][1]`) for points and streaks: clamp to ≥ 1 px and fade alpha when a particle would be sub-pixel. This avoids shimmer.
- **Camera-relative wrapped volumes** (rain) give infinite effects with no CPU updates.
- **Cheap world-space decals for wakes:** a boat-centred `DataTexture`, re-stamped each frame from a short history trail with age-based radius and decay, with separate channels for different effect types.
- **Hashed, drifting cells for rare world events.** Deterministic, route-independent, memory-free, and testable.
- **Procedural modelling via a batching "Yard".** Primitives (`box`, `rod`, `wire` = Catmull-Rom tube, `panel` loft) are merged into one indexed mesh with per-vertex material attributes (`albedo`, `surface` = rough/metal/emissive), giving one draw call for hundreds of parts.
- **Hull-space texturing and shadows.** Texture by hull-local coords (`toHull` matrix), and render static shadow maps once in hull space, so they survive pitching and rolling for free.
- **Fake auto-exposure:** `iris = 1/(1+k*decayingMaxFlash)`. Two lines give a very "camera" feel after flashes.
- **Physical timing for sound** (thunder delay = distance/343) and spatial stereo panning by dotting the source direction with the camera's right vector. Synthesize everything from two 6 s noise buffers plus filters and oscillators.
- **Mobile budgets via one flag** (`compact = matchMedia('(pointer:coarse)')`): particle counts, mesh resolution, offscreen scale, and a total pixel budget (`sqrt(1.31e6 / (w*h))`) instead of raw DPR.
- **Production polish:** a single-file offline build with a streamed loading bar; `prefers-reduced-motion` and `?lightning=off` (photosensitivity); pausing on `visibilitychange`; render only while unpaused or for 690 ms after input; audio suspended until a gesture.
- **Behaviour-level tests for "feel" properties** ("Heave and roll settle at different angles on the same ramp", "A full storm group never ejects the hull", "same patch of sea has the same occupants regardless of route"). These are good regression guards for tuned physics.

## 7. Weak spots / gotchas

- **Magic-number soup.** Nearly every line of GLSL and physics has hand-tuned constants (`.0085,.025,.039`, `77`, `11.45`, `0.153`…), with no named parameters or debug UI. It is very hard to retune or reason about, and typical of an LLM iterating against visual feedback. Treat the numbers as a starting point, not physics.
- **Not really physics.** The boat chases a least-squares plane with springs. There is no mass or inertia tensor, no hydrodynamic forces per probe, no capsizing, and no water on deck as a simulated fluid. "Water breaking over the deck" is spray particles plus a vertex-shader `recess`. It can't sink or be swamped, so there are no stakes.
- **No gameplay.** No goal, fail state or progression. It is a tech showpiece. The only "content" is four togglable encounters.
- **CPU cost per frame:** three 128² complex FFTs (two 2-D passes, four fields), re-encoding to bytes on the no-float-linear path, a 320² wake texture re-stamped from up to ~200 trail points with per-pixel loops, and thousands of `sea.height` calls (the spray `breakers` loop alone samples up to 8,200·dt cells, each with three `sea.height` calls of 2–3 iterations). That is fine on desktop and potentially heavy on low-end phones, despite the `detail` multiplier.
- **GPU cost:**
  - The ocean has 512×320 ≈ 164k vertices, each doing ~10 texture fetches including 4-tap B-splines and 3 shadow taps.
  - The ocean fragment shader is huge: 15+ texture reads, plus branches for the rogue wave, encounters and lamps.
  - The scene renders into 4×MSAA HalfFloat, then a bloom pyramid and a heavy film pass.
  - The sky shadow map (1024²) is re-rendered every frame, even though only the light direction relative to the hull changes.
- **Overdraw:** up to 65k point sprites and 37k rain quads, all transparent with `depthWrite:false`, and no sorting (intentional, since they are additive-ish, but alpha-blended plume sprites can order-pop).
- **Tight coupling via globals.** Many systems reach into `world` uniforms and `Vessel` fields directly. `main.ts` has a long, order-sensitive `tick`; for example, `placeLights` must run before `ocean.upload` because `Wash` reads `uStern`. `boat.update` renders a shadow map as a side effect.
- **WebGL 1-style GLSL** (`texture2D`, `gl_FragColor`, `varying`) relies on Three.js's compatibility shims under WebGL 2. Shaders are string-concatenated (`common + wake + vertex`), so uniform name collisions are a real risk, and errors only surface at runtime.
- **Hard-coded geometry knowledge in shaders.** The hull shape is duplicated in GLSL (`ridge = abs(local.x) - (2.0 - smoothstep(2.,6.65,-local.y)*2.)`, `shipShadow`, the `finish.glsl` AO box, window and wiper positions). Changing the boat model means editing magic coordinates in several files.
- **Rogue wave duplicated in TS and GLSL** (`RogueWave.height` vs `rogue()` in the vertex shader). The comments say they must match, but nothing enforces it beyond tests of the TS side.
- **Refraction is approximate.** `projectBelow` assumes a flat interface at a fixed plane (`min(camY−1, hullY·0.53)`); the wave normal only adds a screen-space offset. Underwater layers are not depth-tested against the ocean, and they rely on alpha and mip tricks that can halo at silhouettes.
- **Determinism caveat.** The sea is time-deterministic, but `vessel.step` uses variable `dt`. Replays are only reproducible at a fixed step, so tests drive fixed steps.
- **Build trick fragility.** The `vite.config.ts` plugin regex-strips the module `<script>` and escapes `</script` in the bundle. It works, but it is brittle if `index.html` changes shape. Base64 inlining also adds ~33% to texture size (~2.4 MB HTML).
- **Accessibility vs. epilepsy.** Lightning flashes are bright full-screen white-blue pulses; they are disabled only via `prefers-reduced-motion`, `?lightning=off`, or the L key. There is no first-run warning.
