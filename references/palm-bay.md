# Palm Bay One-Shot (nitzangames/PalmBayOneShot)

> An open-world "steal a car, crash it, steal another" driving sandbox, built in one autonomous run by GPT-6.3 Astra ("Astra 6") from a 9-line prompt. The editable source was later recovered from the build session, and a clean build of it matches the published game byte-for-byte. It's a good model to study for **data-oriented, deterministic browser game architecture** and for **an agent checking its own work** (test hooks, scenarios, Playwright playtest, screenshot suite and a written self-review).

## 1. At a glance

| Field | Value |
| --- | --- |
| Genre | Open-world driving sandbox (a GTA-style loop with no missions, weapons, police, pedestrians, story or music) |
| One-line pitch | "Walk up to a car, take it, drive through traffic, slide around a corner, hit something expensive, leave the wreck, and take another." (`source/README.md`) |
| Tech stack | Vanilla ES modules, **Three.js 0.180.0** (WebGL 2), Vite 7.3.6, `@fontsource` DM Sans and Barlow Condensed, Web Audio (synthesized), Playwright 1.55.1 for browser QA, `node:test` for simulation tests |
| Size | About 1,000 lines / 83 KB of hand-written source in `source/src/` (largest: `board.js` 19 KB, `logic.js` 17 KB, `world.js` 16 KB). Lines are very dense, close to minified style. |
| Entry point | `source/index.html`, then `source/src/main.js`. Root `index.html` + `assets/` hold the preserved built game; ignore them when studying code. |
| Controls | WASD/arrows walk or drive · E enter/exit · Shift run · S brake/reverse · Space handbrake · C camera (chase/high/fixed) · drag to orbit · H horn · M sound · R recover stuck car · Esc pause · F2 hide HUD. Touch D-pad, BRAKE and E buttons appear under 580 px width. |
| Platforms | Desktop and mobile browsers with WebGL 2. Fully static output with no runtime CDN or API calls. |
| License | No license is declared for the game code itself. Third-party notices are in `licenses/` (Three.js MIT, fonts OFL 1.1), and `THIRD_PARTY.md` says they are "not … a new blanket license for the entire game". Treat the code as all-rights-reserved reference material. |
| Repo | https://github.com/nitzangames/PalmBayOneShot |

Content counts: 6 vehicle types, 62 cars (26 AI traffic, the rest parked and stealable), 6 named districts, a beach and boardwalk with a jump ramp, 2 parks, a filling station (spawn landmark) and an art-deco motel.

## 2. Original prompt

`prompt.txt`, verbatim:

```text
Build a complete, polished open-world driving sandbox in a browser.

You are dropped into a small, colorful, sunlit city. You walk, steal almost any car you see, drive too fast through traffic, crash, wreck the car, get out, steal another, and keep going. That loop is the entire game. No missions, weapons, police, pedestrians, story, or music.

Visual target: low-poly forms with clean flat-shaded surfaces and no texture noise. Strong readable silhouettes, exaggerated proportions, one committed time of day with long warm shadows. Color and proportion do the work that surface detail would do in a realistic game.

This is an autonomous task. Do not stop at "it compiles." Plan, build, run, capture screenshots, critique them as a hostile reviewer would, fix, repeat — until it reads as a finished game, not a technical prototype.

Automated reviewers will inspect your build with no human present. Building a way to drive it, capture it and check it — for them and for yourself — is part of the task. No checklist is coming; the quality bar is yours to set.
```

**What in the prompt drove the result**

- **A loop defined by verbs.** "walk, steal, drive too fast, crash, wreck, get out, steal another" maps almost one-to-one onto code. `Logic.interact` handles enter and exit, `damage()` and `countedWreck` handle wrecking, a wrecked car can't be re-entered (event 6), and the exit toast reads "THE NEXT ONE IS OUT THERE". The playtest's key assertion is "The complete steal, drive, wreck, exit, steal loop repeats".
- **Negative scope** ("No missions, weapons, police…") kept the build small and moved effort into feel: physics, damage deformation, camera, HUD copy. The UI copy plays up the no-goals tone ("No destination required.", "Nowhere to be. Everywhere to go.").
- **The visual brief became concrete rules.** "Flat-shaded, no texture noise" led to `flatShading:true`, one solid colour per material, and canvas textures only for shop signs. "One committed time of day with long warm shadows" led to a single warm `DirectionalLight` (0xffd5a0) at a low angle, ACES tone mapping, and the HUD's fixed "☀ 27° GOLDEN HOUR". "Exaggerated proportions" shows in the chunky box cars, big palm fronds and oversized speed numerals.
- **"Building a way to drive it, capture it and check it … is part of the task."** This produced the `window.game` API (`?test=1` manual stepping, `scenario()`, `getState()`, `screenshot()`), `scripts/playtest.mjs`, `scripts/capture.mjs` and `artifacts/REVIEW.md`.
- **"Critique them as a hostile reviewer would"** produced a REVIEW.md written as a numbered list of problems and fixes.

**SOURCE_RECOVERY.md (reproducibility story).** The one-shot run finished 2026-09-04 22:41:47 PDT. After that, the working directory picked up later edits (pedestrians, weapons, multiplayer) with no source checkpoint, so the public repo at first held only the built game. On 2026-09-06 the source was rebuilt by replaying "twenty literal file patches from nineteen tool calls" from the session record, in order, into an empty directory, stopping at the one-shot's completion. The original lockfile survived. A clean `npm ci && npm run build` reproduces all 18 published files byte-for-byte, hashed filenames included. `scripts/verify-source.mjs` (outside `source/`) checks two SHA-256 manifests (`SHA256SUMS` for the archive, `SOURCE_SHA256SUMS` for the recovered source), then diffs `source/dist/` against the archive and fails on any missing, extra or changed file. **Lesson:** a deterministic bundler setup (pinned lockfile, Vite `manualChunks` splitting out `three`) makes builds reproducible enough to prove provenance.

**`source/artifacts/REVIEW.md` (the self-review artifact).** The model built the game, captured it at 1440×960 and 390×844, and revised it over several passes. It lists 11 problems it found and fixed:

1. Camera too high, arrival framed an empty forecourt → moved spawn to the waterfront and lowered the camera.
2. Cabin faces wound backwards, hiding the glass → per-car paint material so damage can darken it.
3. Weak city identity → added the motel, signage, awnings and crosswalks.
4. Drag killed top-end speed → retuned to about 100 km/h in 3 s.
5. Traffic jammed over a 5-minute sim → added segment lookahead, junction priority and distant AI recycling.
6. Mobile HUD overlapped → re-stacked it vertically and widened the portrait camera.
7. HUD showed stale values after state changes.
8. Shadow and DPR caps, merged geometry, local fonts, chunk split.
9. Banding on flat ground → explicit normals, no ground self-shadowing.
10. Skid marks drew as dashes → each segment now joins the wheel's previous and current positions.
11. Camera swung across a roof on exit → kept the chase yaw.

It closes with a capture index mapping each of the 10 screenshots to what it verifies.

**Verification scripts (how the model checked itself)**

- `source/tests/logic.test.js`: 9 headless `node:test` cases run against pure `logic.js` with no DOM or Three.js. They cover the full replace loop, crash-to-wreck through real collisions ("no direct health manipulation"), handbrake skid marks, stealing moving traffic, ramp jump and landing, determinism (two runs give `deepEqual` positions after 30 s), walking against walls, **5-minute traffic with no deadlock** (`aiStuck>18` count must be 0), and recovery that doesn't repair damage.
- `source/scripts/playtest.mjs`: Playwright with 16 named `check()`s. Real keyboard input on the live loop (`keyboard.down('KeyW')` for 3.1 s, then asserts >80 km/h), pause freezes `tick`, the camera key, a scenario crash, exit, then **walking to the nearest healthy parked car by steering input in camera space** (no teleporting), stealing it, ramp airborne and landed, mobile HUD rects inside a 390×844 viewport, the touch E button, and zero console or page errors. Writes `artifacts/playtest-report.json`.
- `source/scripts/capture.mjs`: drives scenarios through `window.game`, waits for `document.fonts.ready` plus 420 ms for HUD transitions, saves 10 PNGs (arrival, driving, drift, coast, crash, exit, ramp, pause, mobile, overview), writes `capture-report.json` with game state at each shot, and exits non-zero on any browser error.

## 3. Game design & direction

**Core loop.** You spawn on foot (`startGame`: player at −165.3, 47) right next to car 0, a coral Comet GT. The `#interaction` card already reads "Take the wheel · Comet GT · Sport coupe". From there: E to enter → drive → crash → health reaches 0 → toast "WELL, THAT WAS A GOOD RUN." → E to exit → walk → E on any healthy car. A spare compact (car 27) is parked deliberately just behind the spawn so the first wreck-and-repeat is easy ("The corner store has a spare ride", `logic.js:28`).

**Goals.** There are none by design. The only scoring is passive stats (`steals`, `wrecks`, `collisions`, `distance`, `topSpeed`), exposed via `getState().stats` but not shown as a score. Copy tone: "Yours for the afternoon.", "No destination required."

**Balance (`balance.js`, frozen `B`).** All tuning lives in one object:
- World: `seed 73129`, `carCount 62`, `trafficCount 26`, `particleCount 220`, `skidCount 900`, `roadSpacing 88`, `roadHalf 10`, `worldEdge 218`, `fixedDt 1/60`.
- On foot: `walkSpeed 4.3`, `runSpeed 7.6`, `interactionRange 5.2` (all in m/s and m).
- Per-type parallel `Float32Array`s indexed by type 0–5 (Comet GT, Vista Cruiser, Pico, Sundowner, Atlas Van, Rallye): `carLength`, `carWidth`, `carTopSpeed` (49/36/35/42/30/45 m/s), `carAcceleration` (13/8.5/10.5/11/7/12), `carMass` (1.05/1.35/.85/1.2/1.75/1.1). The sport coupe is fastest; the van is heaviest and slowest.
- Palettes: 10 car colours, 6 district names.
- `validateBalance()` asserts basic invariants at boot (traffic < cars, dt > 0, array lengths match names).

**Damage economy (`logic.js` `damage`).** Impacts below 3.4 m/s are ignored. Above that, health drops by `(power−2)*2.3`, followed by a 0.35 s `hitCooldown`. Acceleration scales with health (`.4+.6*health/100`), so a damaged car feels weaker. Below 45 health the car smokes; at 0 it is "TOTALED", throttle is forced to 0, and you can't re-enter it. Hard landings (`landing>5`) also cause damage. Recovery (`R`) moves the car to a clear lane but explicitly **never repairs** it.

**City / board structure (`cityData.js`).** A 5×5 road grid at x/z ∈ {−176, −88, 0, 88, 176}, which gives 4×4 blocks of 88 m. Each block holds 4 randomized buildings (seeded LCG), except two parks (kind 0, "Palm Square" fountain) and the filling station (kind 1, "FILL UP & GO" / "SOL 24/7"). Perimeter rows of beachfront shops (x=203) and a south row (z=−205) close it in. The beach, sea, boardwalk, sea wall, ramp, pier, lifeguard hut and sailboats sit on the west edge (`world.js`). Districts are a plain if-chain over player position (`walk`: `x<-150?1:z<-90?3:x>80?4:z>105?5:x<-50?2:0`).

**Traffic routes.** 12 closed rectangular lane loops: 6 rectangles × clockwise and counter-clockwise, each offset ±4.7 m so cars always keep right. AI follows the 4 corners of its loop.

**Vehicles (`vehicles.js`).** Each car is built from scaled unit boxes plus a custom 8-vertex sloped glass cabin `BufferGeometry` (the "rake" that gives the coupe its silhouette). Type tweaks: the van gets a tall box, the wagon gets roof rails, the open-top cruiser gets seats and a raked windshield, the coupe and sedan get spoilers. Every car has bumpers, square head and tail lamps, a plate, wheel arches, 4 wheel pivots (front pair steers), a hidden "cracked glass" group, and a fake blob shadow plane.

**Progression.** None. Variety comes from 6 car types with different handling and 6 districts named on a banner as you cross them.

**Game feel**
- **Physics:** arcade bicycle-ish model in `driveCars`. Velocity is split into forward and side components. Side grip is 7.4/s normally and 1.35/s on handbrake, so the handbrake causes slides. Yaw rate = steer × forward / (3.25 + |forward|·.15), multiplied ×1.55 on handbrake. Momentum stays in world space.
- **Body motion:** roll follows lateral yaw·speed, pitch follows throttle (squat and dive), a little bob comes from `wheelSpin`, and the car pitches on landing.
- **Skid marks:** instanced quads joined between successive wheel contact points.
- **Particles:** 3 kinds — orange sparks at the impact normal, grey smoke on damaged cars, and dust when drifting or landing.
- **Visible damage:** paint darkens up to 45%, the chassis shortens, the hood buckles, the bumper drops, the cabin squashes, glass cracks below 55 health, and wheels splay below 22.
- **Screen shake** from `impact[i]`, decaying with `exp(-8dt)`.
- **On foot:** pushing against a moving car makes you stumble, and exiting at more than 12 m/s does too (walk speed ×0.25).

**Camera (`board.js` `updateCamera`).** Three modes: chase, high and fixed 45° overview. Chase distance and height grow with speed (`15.5+speed*.07`, `7.1+speed*.03`), and FOV widens by up to +6°. The look target leads in the heading direction by up to 7 m. On foot, the target blends 35% toward the nearest car so both stay in frame. Portrait screens push the camera 25% further out. **Occlusion lift:** 4 samples along the camera-to-target segment raise the camera above any roof it would pass through. Drag-orbit decays back to centre after 3 s. All smoothing is frame-rate independent (`1-Math.exp(-dt*k)`). The sun shadow frustum follows the player, snapped to a 10 m grid.

**Audio (`audio.js`).** Entirely synthesized; no files.
- Engine: sawtooth oscillator → lowpass (180 + speed·10 Hz) → gain. Fake gears come from `speed%11`, which creates RPM saw-teeth.
- Crash: one 0.45 s decaying white-noise buffer through a 950 Hz lowpass, with gain set by impact strength.
- Horn: a 330 Hz square blip.
- Audio starts on the first user gesture, and M toggles it.

**UI/HUD (`index.html`, `style.css`, `board.js` `updateUI`).**
- **Telemetry and map:** brand block top-left ("PALM BAY · FREE ROAM · TAKE THE LONG WAY."), district banner top-centre, minimap card bottom-left (pre-rendered base canvas, rotating player arrow, car dots), telemetry bottom-right. Telemetry shows huge Barlow Condensed speed digits, a gear letter, 12 skewed speed ticks (last 3 turn orange) and a condition bar labelled CONDITION/DAMAGED/CRITICAL/TOTALED.
- **Prompts and messages:** contextual `#interaction` card with an orange E keycap; event toasts; a dismissible welcome card; a pause card ("Taking a breather."); a loading screen ("Finding a little sunshine…").
- **Controls bar:** labels change by mode (Walk/Drive, Run/Handbrake).
- **Efficiency:** DOM writes are dirty-checked (`lastSpeed`, `lastHealth`, …) and throttled to every 80 ms.

**Art direction.**
- **Palette:** pastel "golden hour coastal".
- **Facades:** 9 pastel tones (peach, sand, coral, teal, sage, cream, mauve, orange, blue).
- **Ground:** road 0x5d7276, sand 0xe8d5a1, water 0x64b4bc, sky and fog 0xc0dddb.
- **HUD:** cream `#fff8e8` on transparent, with coral `#f57950` as the accent.
- **Style:** no textures except canvas-drawn shop signs. Detail comes from silhouette elements: parapets, awnings in alternating stripes, window sills, rooftop housings, palms with faceted ribbon fronds, and crosswalk rhythm.

## 4. Architecture

| Module | Role | Touches DOM/Three? |
| --- | --- | --- |
| `balance.js` | Frozen tuning constants `B` and `validateBalance()` | No |
| `gameData.js` | `allocateGameData(b, city)`: one flat state object `s` with **Struct-of-Arrays** typed arrays (cars ×62, particles ×220, skids ×900) | No |
| `cityData.js` | `makeCityData(b)`: seeded layout of buildings, parks, roads and lane routes, plus AABB collider arrays (`collX/Z/W/D/H`, capacity 1024); `addCollider` | No |
| `logic.js` | **Pure simulation**: `startGame`, `tick`, `interact`, `recover`, `blocked`, `setScenario`, `setCamera`, `random`, `notify`; internal `driveCars`, `collideWorld`, `collideCars`, `damage`, `particles`, `addSkid`, `walk` | No |
| `world.js` | `buildWorld(scene, city)`: procedural static city batched by colour and merged; signs (CanvasTexture); instanced signal lamps; **also adds colliders** for palms, trees and pumps | Three |
| `vehicles.js` | `createCar(b,type,color)`, `createPlayer()`: box-built rigs with named parts for deformation | Three |
| `board.js` | "Presentation": renderer, lights, camera, input, `readInput`, `render`, `updateEntities` (state → meshes), `updateUI`, minimap, pause, `resetPresentation` | DOM + Three |
| `audio.js` | `createAudio`, `startAudio`, `updateAudio` (reads state and events), `horn` | Web Audio |
| `main.js` | Boot, fixed-step loop, `window.game` QA API | DOM |

**Main loop (`main.js`).** `requestAnimationFrame` measures `dt`, clamps it to 0.1 s and adds it to an accumulator. While accumulator ≥ `B.fixedDt` (1/60) it calls `Logic.tick`. It then renders once per frame with `Math.min(dt,.04)` for camera smoothing. Input is sampled into `s.input*` once per frame before the ticks. When `board.manual` is set (`?test=1`), the real-time loop stops simulating but keeps rendering, and time only moves through `game.step()`.

**Pure logic vs rendering.**
- `logic.js` imports nothing. It reads input from plain fields (`s.inputForward`, `s.inputSteer`, `s.inputBrake`, `s.inputRun`, `s.cameraYaw`), which is how the Node tests and the browser API drive it the same way.
- All randomness goes through `random(s)`, an LCG stored in `s.rng`, so whole runs are deterministic.
- Logic tells presentation about events through a single "latest event" register (`notify` sets `eventId++`, `eventType`, `eventCar`, `eventStrength`). Board and audio each keep their own `lastEvent` and react when `eventId` changes. Event codes: 1 entered, 2 exited, 3 collision, 4 wrecked, 6 tried a wreck, 7 recovered.

**State.** One mutable object, no classes. Per-car data is in parallel typed arrays indexed by car id. `s.mode[i]`: 0 parked/idle, 1 AI traffic, 2 player-owned. `s.controlled` (−1 means on foot) and `s.nearest` drive everything.

**Data-driven.** Tuning lives in `B`, layout in `cityData`, per-type stats in arrays. The source README credits "the data-oriented design skill" for the split into balance, gameData, logic and board.

## 5. Key techniques (with code)

### 5.1 Fixed-step simulation with accumulator plus a manual-stepping test mode
A deterministic 60 Hz sim, decoupled from render rate, which an agent can freeze and step. `source/src/main.js`:
```js
let last=performance.now(),accumulator=0;
function frame(now) {
  const dt=Math.min((now-last)/1000,.1);last=now;
  if(!board.paused&&!board.manual) {
    Board.readInput(board,state);accumulator+=dt;
    while(accumulator>=B.fixedDt){Logic.tick(state,B,B.fixedDt);accumulator-=B.fixedDt;}
  }
  Board.render(board,state,B,Math.min(dt,.04),now/1000);
  requestAnimationFrame(frame);
}
...
function advance(seconds=1/60,input={}) {
  board.manual=true;
  state.inputForward=input.forward||0;state.inputSteer=input.steer||0;state.inputBrake=input.brake?1:0;state.inputRun=input.run?1:0;state.cameraYaw=board.cameraAngle;
  const frames=Math.max(0,Math.round(Math.min(seconds,120)/B.fixedDt));
  if(!board.paused)for(let f=0;f<frames;f++)Logic.tick(state,B,B.fixedDt);
  Board.render(board,state,B,1,performance.now()/1000,true);return snapshot();
}
```

### 5.2 An agent-facing QA API (`window.game`) with JSON snapshots and live-sim scenarios
The snapshot uses documented units and coordinate conventions, rounds values to fixed decimals, and reports renderer stats. Scenarios set up real sim state; they don't fake rendered states. `source/src/main.js`:
```js
const snapshot=()=>({
  ready:true,version:1,coordinates:'meters; +x east, +z south; heading 0 north, clockwise radians',
  time:+state.time.toFixed(3),tick:state.tick,paused:board.paused,mode:state.controlled<0?'walking':'driving',
  ...
  renderer:{calls:board.renderer.info.render.calls,triangles:board.renderer.info.render.triangles,fps:+board.fps.toFixed(1)},
});
window.game=Object.freeze({
  getState:snapshot, step:advance,
  interact(){Logic.interact(state,B);Board.render(board,state,B,1/60,performance.now()/1000,true);return snapshot();},
  scenario(name='walking'){Logic.setScenario(state,B,name);Board.resetPresentation(board);Board.render(board,state,B,1,performance.now()/1000,true);return snapshot();},
  ...
  screenshot(){Board.render(board,state,B,1/60,performance.now()/1000);return board.renderer.domElement.toDataURL('image/png');},
});
window.render_game_to_text=()=>JSON.stringify(snapshot());
window.advanceTime=milliseconds=>advance(milliseconds/1000,{forward:state.inputForward,steer:state.inputSteer,brake:state.inputBrake,run:state.inputRun});
```
And in `logic.js`:
```js
// Review scenarios share the same live simulation. No fake rendered states.
export function setScenario(s,b,name) {
  startGame(s,b);
  if(name==='driving'||name==='coast'||name==='crash'||name==='ramp') {
    s.controlled=0;s.mode[0]=2;s.steals=1;s.nearest=-1;
    if(name==='crash'){s.x[0]=-3;s.z[0]=-30;s.angle[0]=-Math.PI/2;s.vx[0]=-42;}
    if(name==='ramp'){s.x[0]=s.city.rampX;s.z[0]=s.city.rampZ+28;s.angle[0]=0;s.vz[0]=-27;}
    ...
```

### 5.3 Struct-of-Arrays state with preallocated ring buffers
No objects are allocated per frame. Particles and skids reuse slots through a cursor modulo the pool size. `source/src/gameData.js`:
```js
for (const k of ['x','z','y','vx','vz','vy','angle','speed','steer','health','hitCooldown','impact','roll','pitch','wheelSpin','aiWait','aiStuck','aiTargetSpeed','lastSkidLX','lastSkidLZ','lastSkidRX','lastSkidRZ']) s[k] = new Float32Array(b.carCount);
for (const k of ['type','color','mode','route','routePoint','countedWreck','skidding']) s[k] = new Uint8Array(b.carCount);
for (const k of ['px','py','pz','pvx','pvy','pvz','pLife','pMaxLife','pSize']) s[k] = new Float32Array(b.particleCount);
```
`logic.js` `addSkid`: `const k=s.skidCursor++%b.skidCount; ... s.skidLife[k]=24;`. On the render side, each pool maps to one `InstancedMesh` (5.7).

### 5.4 Arcade car model: forward/side decomposition with grip, handbrake and speed-scaled yaw
`source/src/logic.js` `driveCars`:
```js
let forward=s.vx[i]*sa-s.vz[i]*ca,side=s.vx[i]*ca+s.vz[i]*sa,throttle=0,steer=0,brake=0;
...
s.steer[i]+=(steer*.53-s.steer[i])*Math.min(1,dt*9);
if(s.health[i]<=0)throttle=0;
if(s.y[i]<.3) {
  const accel=b.carAcceleration[type]*(.4+.6*s.health[i]/100);
  if(throttle>=0)forward+=throttle*accel*dt*Math.max(0,1-Math.max(0,forward)/b.carTopSpeed[type]*.65);
  else forward+=throttle*(forward>1?23:accel*.65)*dt*Math.max(.1,1-Math.max(0,-forward)/13);
  const drag=s.mode[i]===0&&i!==s.controlled?1.5:.035;
  forward*=Math.exp(-(drag+Math.abs(forward)*.0012+(brake?1.65:0))*dt);
  const grip=brake?1.35:7.4;side*=Math.exp(-grip*dt);
  const yaw=-(s.steer[i])*forward/(3.25+Math.abs(forward)*.15)*(brake?1.55:1);
  s.angle[i]+=yaw*dt;
  // Momentum remains in world space: steering gradually bends the velocity.
  s.vx[i]=sa*forward+ca*side;s.vz[i]=-ca*forward+sa*side;
  s.roll[i]+=(-yaw*forward*.006-s.roll[i])*dt*7;
  s.pitch[i]+=(-throttle*.027*Math.min(1,Math.abs(forward)/5)-s.pitch[i])*dt*7;
```
Notable details: exponential decay (`Math.exp(-k*dt)`) instead of linear friction, a damaged car loses acceleration, S acts as brake first (23 m/s²) and then as reverse, and steering input is low-pass filtered.

### 5.5 Two-circle car vs AABB collision with impact damage and spin
Each car is two circles (front and rear axle). Each circle is pushed out of building AABBs along the closest-point normal, velocity is reflected ×1.3, and the car gets a torque kick plus damage. `source/src/logic.js` `collideWorld`:
```js
for(let end=-1;end<=1;end+=2) {
  let cx=s.x[i]+sa*offset*end,cz=s.z[i]-ca*offset*end;
  for(let j=0;j<city.colliderCount;j++) {
    if(s.y[i]>city.collH[j])continue;
    const dx=cx-city.collX[j],dz=cz-city.collZ[j],w=city.collW[j],d=city.collD[j];
    if(Math.abs(dx)>w+r||Math.abs(dz)>d+r)continue;
    let nx=dx-clamp(dx,-w,w),nz=dz-clamp(dz,-d,d),dist2=nx*nx+nz*nz;
    if(dist2<r*r) {
      let dist=Math.sqrt(dist2),penetration=r-dist;
      if(dist<.0001){ /* center inside box: pick the shallowest axis */ ... }else{nx/=dist;nz/=dist;}
      s.x[i]+=nx*penetration;s.z[i]+=nz*penetration;cx+=nx*penetration;cz+=nz*penetration;
      const impact=-(s.vx[i]*nx+s.vz[i]*nz);
      if(impact>0){s.vx[i]+=nx*impact*1.3;s.vz[i]+=nz*impact*1.3;s.angle[i]+=end*(nx*ca+nz*sa)*Math.min(.13,impact*.006);damage(s,b,i,impact,nx,nz);}
    }
  }
}
```
`if(s.y[i]>city.collH[j])continue;` means an airborne car can clear low obstacles. Car-to-car (`collideCars`) uses 2×2 circle pairs with a mass-weighted impulse (`relative*1.25/(1/mi+1/mj)`), and on hard hits it stalls AI traffic (`aiWait=1`).

### 5.6 Lane-following traffic AI with junction phases, a forward probe and off-screen recycling
`source/src/logic.js`:
```js
// Alternating junction priority prevents perpendicular streams from deadlocking.
const vertical=Math.abs(ca)>.7,green=(Math.floor(s.time/9)%2===0)===vertical;
if(!green)for(let r=0;r<s.city.roads.length;r++) {
  const ahead=vertical?(s.city.roads[r]-s.z[i])*-ca:(s.city.roads[r]-s.x[i])*sa;
  if(ahead>13&&ahead<30)target=Math.min(target,Math.max(0,(ahead-15)*1.6));
}
// A forward lane probe lets traffic queue around collisions and stopped cars.
for(let j=0;j<s.carCount;j++) if(j!==i) {const rx=s.x[j]-s.x[i],rz=s.z[j]-s.z[i],along=rx*sa-rz*ca,lateral=rx*ca+rz*sa;if(along>0&&along<9+Math.max(forward,0)*.6&&Math.abs(lateral)<2.45){const crossing=Math.abs(Math.cos(a-s.angle[j]))<.45;if(!crossing||!green||along<5.5)target=Math.min(target,Math.max(0,(along-5)*1.2));}}
s.aiWait[i]=Math.max(0,s.aiWait[i]-dt);if(s.aiWait[i]>0)target=0;
throttle=clamp((target-forward)*.7,-1,1);
```
Steering aims at a lookahead point projected along the current segment axis, not at the corner itself, which keeps cars centred in their lane (REVIEW item 5). Cars stuck for more than 18 s **and** more than 160 m from the player respawn on their route at a spot that is clear and also more than 160 m from the player. The player never sees a teleport. The traffic lights in `board.js render` use the same `floor(time/9)%2` phase to recolour two instanced lamp meshes.

### 5.7 Static city merged by colour, dynamic pools as InstancedMesh
The whole static city becomes about one draw call per colour. `source/src/world.js`:
```js
function shape(geometry,color,x,y,z,sx,sy,sz,rx=0,ry=0,rz=0) {
  let batch=batches.get(color);if(!batch){batch=[];batches.set(color,batch);}
  pos.set(x,y,z);scale.set(sx,sy,sz);euler.set(rx,ry,rz);q.setFromEuler(euler);matrix.compose(pos,q,scale);
  const g=geometry.clone();g.applyMatrix4(matrix);batch.push(g);
}
...
for(const [color,geometries] of batches) {
  // Normalize geometries to position/normal only so frond meshes can batch with boxes.
  for(let i=0;i<geometries.length;i++){let g=geometries[i];if(g.index){const replacement=g.toNonIndexed();g.dispose();g=replacement;geometries[i]=g;}g.deleteAttribute('uv');g.computeVertexNormals();}
  const twoSided=color===0x4e936e||color===0x6fa676||color===0xfff2d7;
  const merged=mergeGeometries(geometries,false);const material=new THREE.MeshStandardMaterial({color,roughness:1,metalness:0,side:twoSided?THREE.DoubleSide:THREE.FrontSide});
  const mesh=new THREE.Mesh(merged,material);mesh.castShadow=color!==C.road&&color!==C.water&&color!==C.walk&&color!==C.sand&&color!==C.grass&&color!==C.curb;mesh.receiveShadow=true;mesh.matrixAutoUpdate=false;mesh.updateMatrix();scene.add(mesh);staticMeshes.push(mesh);
  for(const g of geometries)g.dispose();
}
```
Converting to non-indexed geometry and calling `computeVertexNormals()` gives true per-face normals, which is the flat-shaded look with no shading bands (REVIEW item 9). Flat ground receives shadows but doesn't cast them. Particles (220) and skids (900) are each one `InstancedMesh` with `DynamicDrawUsage`; dead slots are hidden by scaling them to 0.

### 5.8 Procedural damage deformation driven by one scalar
`source/src/board.js` `updateEntities` maps `damage = 1 - health/100` onto named parts that `createCar` returns:
```js
car.paintMaterial.color.copy(car.paintColor).multiplyScalar(1-damage*.45);
car.chassis.scale.z=b.carLength[s.type[i]]*.91*(1-damage*.12);
car.hood.rotation.x=-damage*.34;car.hood.position.y=.93-damage*.13;car.hood.scale.x=b.carWidth[s.type[i]]*.96*(1-damage*.14);
car.frontBumper.rotation.z=damage*.12;car.frontBumper.position.y=.54-damage*.2;
car.trunk.rotation.x=damage*.08;car.cracked.visible=health<55;car.cabin.rotation.z=health<=0?.07:0;car.cabin.scale.y=1-damage*.16;
for(let j=0;j<4;j++){car.wheels[j].rotation.y=j%2===0?s.steer[i]:0;car.hubs[j].rotation.x=s.wheelSpin[i];car.wheels[j].rotation.z=health<22?(j%2?-.1:.13):0;}
```
`vehicles.js` makes this per-car tint possible by cloning the shared paint material for each car (`paintMaterial=mat(paint).clone()` and re-pointing meshes to it), while every other part shares cached materials.

### 5.9 Chase camera with speed scaling, look-ahead and roof-occlusion lift
`source/src/board.js` `updateCamera`:
```js
const distance=(wide?31:high?27:driving?15.5+speed*.07:19)*(portrait?1.25:1);
const height=(wide?31:high?26:driving?7.1+speed*.03:7.5)*(portrait?1.15:1);
const lookahead=driving?Math.min(7,s.speed[i]*.17):3.5;
const near=!driving&&s.nearest>=0;
const tx=(near?s.playerX*.65+s.x[s.nearest]*.35:s.playerX)+Math.sin(angle)*lookahead,tz=s.playerZ-Math.cos(angle)*lookahead;
v.target.lerp(v.look.set(tx,1+(driving?s.y[i]*.65:0),tz),snap?1:1-Math.exp(-dt*7));
v.desired.set(v.target.x-Math.sin(v.cameraAngle)*distance,v.target.y+height,v.target.z+Math.cos(v.cameraAngle)*distance);
// Lift the camera above intervening rooftops, preserving a clear player silhouette.
const city=s.city;
for(let sample=2;sample<=5;sample++) {
  const f=sample/5,cx=v.target.x+(v.desired.x-v.target.x)*f,cz=v.target.z+(v.desired.z-v.target.z)*f;
  for(let j=0;j<city.colliderCount;j++)if(city.collH[j]>3&&Math.abs(cx-city.collX[j])<city.collW[j]+1.4&&Math.abs(cz-city.collZ[j])<city.collD[j]+1.4){v.desired.y=Math.max(v.desired.y,(city.collH[j]+3-v.target.y)/f+v.target.y);}
}
v.camera.position.lerp(v.desired,snap?1:1-Math.exp(-dt*5));
```
The camera reuses the sim's collider arrays as its occlusion query, so it needs no raycasts. A `snap` flag skips smoothing after a scenario or restart, so screenshots are taken at a settled framing.

### 5.10 Joined skid marks and camera-relative walking
Skid marks join the previous and current rear-wheel contact points, so each segment's orientation follows the actual travel direction (REVIEW item 10). `source/src/logic.js`:
```js
if(i===s.controlled&&Math.abs(forward)>7&&(brake||Math.abs(side)>3.8)) {
  const lx=s.x[i]-ca*.82-sa*1.35,lz=s.z[i]-sa*.82+ca*1.35,rx=s.x[i]+ca*.82-sa*1.35,rz=s.z[i]+sa*.82+ca*1.35;
  if(s.skidding[i]&&s.tick%3===0){
    const ldx=lx-s.lastSkidLX[i],ldz=lz-s.lastSkidLZ[i],rdx=rx-s.lastSkidRX[i],rdz=rz-s.lastSkidRZ[i];
    addSkid(s,b,(lx+s.lastSkidLX[i])*.5,(lz+s.lastSkidLZ[i])*.5,Math.atan2(ldx,-ldz),Math.sqrt(ldx*ldx+ldz*ldz)+.05);
    addSkid(s,b,(rx+s.lastSkidRX[i])*.5,(rz+s.lastSkidRZ[i])*.5,Math.atan2(rdx,-rdz),Math.sqrt(rdx*rdx+rdz*rdz)+.05);
  }
  if(!s.skidding[i]||s.tick%3===0){s.lastSkidLX[i]=lx;s.lastSkidLZ[i]=lz;s.lastSkidRX[i]=rx;s.lastSkidRZ[i]=rz;}
```
Walking (`walk`) rotates input by `s.cameraYaw` so W always moves into the view. It resolves X and Z separately against colliders, which gives cheap wall sliding: `if(!blocked(s.city,s.playerX+dx,s.playerZ,.38))…; if(!blocked(s.city,s.playerX,s.playerZ+dz,.38))…`.

### 5.11 Minimap from a pre-rendered base canvas
`board.js` `makeMap` paints the roads, buildings and parks once into an 880×880 off-screen canvas. Each UI tick, `renderMap` does a single `drawImage` offset by the player position, draws car dots within range (wrecks in a different colour) and draws a rotated arrow. This is cheap, and the map always stays consistent with `cityData`.

## 6. Reusable patterns & lessons

- **Split tuning, state, pure sim and presentation.** Use `balance.js` → `gameData.js` → `logic.js` → `board.js`. With pure logic, `node --test` can run 5 minutes of simulated traffic in milliseconds with no browser, and those tests found real bugs (traffic deadlock).
- **Make the game agent-drivable from day one.** Provide `?test=1` manual stepping, `getState()` JSON with documented conventions, `scenario(name)` presets built from *live* sim state, a `setHUD(false)` toggle, and `screenshot()` (renderer created with `preserveDrawingBuffer:true`). Also expose the conventional `window.render_game_to_text` and `window.advanceTime(ms)` hooks.
- **Write playtests as narratives of the core loop.** Each check is a sentence the reviewer can read ("A fresh car can be reached on foot after the crash"). Ban shortcuts in the tests themselves: no teleports, no health edits.
- **Self-critique loop:** capture → write numbered "Problems found and corrected" → recapture. Keep a capture index that says what each screenshot proves.
- **Determinism:** one seeded LCG for both world generation and simulation, fixed dt, and no `Math.random` in logic. Audio noise uses `Math.random`, which is fine because it's presentation.
- **One-slot event bus** (`eventId` counter + type/car/strength). Multiple consumers (HUD toasts, audio) detect changes independently, with no callbacks and no allocation.
- **Frame-rate-independent smoothing** everywhere: `x += (target-x)*(1-Math.exp(-dt*k))`.
- **Draw-call budget:** merge static geometry per material colour and use `InstancedMesh` pools for transient effects. Cap DPR at 1.5 and the shadow map at 2048 with a player-following, grid-snapped frustum.
- **Readable low-poly without textures:** silhouette elements (parapets, awnings, sills, roof housings), alternating-stripe awnings, canvas-text signs for identity, landmark buildings near spawn, and a fake blob shadow under each car plus real shadows.
- **Design tone through copy.** Toast and HUD text carries the "lazy sunny afternoon" fantasy and makes failure feel fine ("WELL, THAT WAS A GOOD RUN.").
- **Onboarding by placement.** Spawn beside a car with the prompt already showing, and park a spare car just behind spawn for the first repeat of the loop.
- **Reproducibility:** pin the lockfile and set Vite `base:'./'` with a `manualChunks` split, so the build is byte-stable and verifiable with SHA-256 manifests.

## 7. Weak spots / gotchas

- **The rendering module mutates simulation data.** `world.js` `buildWorld` calls `addCollider` for palms, trees, fountains and pumps after `makeCityData`. In the browser the sim collides with them, but the Node tests (no `buildWorld`) don't see them. Tests and game diverge, and collider count depends on render code. Put all colliders in `cityData.js`.
- **Fixed collider capacity.** `collX`… are `Float32Array(1024)` with no bounds check in `addCollider`. Overflowing it silently drops writes.
- **O(n²) and linear scans:** `collideCars` (62² pairs), the AI forward probe (each car loops over all cars), `blocked()`, `collideWorld` and the camera occlusion test all loop over every collider. That's fine at this scale but won't scale. Use a spatial grid.
- **Signal phase duplicated:** `Math.floor(s.time/9)%2` appears in both `logic.js` and `board.js render`. They can drift apart if one changes; store the phase in state.
- **Dense, minified-style source.** Many statements per line and single-letter names (`s`, `b`, `v`) make the code hard to edit. Expand it if you copy it.
- **Inconsistent "gear" logic:** the HUD gear uses `floor(kph/38)+1` and the audio uses `floor(mps/11)`.
- **Board uses magic numbers** (e.g. `−149.5/−26.5` identifies the motel building by position; `s.x[27]` is the spare car). Fragile if the seed or layout changes.
- **`preserveDrawingBuffer:true`** is always on to support `screenshot()`, which can cost performance on some GPUs. Enabling it only in test mode would be better.
- **Single-event register:** if two events fire in the same tick (e.g. collision and wreck), only the last survives for the HUD and audio.
- **Wheels:** `wheels[j].rotation.y` steers indices where `j%2===0`. Given the loop order (x outer, z inner), that's the front-left and front-right pair only by coincidence of `z=-l*.29` coming first. It works, but it's implicit.
- **Recover (R)** searches only straight lanes at road +4.7 and can teleport the car far away. It also always faces 0 or π/2 regardless of travel direction.
- **Scope limits by design:** no pedestrians, police or missions, and no persistence. Collisions use 2D circles with a height cutoff only, the ramp is a hard-coded single box region, and there is no slope physics elsewhere.
- **Source recovery caveat:** `source/` is the exact one-shot output. Later fixes (ramp etc.) are deliberately excluded, so known original bugs remain.
