# Prompt patterns: how people actually asked GPT-6.3 Astra for games

Sources: `JackChen-me/awesome-gpt-6.3-astra-games` (24 games with the creator's prompt word for word, plus `cases.jsonl` with 381 catalogued games) and `momozi1996/awesome-gpt-6.3-astra-games` (`02-GPT-6.3-Astra-提示词.md`: 58 prompt units from 24 posts, some multi-turn). Prompts belong to their creators; links point to the original posts. AAA / photorealistic / 60 fps in a prompt is the *goal the creator set*, not a verified result.

## 1. What the catalogue says (381 games, Dec 11–19 2026)

| Type | Count | | Stack named | Count |
|---|---|---|---|---|
| action | 89 | | not stated / other | 263 |
| other | 73 | | Three.js | 62 |
| racing | 56 | | Blender + Three.js | 17 |
| simulation | 48 | | Unreal (± Blender) | 19 |
| shooter | 33 | | Blender only | 8 |
| rpg | 27 | | Godot | 6 |
| sports | 18 | | Roblox | 3 |
| strategy / platformer | 12 / 12 | | Unity | 1 |
| puzzle / fighting | 8 / 5 | | | |

Takeaways: the browser (Three.js, often WebGPU with a WebGL2 fallback) dominates. Racing, flight, boats and open worlds are over-represented because they show off rendering and "sense of speed" in a short video. Many prompts also ask for a **trailer/replay MP4**, because the game was made to be posted.

## 2. The five prompt archetypes

### A. The one-liner ("go crazy")
The model picks the genre, scope and art direction. Results vary a lot, but this produced some of the most viral entries.
- *"make me a browser game i will go viral on X for"*: Pocket Atlas (countries as pool tables), by Harvey. [post](https://x.com/yorkeccak/status/2131731409853370508)
- *"You're the most capable model in the world, Build something that shows off just how capable and creative you are I'll be posting this, so Go crazy"*: Skybound (floating-island flight), by agim. [post](https://x.com/aGim_asf/status/2131704449731018900)
- *"MAKE AN FPS, EVERYTHING ULTRA REALISTIC then make a beautiful trailer mp4"*: Bajamar, by Juanjo Sanchez.
- *"海賊船で大砲で撃ち合うゲーム作って"* ("make a game where pirate ships fire cannons at each other"): BLACKTIDE, by あかくま屋.

### B. The feature-list "AAA" prompt
One dense paragraph: genre + "inspired by <famous game>" + a long list of rendering features + "everything procedural / no external assets" + "continuously test and refine". The Token Gremlin series (Hollow Wake, Shuto/Edenfall, Vesper's Requiem, Sunwind, Blackrain) all use this shape, usually with a second "AAA polishing pass" prompt.
Typical pieces: `photorealistic, AAA-quality <view> <genre> in Three.js` · `inspired by <game>` · setting nouns (cathedral, flooded courtyards, wet streets…) · rendering list (volumetric fog, reflections, cinematic lighting, PBR, post) · `Make everything fully procedural, without external assets` · `Prioritize <2-3 things>`.
Weakness: it names features rather than an experience, so results lean towards tech demos.

### C. The experience / scene-script prompt (strongest results)
Describes what the player **sees and feels moment to moment**, gives a few hard constraints, and leaves the implementation to the model. Storm Passage, Last Trace, Rubcraft and the storm-run fishing boat use this shape.

Storm Passage, by goldtooth.exe ([source repo](https://github.com/0xGoldTooth/storm-passage/blob/main/prompt.md)), analysed in detail in this pack:
```text
Build a playable 3D scene in the browser where I can pilot a boat across a raging sea. Let me control the boat with WASD and use the mouse to look around as I steer.

I want the storm to feel real down to the smallest splash. Vary the height, spacing, and force of the waves so the sea feels unpredictable. When the bow slams into a wave, I want to see water break over the deck and the wind carry away the fine spray. Give the scene strong, high-contrast lighting, with lightning that briefly reveals the shape of the waves in the dark.

Use the WebGPU blueprint as a reference. You have the freedom to change any part of the approach if it makes the result more convincing.

Play it yourself and watch how the boat, water, and light interact from different angles. Keep refining anything that gives away the simulation. Only show me the finished scene when, in your judgment, it's virtually indistinguishable from real footage.
```
Why it works: sensory, concrete moments ("bow slams into a wave… wind carry away the fine spray"); controls stated; freedom given on the method; a self-playtest loop with a clear stopping rule.

Last Trace, by Avenox ([post](https://x.com/Avenoxai/status/2131506593590116819)) is the gold standard for a **mechanic-as-story** prompt: "Two laps. On lap two, the road is gone". The first lap's recorded trajectory becomes the only rail on lap two. It requires the trick to be real ("Record the actual first-lap trajectory in 3D and use those samples for both the solid rail and the ghost. Changing the first lap must change the second"), demands a test that proves skill ("a mistimed release misses the catch"), and ends with an exact video spec (2,400 frames, 60 fps, 1920×1080, H.264 yuv420p, AAC, faststart, verified with ffprobe).

### D. The spec / acceptance-criteria prompt (most reliable)
Written like a work order: an **end state**, a **method** with a review loop, and **files to produce**.

storm-run fishing boat, by Prasenjit ([PROMPT.md](https://github.com/StarKnightt/storm-run/blob/master/PROMPT.md)). Key structure:
- *End state (met only when ALL are true)*: runs from `npm run dev` at 60 fps on an RTX 4060 at 1080p with no console errors; boat physics on 4–8 m swells; the visual targets of a night sea; the lighthouse beam; win condition (reach the harbour → storm calms, first light); audio list; camera list; a 60–75 s cinematic recording spec.
- *Method*: download reference photos into `refs/` first → after each pass take screenshots from **6 fixed viewpoints** into `checks/round-N/` → a separate **critic sub-agent** compares them with the references and lists MAJOR/minor issues, never editing code → fix every MAJOR and repeat until 0 MAJOR or 6 rounds → write README/PROMPT.md → commit locally.
- *Resilience*: "Write progress to PROGRESS.md after each round so the work can resume".

Runway 26, F/A-18 sim, by dumpling.sol ([post](https://x.com/dumpling_sol/status/2134121909222621573)): sectioned WORLD / AIRCRAFT / GRAPHICS / PHYSICS / HUD / CONTROLS / GAMEPLAY / TECH STACK, with hard numbers ("Runway 26, heading 262°, 1,800 m", "takeoff at approximately 145 knots", "Fixed 120 Hz physics timestep", "no gimbal lock"), a full key map, mobile controls, "Open directly into gameplay without a landing page", and "Iterate autonomously for up to one hour, then deploy".

Shibuya Afterglow, by すぐる ([post](https://x.com/SuguruKun_ai/status/2131953276686049459)), translated summary: write `PLAN.md` first (goal, basic flow, controls, win/lose, look, build order); "unattended work: don't stop at *it runs*"; play it with **Playwright**, take screenshots, critique as a harsh reviewer and fix, until it looks finished; building the auto-drive screenshot rig and an fps meter is part of the job, and the pass criteria go in `.logs/`; if something can't be done, finish the rest and list what failed and why; "spend 6 hours". Creator-reported result: about 13 km of roads, 200+ cars, about 1,800 pedestrians, about 500 Blender-made models, plus unrequested extras (in-car view, wipers, car radio).

Cryptbound, by Keijiro Takahashi ([Prompts.md](https://github.com/keijiro/astra-cryptbound/blob/main/Docs/Prompts.md)), Unity, translated summary: a one-path dungeon-crawl roguelite. Arrows move, X attacks, Z blocks; blocking costs stamina; a well-timed block is a parry → cinematic camera → counter prompt → big damage plus stamina refill. Level-ups give skill choices (move speed, combos). Each floor ends with a golem guardian, with staged intro/defeat/next-floor sequences. An **art rule that makes animation cheap**: characters are upper-body only, with hands detached from the torso, so they animate by moving parts instead of bones. About 20 minutes of content, then difficulty ramps endlessly. "Not a prototype: a finished product."

### E. The iterative director (multi-turn)
Short follow-ups that react to what the model built.
- Mossmere, by Ethan Mollick: turn 1 is a rich brief (a procedural fantasy-town diorama with events, relationships, hero parties, wars, an economy and limited player influence; deploy to Netlify). Turn 2 is a correction ("too cartoony… real diorama… emergent stories… procedural monster species"). Turn 3 adds simulation depth (seasons, maturing trees, pollution, dammed rivers). Turns 4–8 are pure pressure ("much more elaborate and beautiful", "more improvements please").
- Off-road exploration, by David Shapiro: a two-hour time box, then corrections that clarify the design pillar ("precut trails misses the point… fords to cross, climbing problems, mud pits… minimal roads, if any").
- Tenochtitlan eagle, by nim: days of stream-of-consciousness direction. The useful bits are **game-feel corrections**: remove auto-avoidance because it makes play boring; on a wall hit, do something cool instead of bouncing; wall-skid with talons → jump → latch (like SSX / Assassin's Creed); "almost everything should be grabbable"; "more forgiving"; "too jerky"; "camera too sensitive". It also runs parallel agents (one for graphics, one for gameplay, one per city).

## 3. Phrases that recur in the strongest prompts
- **Self-verification loop**: "Play it yourself", "take screenshots from N fixed viewpoints", "critic sub-agent… never edits code", "stop when 0 MAJOR or N rounds".
- **Explicit stop condition**: "Only show me the finished scene when… indistinguishable from real footage"; "until the goal is achieved"; time boxes ("2 hours", "6 hours", "up to one hour").
- **"Not a prototype"**: "Do not stop at a prototype", "don't stop at *it runs*".
- **No external assets / build from scratch**: forces procedural geometry, textures and audio (see the code analyses: most sound is synthesised with WebAudio, and most textures are procedural or generated on a canvas).
- **Make the trick real**: require that the visible mechanic is backed by real simulation (Last Trace), with a test proving it.
- **Write the plan first**: `PLAN.md`, a progress file for resumption, and "propose route, moments, controls, risks; wait for approval" (AFTER US guide).
- **Deliverables**: README with credits, PROMPT.md verbatim, local git commits, an MP4 with exact encoding.
- **Open into gameplay**: no landing page; the first frame must be a strong shot.

## 4. A template distilled from the above
```text
Build <TITLE>, an original, playable <view> <genre> that runs in the browser (<stack, e.g. Three.js + WebGPU with WebGL2 fallback, Vite + TypeScript | single self-contained HTML file>).

THE EXPERIENCE
<3–6 sentences of moment-to-moment, sensory description: the opening shot, what the player does in the first 10 seconds, the signature moment, how it ends.>

CORE MECHANIC (make it real)
<The one mechanic the game is about, and the rule that proves it is simulated rather than faked.>

CONTROLS
<full key map; mouse; touch/gamepad if wanted>

LOOK & SOUND
<art direction in a few words; lighting/mood; 3–6 specific visual details; audio list. Everything procedural / no external assets (or: allowed assets).>

SCOPE
<length of play, win/lose, progression; what NOT to build ("avoid extra modes, vehicles…").>

DONE WHEN (all true)
- runs with `<command>`, no console errors, ≥60 fps on <hardware>
- <feature checks>
- <tests that prove the core mechanic>

METHOD
1. Write PLAN.md first (goal, loop, controls, win/lose, look, build order).
2. After each pass, play it yourself; screenshot N fixed viewpoints into checks/round-N/.
3. A critic sub-agent reviews the screenshots and lists MAJOR/minor issues without editing code; fix every MAJOR; stop at 0 MAJOR or N rounds.
4. Keep PROGRESS.md updated; commit locally after each milestone.
5. Write README.md (how to run, controls, credits) and PROMPT.md (this prompt verbatim).
```
