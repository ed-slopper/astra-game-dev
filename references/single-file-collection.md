# Single-file game collection (chloemflowers/awesome-gpt-6.3-astra-game, 168 games)

Source: `sources/chloemflowers_awesome-gpt-6.3-astra-game/games/` (`g001.html` … `g168.html` plus `manifest.json`). The files were analysed statically with grep/perl. None was run. Per-file signals are in the scratch TSV used to build this page, and every number below comes from that scan.

> **Read this first: the collection is much noisier than its title says.** The list scraper took in every HTML file from any repo that mentioned "Astra". Only **36 of the 168 files are real, self-contained Astra-credited games** (kind = `GAME` in the table). The rest are:
> - **59 `blob`**: files from `Reider71164/Astral-Games/storage/gxmes/fruitninja/files/*`. They have an `.html` name but hold binary or encoded data, with no `<html>`, no title and no script. They're useless as reference material.
> - **37 `mirror`**: third-party games or sites that were ripped and re-hosted, not Astra output. They include 28 neal.fun Nuxt pages, Retro Bowl (GameMaker), a Scratch port of Geometry Dash, Territorial.io, Minceraft, the HexGL editor, *Evil Glitch* (js13k 2016) and the 2013 *Astray* Box2D maze, which got in only because its name contains "astra".
> - **13 `stub`**: Vite/dev `index.html` shells that load `/src/main.js` or similar and won't run on their own. The real code is in the original repo.
> - **19 `doc`**: comparison, benchmark and gallery pages. Examples: the NagiFX VFX "COMPARE" pages, which are WebP side-by-sides, the AstralEngine physics broadphase benchmarks, "film room" and "field journal" pages, and a Roblox script portal.
> - **4 `GAME (non-Astra)`**: AdamWen95/game-remakes builds of *Apex Rush* and *Cargo Strike* made by **GPT-6.2 Sol** (g019, g021) and **Gemini 4 Neon** (g027, g030). Their Astra counterparts are g028 and g029, so these are useful for comparing models.
>
> For learning purposes, focus on the 36 `GAME` rows, especially the readable ones in §3.

## 1. Overview & stats

**By kind:** GAME 36 · GAME (non-Astra) 4 · blob 59 · mirror 37 · stub 13 · doc 19 (total 168).

**By manifest category** (Chinese label → English, then real-game count in brackets):

| Category (manifest) | English | Files | of which real GAME |
|---|---|---|---|
| 其他小游戏 | Misc mini-game | 83 | 23 (+2 non-Astra) |
| 街机休闲 | Arcade/Casual | 59 | 0 (all 59 are blobs) |
| 3D 场景 | 3D Scene | 7 | 5 |
| 射击战斗 | Shooter/Combat | 7 | 3 (+2 non-Astra) |
| 模拟经营 | Simulation/Management | 3 | 1 |
| 沙盒建造 | Sandbox/Building | 2 | 1 |
| 角色冒险 | RPG/Adventure | 2 | 2 |
| 竞速驾驶 | Racing/Driving | 2 | 1 |
| 益智解谜 | Puzzle | 2 | 0 |
| 复古街机 | Retro arcade | 1 | 0 |

The manifest categories are unreliable. Most real games are filed as "Misc", and Afterglow (a racer) and Rimefall/Dustwake (sports and racing) are filed elsewhere. For actual genres, see the deep dives.

**Tech stack across the 36 real games** (grep signals):

| Signal | Games | Notes |
|---|---|---|
| Web Audio (`AudioContext`) | 34 | Almost always procedural: oscillators and noise buffers, no audio files. No real game embeds an audio file. The only 3 base64 audio clips in the set are in mirrored third-party games. |
| Touch/pointer input (`pointerdown`/`touchstart`) | 33 | Mobile support is close to standard. |
| Canvas 2D (`getContext('2d')`) | 32 | Either the main renderer or used to paint procedural textures and HUD for three.js. |
| `localStorage` saves | 25 | Best scores, settings, and full world state in Voxel Vale. |
| three.js inlined (~600 KB–1.5 MB minified lib pasted into the file) | 19 | This is why so many files are around 1 MB. |
| three.js via CDN `importmap` (jsDelivr three@0.160–0.180) | 6 | All the swissmarley/webgames titles, plus Skybound and Jellyverse. |
| Base64 embedded images | 9 | E.g. Aura Farmer has 7 MB of PNG art, ASTRA:INK has 50 images, Melon Lab has a fruit atlas. |
| Gamepad API | 7 | |
| Post-processing (EffectComposer/UnrealBloom) | 4 | Bloom gated behind a quality preset. |
| Raw WebGL2 | 1 | ECHOSEA, with its own shader and a Canvas2D fallback. |
| WebGPU (`three.webgpu` + TSL) | 1 | Vanta Pulse, which falls back to WebGL2. |
| PIXI / Phaser / Babylon / cannon / rapier / ammo / Tone.js | 0 | **No game engines or physics libraries.** Every game has its own physics, collision and audio. |

**Size distribution (all 168 files, 81.7 MB total, median 0.07 MB):** <50 KB: 59 · 50–200 KB: 62 · 0.2–1 MB: 24 · 1–3 MB: 17 · >3 MB: 6. Large files are large because of inlined three.js or base64 art. Hand-written game code is typically **20–70 KB** (pure Canvas2D games) or **30–250 KB** on top of three.js.

## 2. Full catalogue table

`kind`: GAME = playable self-contained Astra game · GAME (non-Astra) = other model, same prompt · blob/mirror/stub/doc as explained above. `tech`: renderer + flags (audio = Web Audio, touch, pad = Gamepad, save = localStorage, bloom = post FX, b64img×N = embedded images). Names come from `<title>`, or from the manifest name when there is no title.

| id | name | category (EN) | kind | tech | size MB | original repo |
|---|---|---|---|---|---|---|
| 1 | Geometry Dash | Racing/Driving | mirror | WebGL+Canvas2D · audio,touch,save,b64img×19 | 7.05 | chipmunkgeodash-sys/astral-memes |
| 2 | Aura Farmer | Simulation/Management | GAME | Canvas2D · audio,save,b64img×3 | 6.83 | harshit-dixit-ai/aura-farmer-6-3 |
| 3 | 瓜体实验室 · 半流体西瓜游戏 | 3D Scene | GAME | Canvas2D · audio,touch,save,b64img×2 | 5.02 | Ayi1337/gpt6-astra-one-shot-games |
| 4 | Night Dash · Waterfront Time Trial | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch,save,b64img×2 | 4.11 | AKCodez/night-dash |
| 5 | ASTRA:INK 星墨軌跡 | Misc mini-game | GAME | Canvas2D · audio,touch,save,b64img×50 | 4.67 | liangillian/astra-ink-game |
| 6 | ASTRA — Jelajah Antariksa | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch,save,b64img×6 | 2.96 | RafiulM/gpt-6.3-astra-jelajah-antariksa |
| 7 | GameMaker: Studio - DEBUG console | Retro arcade | mirror | Canvas2D · audio,touch,pad,save | 2.90 | Reider71164/Astral-Games |
| 8 | MINM V6 Richi2! | Sandbox/Building | mirror | WebGL+Canvas2D · save,b64img×2 | 2.73 | chipmunkgeodash-sys/astral-memes |
| 9 | 裂境 3.6.1 奇迹之光　/　迪迦奥特曼 VS 哥� | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch,pad,save | 1.46 | Kevin11Kaikai/liejing-tiga |
| 10 | 北京故宫雪景水晶球 | 3D Scene | GAME | three(inline)+Canvas2D · audio,touch | 1.43 | XinyuWang250428/gpt6-Astra_3.js |
| 11 | 木漏时光 | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch | 1.37 | XinyuWang250428/gpt6-Astra_3.js |
| 12 | 晨雾稻田水车村 | 3D Scene | GAME | three(inline)+Canvas2D · audio,touch | 1.35 | XinyuWang250428/gpt6-Astra_3.js |
| 13 | 雨后紫藤溪谷温室 | 3D Scene | GAME | three(inline)+Canvas2D · audio,touch | 1.35 | XinyuWang250428/gpt6-Astra_3.js |
| 14 | Territorial.io | Misc mini-game | mirror | Canvas2D · touch,save,b64img×1 | 1.34 | chipmunkgeodash-sys/astral-memes |
| 15 | 雨夜便利店 | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch | 1.31 | XinyuWang250428/gpt6-Astra_3.js |
| 16 | 海风之屿 | 3D Scene | GAME | three(inline)+Canvas2D · audio,touch | 1.31 | XinyuWang250428/gpt6-Astra_3.js |
| 17 | EhxkLpa44FjZ5wb | Arcade/Casual | blob | (binary/encoded data, not HTML) | 1.26 | Reider71164/Astral-Games |
| 18 | Flush Rush • Made by Sam | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch,save,b64img×20 | 1.02 | SamDT88/Sams-arcade |
| 19 | 疾风竞速 · Apex Rush | Misc mini-game | GAME (non-Astra) | three(inline) · audio,touch,save,b64img×1 | 0.99 | AdamWen95/game-remakes |
| 20 | Midnight Rush • Made by Sam | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch,save,b64img×3 | 0.96 | SamDT88/Sams-arcade |
| 21 | 运输船 · Cargo Strike | Shooter/Combat | GAME (non-Astra) | three(inline) · audio,touch,save,b64img×1 | 0.95 | AdamWen95/game-remakes |
| 22 | 86X0cZOQ6OKvQCJ | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.97 | Reider71164/Astral-Games |
| 23 | Blitz Drive • Made by Sam | Racing/Driving | GAME | three(inline)+Canvas2D · audio,touch,save | 0.88 | SamDT88/Sams-arcade |
| 24 | giFtvwvxkrxjUwJeo | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.90 | Reider71164/Astral-Games |
| 25 | Mosswing — Small wings. Endless wonder. | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch,save | 0.67 | Ayi1337/gpt6-astra-one-shot-games |
| 26 | Skybound | Misc mini-game | GAME | three(CDN)+Canvas2D · audio,touch | 0.66 | SamDT88/Sams-arcade |
| 27 | 运输船 · Cargo Strike 3D | Shooter/Combat | GAME (non-Astra) | three(inline) · audio,touch,save | 0.61 | AdamWen95/game-remakes |
| 28 | 运输船 · CARGO STRIKE | Shooter/Combat | GAME | three(inline) · audio,touch,save,b64img×1 | 0.60 | AdamWen95/game-remakes |
| 29 | 疾风竞速 · APEX RUSH | Misc mini-game | GAME | three(inline) · audio,touch,save,b64img×1 | 0.59 | AdamWen95/game-remakes |
| 30 | 疾风竞速 · Apex Rush 3D | Misc mini-game | GAME (non-Astra) | three(inline) · audio,touch,save | 0.58 | AdamWen95/game-remakes |
| 31 | K2RYX3ZI1h3rRS61 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.50 | Reider71164/Astral-Games |
| 32 | M0X7t0GsFnXpK71gNkt | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.49 | Reider71164/Astral-Games |
| 33 | 6q1KdO5KPM5bKmy | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.24 | Reider71164/Astral-Games |
| 34 | F7dkEDMpq91f3OT8yf | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.20 | Reider71164/Astral-Games |
| 35 | NmyVpN9BVuuDpLwL | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.19 | Reider71164/Astral-Games |
| 36 | aH0CsCkYwRrM8Cclg | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.16 | Reider71164/Astral-Games |
| 37 | 回声之海 · ECHOSEA | Misc mini-game | GAME | WebGL+Canvas2D · audio,touch,save | 0.14 | xiazaiba7/awesome_game_gpt6.3-Astra |
| 38 | NmwRV1dNcJQTrNqtnO | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.24 | Reider71164/Astral-Games |
| 39 | KnrDmJnaGDTjNKup | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.14 | Reider71164/Astral-Games |
| 40 | Earth Reviews | Misc mini-game | mirror | DOM/CSS | 0.13 | Reider71164/Astral-Games |
| 41 | Island Westbound — A Hong Kong street walk in Three.j | Misc mini-game | doc | DOM/CSS | 0.13 | az9713/gpt-6.3-astra-persistent-mode-demo |
| 42 | umTRuB7Skk6fz0YMrc | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.13 | Reider71164/Astral-Games |
| 43 | Space Elevator | Shooter/Combat | mirror | DOM/CSS | 0.12 | Reider71164/Astral-Games |
| 44 | QGgK8UikgrwCyWTrD8 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.13 | Reider71164/Astral-Games |
| 45 | jsXc9TC8vzPcsdvZ | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.12 | Reider71164/Astral-Games |
| 46 | Days Since Incident | Misc mini-game | mirror | DOM/CSS | 0.11 | Reider71164/Astral-Games |
| 47 | ioogroZD7ejlLiSL7j9 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.17 | Reider71164/Astral-Games |
| 48 | qwQ3SZ2FyOJoO0nzPf | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.17 | Reider71164/Astral-Games |
| 49 | HTHKBvxUGBtlFowqws9 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.10 | Reider71164/Astral-Games |
| 50 | p6XHSKBCY3eF8hQ | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.14 | Reider71164/Astral-Games |
| 51 | Voxel Vale — A little world of your own | Sandbox/Building | GAME | three(CDN)+Canvas2D · audio,touch,pad,save,bloom | 0.09 | swissmarley/webgames |
| 52 | NEON STRIKE — Đấu trường sinh tồn | Shooter/Combat | GAME | Canvas2D · audio,touch,save | 0.09 | phuc-create/pubg-astra-6 |
| 53 | Let's Settle This | Misc mini-game | mirror | DOM/CSS | 0.09 | Reider71164/Astral-Games |
| 54 | Astraea: Orbital Fleet & Hangar Management | Shooter/Combat | GAME | Canvas2D · audio,touch | 0.09 | andredonadia-debug/astraea_orbital_hangar_shmup |
| 55 | Spend Bill Gates' Money | Misc mini-game | mirror | DOM/CSS | 0.08 | Reider71164/Astral-Games |
| 56 | AFTERGLOW — Midnight Arcade | Misc mini-game | GAME | Canvas2D · audio,touch,save | 0.08 | JangYeongSil69420/Afterglow_Astra6.3_Car_Arcade_Game |
| 57 | F83VtcCc3lKnHLO | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.12 | Reider71164/Astral-Games |
| 58 | The Deep Sea | Misc mini-game | mirror | DOM/CSS | 0.08 | Reider71164/Astral-Games |
| 59 | CwytvasHWyjzQFhxU | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.12 | Reider71164/Astral-Games |
| 60 | Dark Patterns | Misc mini-game | mirror | DOM/CSS | 0.08 | Reider71164/Astral-Games |
| 61 | Tr82jyc3H5kIlLe | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.11 | Reider71164/Astral-Games |
| 62 | Ambient Chaos | Misc mini-game | mirror | DOM/CSS | 0.08 | Reider71164/Astral-Games |
| 63 | Life Checklist | Simulation/Management | mirror | DOM/CSS | 0.08 | Reider71164/Astral-Games |
| 64 | Frostwake Fisheries — A little dock. A big catch. | RPG/Adventure | GAME | three(CDN)+Canvas2D · audio,touch,pad,save,bloom | 0.08 | swissmarley/webgames |
| 65 | i3G1ob32fBH7pWJA | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.08 | Reider71164/Astral-Games |
| 66 | xbaXLWJzJ8cFYTcXl1 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.11 | Reider71164/Astral-Games |
| 67 | Where does the day go? | Misc mini-game | mirror | DOM/CSS | 0.07 | Reider71164/Astral-Games |
| 68 | Progress | Misc mini-game | mirror | DOM/CSS | 0.07 | Reider71164/Astral-Games |
| 69 | 1MuMaCgI4N9p32hQ | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.10 | Reider71164/Astral-Games |
| 70 | Draw Logos From Memory | Puzzle | mirror | DOM/CSS | 0.07 | Reider71164/Astral-Games |
| 71 | Sell! Sell! Sell! | Misc mini-game | mirror | DOM/CSS | 0.07 | Reider71164/Astral-Games |
| 72 | mhCVbQaZMSwgUtenh | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.09 | Reider71164/Astral-Games |
| 73 | VANTA PULSE — Ride the signal | Misc mini-game | GAME | three(CDN)+WebGPU+Canvas2D · audio,touch,pad,save,bloom | 0.07 | swissmarley/webgames |
| 74 | jn3qsJN5u4b1bYKlzN | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.07 | Reider71164/Astral-Games |
| 75 | ouJlFzg1fJH8AnoK | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.07 | Reider71164/Astral-Games |
| 76 | Speed | Misc mini-game | mirror | DOM/CSS | 0.06 | Reider71164/Astral-Games |
| 77 | GSv5U3JULJZSV44CzK2 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.07 | Reider71164/Astral-Games |
| 78 | Printing Money | Misc mini-game | mirror | DOM/CSS | 0.06 | Reider71164/Astral-Games |
| 79 | Paper | Misc mini-game | mirror | DOM/CSS | 0.06 | Reider71164/Astral-Games |
| 80 | Universe Forecast | Misc mini-game | mirror | DOM/CSS | 0.06 | Reider71164/Astral-Games |
| 81 | Baby Map | Misc mini-game | mirror | DOM/CSS | 0.06 | Reider71164/Astral-Games |
| 82 | IgBUr16YGiRTipKNPB | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.06 | Reider71164/Astral-Games |
| 83 | 길목 · GILMOK | Misc mini-game | GAME | Canvas2D · audio,save | 0.06 | kong9410/astra-game |
| 84 | kx8lbLGNVxkBieJLf | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.06 | Reider71164/Astral-Games |
| 85 | Qk8LE5vKfNM7lI4 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.05 | Reider71164/Astral-Games |
| 86 | cF5uB27OwonvJ2Gaij | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.05 | Reider71164/Astral-Games |
| 87 | NOIR — The Social Casino | Misc mini-game | GAME | DOM/CSS · audio,save | 0.05 | swissmarley/webgames |
| 88 | UI82Yrhnu1izDM0 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.05 | Reider71164/Astral-Games |
| 89 | Fruit Blade 4.0 · Route 217 | Misc mini-game | stub | DOM/CSS | 0.05 | asv3nd3r/fruit-blade |
| 90 | Sunwing Coast | Misc mini-game | GAME | three(CDN)+Canvas2D · audio,touch,pad,save,bloom | 0.05 | swissmarley/webgames |
| 91 | m3CIqviAIsl5MUm | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.05 | Reider71164/Astral-Games |
| 92 | JELLYVERSE — Choose your calm | Misc mini-game | GAME | three(CDN)+Canvas2D · audio,touch | 0.05 | zee5ha9/GPT6-Astra-game |
| 93 | Editor | Misc mini-game | mirror | DOM/CSS · b64img×9 | 0.04 | Reider71164/Astral-Games |
| 94 | clevilglitch | Misc mini-game | mirror | WebGL+Canvas2D · audio,save | 0.04 | chipmunkgeodash-sys/astral-memes |
| 95 | R2o0Zw1R4ViBQ4e | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.04 | Reider71164/Astral-Games |
| 96 | NVCjZh4lg3lMMhR4 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.04 | Reider71164/Astral-Games |
| 97 | The Size of Space | Shooter/Combat | mirror | DOM/CSS | 0.03 | Reider71164/Astral-Games |
| 98 | The Auction Game | Misc mini-game | mirror | DOM/CSS | 0.03 | Reider71164/Astral-Games |
| 99 | Design the next iPhone | Misc mini-game | mirror | DOM/CSS | 0.03 | Reider71164/Astral-Games |
| 100 | 8zuTlBtzdA78IHrb7 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.03 | Reider71164/Astral-Games |
| 101 | jRgtwZf3mC6x2KAP | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.05 | Reider71164/Astral-Games |
| 102 | Rocks | Misc mini-game | mirror | DOM/CSS | 0.03 | Reider71164/Astral-Games |
| 103 | Life Stats | Simulation/Management | mirror | DOM/CSS | 0.03 | Reider71164/Astral-Games |
| 104 | Efu9qZZitYUJXMBBob | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.03 | Reider71164/Astral-Games |
| 105 | H1KIHX5JDQOZpYNdl | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.03 | Reider71164/Astral-Games |
| 106 | Q9bTAhSo22A3dC6 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.03 | Reider71164/Astral-Games |
| 107 | Absurd Trolley Problems | Misc mini-game | mirror | DOM/CSS | 0.03 | Reider71164/Astral-Games |
| 108 | QS3dMkkiSQTZSPzxqTd | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.03 | Reider71164/Astral-Games |
| 109 | Obby Robby: Only Up | Misc mini-game | mirror | DOM/CSS · touch | 0.02 | chipmunkgeodash-sys/astral-memes |
| 110 | ti95PBWNDCkWldO5 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.02 | Reider71164/Astral-Games |
| 111 | Island Westbound — A Hong Kong street walk in Three.j | Misc mini-game | doc | DOM/CSS | 0.02 | az9713/gpt-6.3-astra-persistent-mode-demo |
| 112 | afkVphiedgi6PZGO | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.02 | Reider71164/Astral-Games |
| 113 | a1eDnzhrMRwPKJH0 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.02 | Reider71164/Astral-Games |
| 114 | pIgrPDx93SB1aIg | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.02 | Reider71164/Astral-Games |
| 115 | vLLIEORa6x0NfZITng | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.02 | Reider71164/Astral-Games |
| 116 | Neon Tetris | Misc mini-game | GAME | Canvas2D · touch | 0.02 | Kerich537/gpt6gamesTetris |
| 117 | Asteroid Launcher | Misc mini-game | mirror | DOM/CSS | 0.02 | Reider71164/Astral-Games |
| 118 | Astra Game Arena | Misc mini-game | stub | DOM/CSS | 0.02 | gih10012/astra-game-arena |
| 119 | btY9H18qrdtWGGjL | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.02 | Reider71164/Astral-Games |
| 120 | Draw a Perfect Circle ⭕️💯 | Misc mini-game | mirror | DOM/CSS | 0.02 | Reider71164/Astral-Games |
| 121 | NEON OVERDRIVE — After Hours Arcade Racing | Misc mini-game | stub | DOM/CSS | 0.02 | vanshd132/Neon-Overdrive |
| 122 | e1qG3uTkusixWIM | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.02 | Reider71164/Astral-Games |
| 123 | index | Misc mini-game | mirror | three(inline)+Box2D | 0.01 | codelectron/crossbar-game-astray |
| 124 | HbbTV Game-Maze | Puzzle | mirror | three(inline)+Box2D | 0.01 | irib-rd/HbbTV-Game-Astray |
| 125 | Neal.fun | Misc mini-game | mirror | DOM/CSS | 0.01 | Reider71164/Astral-Games |
| 126 | kl7O8XVzBpRVKHj | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 127 | Hhjxxcz5iPEBPI0Q | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 128 | ASTRA — Jelajah Antariksa | Misc mini-game | stub | DOM/CSS | 0.01 | RafiulM/gpt-6.3-astra-jelajah-antariksa |
| 129 | DZAK4y3G2woyPeZpSW | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 130 | sDwLb29W3KW6kd30o | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 131 | uJk3gRwGZcUkT1rwQ | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 132 | KaPXdd9TxQWrrLm8LbJ | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 133 | NEON OUROBOROS | Misc mini-game | stub | DOM/CSS | 0.01 | benavt/neon-ouroboros |
| 134 | FFurther | Misc mini-game | doc | DOM/CSS | 0.01 | corrupted2222/astra-games |
| 135 | The Flowers of Edinburgh · 雨后的爱丁堡 | Misc mini-game | doc | DOM/CSS · touch | 0.01 | w1379/Edinburgh-Through-the-Lens |
| 136 | Wonders of Street View | Misc mini-game | mirror | DOM/CSS | 0.01 | Reider71164/Astral-Games |
| 137 | 82it5XUTdsGRkNUadU | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 138 | Willowbrook — a little village, a little possibility | Misc mini-game | stub | DOM/CSS | 0.01 | zee5ha9/GPT6-Astra-game |
| 139 | Mosswing — Small wings. Endless wonder. | Misc mini-game | stub | DOM/CSS | 0.01 | Ayi1337/gpt6-astra-one-shot-games |
| 140 | gAVetnC1FD8hMK8gHI | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 141 | XpJ87uwzVNjqKnIGQ8 | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 142 | Aurelia · Isle of Light | Misc mini-game | stub | DOM/CSS | 0.01 | ammosu/aurelia-isle-of-light |
| 143 | oYfwBgFFSYgQ1icWkZn | Arcade/Casual | blob | (binary/encoded data, not HTML) | 0.01 | Reider71164/Astral-Games |
| 144 | HARDWOOD 2K · 全场对战与脚步实验室 | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch | 0.86 | Brenden112/GPT6.3-Astra-NBA2K |
| 145 | Pulsebreak — Audio audition | Misc mini-game | doc | DOM/CSS | 0.01 | xindomusic/pulsebreak |
| 146 | Skybound — Highland Park | Misc mini-game | GAME | three(inline) · touch,save | 1.07 | IlyasBaqqari/skybound-game |
| 147 | Skybound — Highland Park | Misc mini-game | stub | DOM/CSS | 0.01 | IlyasBaqqari/skybound-game |
| 148 | Rimefall · Veyra Open | Misc mini-game | GAME | three(inline)+Canvas2D · audio,touch,pad,save | 0.96 | ammosu/rimefall |
| 149 | Rimefall · Field journal | Misc mini-game | doc | DOM/CSS | 0.05 | ammosu/rimefall |
| 150 | Freeride Descent | RPG/Adventure | GAME | three(inline)+Canvas2D · audio,touch,pad,save | 0.89 | ammosu/dustwake |
| 151 | Dustwake · Film room | Misc mini-game | doc | DOM/CSS | 0.02 | ammosu/dustwake |
| 152 | APEX DRIVE · 에이펙스 드라이브 | Misc mini-game | stub | DOM/CSS | 0.01 | shinjaehyun20/astra-arcade |
| 153 | ROT RUN · Neon 777 | Misc mini-game | GAME | Canvas2D · audio,touch,save | 0.05 | deathknowing-boop/rot-run |
| 154 | Astral Engine Editor | Misc mini-game | stub | DOM/CSS | 0.01 | jenson27/AstralEngine |
| 155 | Physics Broadphase Benchmark | 3D Scene | doc | DOM/CSS | 0.01 | jenson27/AstralEngine |
| 156 | Physics Query Benchmark | 3D Scene | doc | DOM/CSS | 0.02 | jenson27/AstralEngine |
| 157 | AstraLinks · Coastal Golf | Misc mini-game | stub | DOM/CSS | 0.02 | gnulnx/AstraLinks |
| 158 | はっぱと しずく ｜ C01 描画比較 | Misc mini-game | doc | DOM/CSS · b64img×8 | 0.87 | zan72122/astra-engine |
| 159 | C02 ｜ 水の流れを比べる | Misc mini-game | doc | DOM/CSS · b64img×16 | 1.41 | zan72122/astra-engine |
| 160 | C03 ｜ 噴射の密度積分 | Misc mini-game | doc | DOM/CSS · b64img×8 | 0.87 | zan72122/astra-engine |
| 161 | C04 ｜ 雷の分岐を比べる | Misc mini-game | doc | DOM/CSS · b64img×10 | 0.86 | zan72122/astra-engine |
| 162 | 風に舞う葉 ｜ C05 比較 | Misc mini-game | doc | DOM/CSS · b64img×14 | 3.22 | zan72122/astra-engine |
| 163 | 風に舞う葉 ｜ NagiFX C05 | Misc mini-game | stub | DOM/CSS | 0.01 | zan72122/astra-engine |
| 164 | C1　水のゆくえ ｜ 描画比較 | Misc mini-game | doc | DOM/CSS · b64img×8 | 0.94 | zan72122/astra-engine |
| 165 | C16 ｜ 雨のドックの比較 | Misc mini-game | doc | DOM/CSS · b64img×6 | 1.48 | zan72122/astra-engine |
| 166 | NagiFX ｜ C2 噴射の比較 | Misc mini-game | doc | DOM/CSS · b64img×17 | 1.13 | zan72122/astra-engine |
| 167 | C3 ｜ 破裂の受け渡し | Misc mini-game | doc | DOM/CSS · b64img×2 | 0.14 | zan72122/astra-engine |
| 168 | C3 ｜ 接地後の残光 | Misc mini-game | doc | DOM/CSS · b64img×2 | 0.06 | zan72122/astra-engine |

## 3. Deep dives (14 games)

All excerpts are verbatim. Some are trimmed with `…`, and minified lines were broken up for reading.

### 3.1 g003 · 瓜体实验室 "Melon Lab" (semi-fluid Suika), Canvas2D, 19 KB code
- **Genre / loop:** Suika-style merge game. You aim and drop a fruit, and two matching fruits merge into the next tier up to a watermelon. You lose if fruit stays above the danger line for about 3 s. "Stir" uses energy to toss the pile.
- **Controls:** mouse or drag to aim, release to drop. A/D or the on-screen buttons tilt the jar.
- **Systems:** soft-body physics written from scratch. Each fruit is an 18-point Verlet ring held by edge, bend and diameter constraints plus area **pressure**, and SAT polygon overlap handles collisions. There are 3 material modes (jelly/fluid/juice) that only change constants. A fixed 1/120 s accumulator, combo multiplier, toast messages, a `<dialog>` for pause and game over, and a best score in localStorage. The fruit sprite is **texture-mapped onto the deforming polygon** using per-triangle affine transforms.
- **Technique: data-driven material modes on one solver.**
```js
const MODES = {
  jelly:{edge:.9,bend:.55,shape:.055,damping:.997,pressure:.85,label:'Q 弹果冻，碰撞后轻轻回弹'},
  fluid:{edge:.7,bend:.24,shape:.017,damping:.992,pressure:.8,label:'柔软变形，缓缓流动'},
  juice:{edge:.44,bend:.12,shape:.007,damping:.978,pressure:.72,label:'更低张力，摊开后填进缝隙'}
};
...
for(let iteration=0;iteration<6;iteration++){
  for(const b of this.bodies){
    const edge=2*b.r*Math.sin(Math.PI/N),bend=2*b.r*Math.sin(2*Math.PI/N);
    for(let i=0;i<N;i++){distance(b.p[i],b.p[(i+1)%N],edge,mode.edge);
      distance(b.p[i],b.p[(i+2)%N],bend,mode.bend);
      if(i<N/2)distance(b.p[i],b.p[(i+N/2)%N],b.r*2,mode.shape);}
    pressure(b,mode.pressure);center(b);
  }
```
- **Design takeaway:** one novel twist on a known game (making Suika soft-bodied) plus three tunable "feel" presets the player can switch between.

### 3.2 g056 · AFTERGLOW, Midnight Arcade (pseudo-3D racer), Canvas2D, 62 KB
- **Genre / loop:** OutRun-style night highway with lane dodging, pickups, combo, boost and crash/"wreck" states. Menu, countdown, play, wreck, finished.
- **Controls:** arrows/A-D to steer, boost button, swipe and touch buttons.
- **Systems:** a fake-3D road projection with no 3D library, curves made from summed sines, seeded procedural scenery (city, mountains, palms, stars), particles, speed lines, screen shake with `smooth()` decay, procedural audio and an explicit `setState()` machine.
- **Technique: perspective road in about 10 lines, plus a fixed-step loop with a spiral-of-death guard.**
```js
function roadCenter(p) {
  const curve = Math.sin(world * .0036) * .55 + Math.sin(world * .0017) * .45;
  return W * .5 + curve * roadSize * .32 * Math.pow(1 - p, 2) - run.lane * roadSize * .075 * p;
}
function project(z, lane = 0) {
  const p = 38 / Math.max(3, 38 + z);
  const half = roadSize * p;
  return { p, half, x: roadCenter(p) + lane * half * .6667, y: horizon + (playerY - horizon) * p };
}
const FIXED_STEP = 1 / 120;
const MAX_STEPS = 8;   // frame(): while(acc>=FIXED_STEP && steps<MAX_STEPS){update(FIXED_STEP);…}
```

### 3.3 g052 · NEON STRIKE, survival arena (Vietnamese UI), Canvas2D, 67 KB
- **Genre / loop:** top-down twin-stick wave survival against robots (chaser, shooter and tank types), with drops, reload, dash and a radar. HP and speed scale per wave.
- **Controls:** WASD and mouse, or a virtual joystick and buttons on touch (detected with `matchMedia('(pointer: coarse)')`). There's also an optional third-person HUD mode.
- **Systems:** a tile **BFS flow field** recomputed toward the player for enemy navigation. Segment–rect and segment–circle sweeps stop fast bullets from tunnelling. Waves come from a spawn queue with telegraph warnings, and `localStorage` access is wrapped in try/catch.
- **Technique: one BFS gives every enemy a path (cheaper than A* per agent).**
```js
function buildFlowField() {
  flow.fill(-1);
  const goal=nearestWalkable(player.x,player.y);
  if(goal<0) return;
  let head=0,tail=0; flow[goal]=0; navQueue[tail++]=goal;
  while(head<tail) {
    const current=navQueue[head++],x=current%COLS,y=Math.floor(current/COLS);
    for(const [dx,dy] of directions) {
      const xx=x+dx,yy=y+dy;
      if(xx<0||yy<0||xx>=COLS||yy>=ROWS) continue;
      const next=yy*COLS+xx;
      if(!walkable[next]||flow[next]>=0) continue;
      if(dx&&dy&&(!walkable[y*COLS+xx]||!walkable[yy*COLS+x])) continue; // no corner cutting
      flow[next]=flow[current]+1; navQueue[tail++]=next;
    }
  }
}
```

### 3.4 g051 · Voxel Vale, cozy voxel sandbox, three.js r170 (CDN) + bloom, 66 KB
- **Genre / loop:** a small Minecraft-like island. Explore, mine and place blocks, light beacons for a light quest, and meet sheep. Everything saves automatically.
- **Controls:** pointer-lock FPS, hotbar slots, fly toggle, a virtual stick on touch, gamepad support and rebindable keys.
- **Systems:** an integer-hash value noise → fBm heightfield, combined with Gaussian "mountain" bumps and a carved sine river. Chunks are meshed per 16×16 column with **hidden-face culling** and per-vertex AO. The texture atlas is drawn with Canvas2D. Only an **edit list** is saved, not the whole world. There's EffectComposer bloom and FXAA, quality presets, and lil-gui for debug.
- **Technique: deterministic terrain from hash noise; saves are just diffs.**
```js
function hash(x,z,s=0){let h=Math.imul(x^CONFIG.seed,374761393)+Math.imul(z,668265263)+Math.imul(s,1274126177);
  h=Math.imul(h^(h>>>13),1274126177);return((h^(h>>>16))>>>0)/4294967295}
function noise(x,z){const a=Math.floor(x),b=Math.floor(z);let u=x-a,v=z-b;u=u*u*(3-2*u);v=v*v*(3-2*v);
  return lerp(lerp(hash(a,b),hash(a+1,b),u),lerp(hash(a,b+1),hash(a+1,b+1),u),v)}
function fbm(x,z){return noise(x*.055,z*.055)*.57+noise(x*.12+21,z*.12+9)*.29+noise(x*.28-6,z*.28+7)*.14}
function saveWorld(){ … const data={version:1,edits:[...edits],found,beaconLit,position:player.pos.toArray(),yaw,pitch,…};
  localStorage.setItem('voxel-vale-world-v1',JSON.stringify(data)); … }
```

### 3.5 g073 · VANTA PULSE, rhythm runner, three.js r180 **WebGPURenderer** + TSL + embedded WASM, 40 KB
- **Genre / loop:** a three-lane rhythm runner at 128 BPM over a 2-minute, 3-act "song". You hit notes in time and get Perfect/Good/Miss, plus combo, multiplier, health drain and accuracy.
- **Controls:** A/D for lanes, Space to hit. Keys can be rebound and there's an audio-offset calibration setting.
- **Systems:** **the music is synthesised in code** and scheduled sample-accurately with a look-ahead scheduler on `AudioContext.currentTime`. The note chart is generated from the same beat grid, and the music grows denser with your combo. Hit windows and scoring run in a **small embedded WASM module** (base64, "no fetch, WASI or eval"). Quality presets (Low to Ultra) are auto-picked from `hardwareConcurrency`. Settings are validated against the defaults' types when loaded.
- **Technique: look-ahead audio scheduler (the standard Web Audio pattern).**
```js
function scheduleMusic(){if(state!=='playing'||!audio.ctx)return;const t=audio.ctx.currentTime;
  while(audio.start+audio.nextStep*beatSec/2<t+.13){const when=audio.start+audio.nextStep*beatSec/2;
    if(audio.nextStep>=CONFIG.beats*2)break;
    if(when>=t-.01)musicStep(audio.nextStep,Math.max(t,when));audio.nextStep++;}}
function musicStep(step,when){ … intensity=clamp(wasm.combo()/28,0,1);
  if(step%2===0){voice(135,when,.23,.66,'sine',audio.music,36); /* kick = pitch-dropped sine */ …}
  if(step%4===2){hiss(when,.14,.13,1100); /* snare = high-passed noise */ …} … }
renderer=new THREE.WebGPURenderer({canvas:$('view'),antialias:true,…});await renderer.init();
backend=renderer.backend.isWebGPUBackend?'WEBGPU':'WEBGL2';
```

### 3.6 g054 · Astraea: Orbital Fleet & Hangar Management (vertical shmup + meta), Canvas2D, 64 KB (Portuguese UI)
- **Genre / loop:** vertical shoot-'em-up with waves and a boss (the "Sky Dreadnought"). Between runs you spend 3 resources (gold, metal, plasma) in a **hangar**: buy ships, upgrade them, and build base modules such as a refinery that produces passive income.
- **Controls:** WASD/arrows, Space to fire, B for bomb, and an on-screen D-pad on mobile.
- **Systems:** a clean OOP split. There's one class per entity (ScoutEnemy, HeavyGunner, RaiderKamikaze, OrbitalDrone, HomingMissile, LaserBeam, boss), plus `GameDirector` (state and waves), `SoundEngine` (oscillator SFX plus BGM stepper), `ParticleFX` and `VerticalStarfield`. Content lives in data tables (`SHIPS_DATABASE`, `BASE_MODULES_CATALOG`).
- **Weakness seen:** the loop is `update(); draw(); requestAnimationFrame(renderLoop)` with **no delta time**, so the game runs faster on 120/144 Hz screens. It also has no persistence (no localStorage), which undercuts the meta-progression.
```js
const BASE_MODULES_CATALOG = [
  { id: 'refinery', name: 'Refinaria & Extrator',
    desc: 'Gera recursos passivos ao fim de cada fase e aumenta os recursos coletados.',
    baseCost: { gold: 90, metal: 10, plasma: 5 }, maxLvl: 5, … },
function renderLoop() { game.update(); game.draw(); requestAnimationFrame(renderLoop); }
```

### 3.7 g083 · 길목 GILMOK (Quoridor-like board game vs AI), Canvas2D, 29 KB (Korean UI)
- **Genre / loop:** a pawn race where you can place walls to block the opponent. There are 4 AI levels, a random first player, undo, game records ("기보") with a replay and review mode, and a save.
- **Systems:** BFS shortest path for each side, **alpha-beta minimax** over ranked candidate moves (only walls that cut the opponent's current shortest path get considered), and an "expert" evaluation that values wall reserve and progress.
- **Technique: heuristic plus move pruning makes a deep search cheap enough for JS.**
```js
function evaluate(g){
  if(g.win!==null)return g.win?10000:-10000;
  return (distance(g,0)-distance(g,1))*100+
      (g.stock[1]-g.stock[0])*13+
      (row(g.p[1])+row(g.p[0])-(N-1))*6+
      (Math.abs(col(g.p[0])-MID)-Math.abs(col(g.p[1])-MID))*2;
}
function search(g,depth,alpha,beta,expert){
  …
  for(const o of hardOptions(g,expert&&depth>=5&&depth<=6?5:3,expert)){
    const value=search(o.next,depth-1,alpha,beta,expert);
    if(max){best=Math.max(best,value);alpha=Math.max(alpha,best);}
    else{best=Math.min(best,value);beta=Math.min(beta,best);}
    if(alpha>=beta)break;
  }
```

### 3.8 g087 · NOIR, The Social Casino (slots / blackjack / roulette), pure DOM + CSS + SVG, 26 KB
- **Genre / loop:** play-money casino lobby with a daily 500-chip bonus, three games, history and a wallet. It's a "social casino" with no real money.
- **Systems:** **the outcome is decided and saved before the animation plays**, so refreshing the page can't undo a loss. RNG uses unbiased rejection sampling with `crypto.getRandomValues`. The save state is schema-validated (`validState` checks version, finiteness, ranges and history shape), and `prefers-reduced-motion` is respected.
```js
function randomInt(n){if(window.crypto&&crypto.getRandomValues){const a=new Uint32Array(1),
  limit=Math.floor(4294967296/n)*n;do{crypto.getRandomValues(a);}while(a[0]>=limit);return a[0]%n;}
  return Math.floor(Math.random()*n);}
function spinSlots(){ … if(!debit(stake))return;busy=true;const wager=stake,
  result=[pickSymbol(),pickSymbol(),pickSymbol()],mult=slotMultiplier(result),payout=round(wager*mult);
  credit(payout); … record('Slots',wager,payout);save(); /* THEN animate reels */ … }
```

### 3.9 g037 · 回声之海 ECHOSEA (sonar/echo-loop exploration), raw WebGL2 + Canvas2D fallback, 129 KB
- **Genre / loop:** an underwater song-puzzle. You "sing" a path, which is recorded and becomes an **echo**: a ghost loop that keeps singing it for you. You use a limited number of echo slots to light up and attract creatures (manta, medusa, nautilus, leviathan) and complete a bestiary across dives. Headphones are recommended.
- **Systems:** a `Dive` simulation class with record, imprint and undo (a history stack of 12 snapshots), generated creature art, a `Soundscape`/`Choir` audio layer, a renderer split into `makeGPU()` (WebGL2 sprite and water shader) and `makeCPU()` (Canvas2D) behind the same interface, and a validated save sheet.
- **Technique: renderer abstraction with graceful fallback.**
```js
function makeGPU(canvas) {
  const gl = canvas.getContext('webgl2', { alpha: false, antialias: false, depth: false, stencil: false });
  if (!gl) return null;
  …
function makeCPU(canvas) {
  const c = canvas.getContext('2d', { alpha: false });
  return { begin() { c.setTransform(canvas.width / W, 0, 0, canvas.height / H, 0, 0); … }
// undo of the "echo" mechanic:
remember() { this.history.push(this.echoes.slice()); if (this.history.length > 12) this.history.shift(); }
```

### 3.10 g153 · ROT RUN · Neon 777 (lane tower-defence + hero + slot machine), Canvas2D, 48 KB
- **Genre / loop:** a 1280×800 fixed-resolution arena. Zombies ("rot", "rush", "tank", "toxic") walk down 5 lanes toward a central neon casino. You build turrets in a build phase, then control a car and a knight hero during waves. Cash pays for turrets and repairs. Wave plans are scripted for the first waves and then random.
- **Systems:** an LCG `seeded()` for stable scenery and `Math.random` for gameplay. There's a "roll" dodge with cooldown and auto-aim to the nearest enemy. Rings, trails, floating texts and glow helpers (`glow()`/`off()` around `shadowBlur`) provide the juice.
```js
function prepareWave(){
 plan=[];spawnIndex=0;spawnClock=0;
 let n=wave+1,count=[11,17,23,29,36,44,51][n-1]||0;
 let time=.9;
 for(let i=0;i<count;i++){
  let type="rot",v=Math.random();
  if(n>=2&&v<.24)type="rush";
  if(n>=3&&v>.76)type="tank";
  if(n>=4&&v>.48&&v<.68)type="toxic";
  let row=Math.floor(rnd(0,5)),side=Math.random()<.5?-1:1;
  if(n===1&&i<5){row=i;side=i%2?-1:1;type="rot"}   // hand-authored tutorial spawns
```
- **Design takeaway:** scripted first waves teach the game, then curves (count table, unlocks by wave) take over.

### 3.11 g002 · Aura Farmer (30-second binary-choice party game), Canvas2D pixel art, 6.8 MB (art is base64)
- **Genre / loop:** a 30-second timer. Each card shows an awkward situation and two answers, and you pick the "cool" one. Cool +100, cringe −150, and every 3 in a row raises the multiplier (up to ×5). The last 5 s give double points. You can copy your score to share it.
- **Controls:** A/D or tap.
- **Systems:** content is a plain array of `[situation, coolAnswer, cringeAnswer]` that gets shuffled. A **pixel-font logo is built from ASCII glyph bitmaps** with automatic bevel shading, and there's a chiptune melody stepper.
```js
const moves = [
  ["You trip in front of your crush.", "Land in a pose", "Blame the floor"],
  ["A goose challenges you.", "Bow to your rival", "Call your mom"],
  …
for (let j = 0; j < h; ++j) for (let i = 0; i < w; ++i) {
  if (!inside(i,j)) continue;
  let shade = j < h * .5 ? 1 : j < h * .77 ? 2 : 3;
  if (!inside(i,j+2) || !inside(i+1,j)) shade = 4;          // bottom/right edge → dark
  if (!inside(i,j-1) || (!inside(i-1,j) && inside(i,j+1))) shade = 0; // top/left → highlight
  pixels.push([left+i, y+j, palette[shade]]);
}
```

### 3.12 g010 · 北京故宫雪景水晶球 "Forbidden City Snow Globe" (3D diorama toy), three.js inlined, 1.5 MB (about 150 KB of scene code)
- **Genre / loop:** an interactive snow globe of the Forbidden City. You click the glass to stir the snow, and there are modes for a night garden, an interior and a "sky palace". It's part of a 6-file series by the same author (g010–g016: rice-paddy waterwheel village, wisteria greenhouse, rainy convenience store, sea-breeze island, sunlight through leaves) that share one template.
- **Systems:** **all geometry is built in code** (hip roofs, bronze lions, lanterns, cypress) and merged into static meshes. There's a custom snow-particle sim with settle and contact, wind gusts and per-flake kick, plus refraction and reflection updates for the glass. **Built-in self-test functions** (`auditSnowInteraction`, `auditInterior`, `auditSkyPalace`) measure the sim, e.g. counting upward-moving and settled flakes and quaternion error.
```js
function stirGlobeSnow(power=1){
power=clamp(power,.55,1.65);snowStir.power=power;snowStir.startedAt=simulationTime;snowStir.clicks++;
let angle=-.72+Math.sin(snowStir.clicks*.57)*.46,dx=Math.cos(angle),dz=Math.sin(angle),dy=Math.sin(snowStir.clicks*1.7)*.12;
windGusts.push({at:simulationTime,power,dx,dy,dz,phase:snowStir.clicks*1.31});
// Preserve old packets and pending kicks when the user clicks again.
if(windGusts.length>16){let oldest=windGusts.shift();windGusts[0].power+=oldest.power*.7}
for(let d of snowData){let k=power*(.75+.45*snowRandom(d))/(.65+d.gravity*.4),sy=d.y-7.2;
d.kickX+=k*(dx*1.7-sy*dz*.18);d.kickZ+=k*(dz*1.7+sy*dx*.18); …
d.wakeAt=Math.min(d.wakeAt,simulationTime+.015+clamp((d.x*dx+d.z*dz+6.5)/13,0,1)*.38+snowRandom(d)*.10)}
}
```
- **Design takeaway:** the "wake delay" spreads the reaction across the globe like a wave, which makes it look physical for very little cost.

### 3.13 g064 / g090 / g092 · the swissmarley/zee5ha9 "cozy premium" three.js template (Frostwake Fisheries, Sunwing Coast, Jellyverse)
- **Genres:** g064 is a fishing and idle-fishery builder (drag to cast a net, release to haul, sell crates, buy upgrades). g090 is a Flappy Bird remake on a 3D tropical island with an auto-demo mode. g092 is a squishy-jelly fidget toy with 12 fruit jellies.
- **Shared house style:** an Apple-like marketing landing screen ("A little dock. A big catch.", "Find your sunshine.") with numbered sections (`01 / THE MORNING…`), soft copy, a settings panel with quality presets, lil-gui debug, gamepad support, **fixed-step `simulate()` with an accumulator capped at 8 steps**, and textures made with a `canvasTexture(w,h,draw)` helper so no image files are needed.
```js
function canvasTexture(w,h,draw){const c=document.createElement('canvas');c.width=w;c.height=h;
  draw(c.getContext('2d'),w,h);const t=new THREE.CanvasTexture(c);t.colorSpace=THREE.SRGBColorSpace;return t}
// g092 – "jelly" look is just a tuned physical material:
function jellyMaterial(f,preview=false){return new THREE.MeshPhysicalMaterial({color:'#ffffff',vertexColors:true,
  metalness:0,roughness:f.id===3?.30:.23,transmission:preview?.65:.78,thickness:f.id===8?.65:1.3,ior:1.36,
  attenuationColor:new THREE.Color(f.color).lerp(new THREE.Color('white'),.35),attenuationDistance:2.2,
  clearcoat:.35,clearcoatRoughness:.22,envMapIntensity:1.1,side:THREE.DoubleSide});}
// g090 loop:
function frame(now){requestAnimationFrame(frame);const raw=lastTime?(now-lastTime)/1000:1/60;lastTime=now;
  const dt=Math.min(raw,.05);visualTime+=dt;gamepad();if(state==='playing'){accumulator+=dt;let steps=0;
  while(accumulator>=CONFIG.step&&state==='playing'&&steps<8){simulate();accumulator-=CONFIG.step;steps++}}else accumulator=0; …
```

### 3.14 g116 · Neon Tetris (minimal baseline), Canvas2D, 11 KB (Russian UI)
- **Genre / loop:** plain Tetris with score and lines, a row-clear animation with particles, a DPR-aware canvas, touch buttons, and hold-to-soft-drop.
- **Why it's included:** it shows a **floor-quality one-shot**. Pieces are chosen with `Math.random()` (no 7-bag), there's no next-piece preview, hold, ghost piece, levels or speed ramp, and no saved high score. Rotation uses a naive wall-kick list instead of SRS:
```js
function rotate() {
  if (over || clearingRows || !cur) return;
  const m = cur.m[0].map((_, i) => cur.m.map(row => row[i]).reverse());
  for (const k of [0,-1,1,-2,2]) {
    if (!hit(cur.x+k, cur.y, m)) { cur.x += k; cur.m = m; return; }
  }
}
```
- Compare with the polish level of §3.1–3.13. The model does much better when the prompt asks for a specific twist, a feel, or a list of systems.

**Also worth opening (not deep-dived):** g009 *裂境 RIFTFALL* (Ultraman Tiga vs Golza 3D fighter: training mode, move list, form switching and a character "studio", spread across 17 scripts). g144 *HARDWOOD 2K* (3v3 full-court basketball plus a "footwork lab" practice mode, Vite-bundled three.js module). g148 *Rimefall* and g150 *Dustwake / Freeride Descent* (Vite builds inlined into one file, three.js with gamepad, minified). g025 *Mosswing* (one-tap 3D flyer). g004 *Night Dash* (3D waterfront time trial with gates, jump and slide). g018/g020/g023/g026 *Sam's arcade* (Flush Rush, Midnight Rush, Blitz Drive, Skybound). g028 and g029 are the Astra versions of Cargo Strike (4v4 bot FPS on a cargo ship) and Apex Rush (racer). Diff them against g019/g021 (GPT-6.2 Sol) and g027/g030 (Gemini 4 Neon), which came from the same remake prompt.

## 4. Common structure of a one-shot single-file game (canonical skeleton)

Nearly every real game here follows the same layout. Use it as a template:

```
<!doctype html><html lang=…><head>
  <meta viewport …, theme-color>  <title>NAME — Tagline</title>
  <style>  :root{--palette vars}  full-screen canvas  glassy HUD panels  .screen/.panel overlays
           @media (pointer:coarse){touch controls}  @media (prefers-reduced-motion){…}  </style>
  [<script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.17x/…","three/addons/":…}}</script>]
</head><body>
  <canvas id="game|view">  +  DOM HUD (score/best/health/combo/toast)  +  <section> screens:
  title/landing ▸ how-to-play ▸ settings ▸ pause ▸ game-over (each a hidden panel, or a <dialog>)
  + on-screen touch buttons/joystick
<script [type=module]>
 (()=>{ 'use strict';
  // 1 CONFIG & DATA  – const CONFIG={…}, PALETTE, content tables (enemy stats, ships, cards, wave curves)
  // 2 UTILS          – $, clamp, lerp, rand/pick, TAU, seeded PRNG (mulberry32/LCG/imul-hash), storageGet/Set(try/catch)
  // 3 PERSISTENCE    – best score / settings / save-slot in localStorage, versioned key ('x-best-v1'), validated on load
  // 4 AUDIO          – lazy AudioContext created on first gesture; master/music/sfx gain buses;
  //                    tone(freq,dur,type,vol) & noise-burst helpers; optional look-ahead music stepper
  // 5 WORLD/ASSETS   – procedural geometry & canvas-drawn textures/sprites (no external files)
  // 6 STATE MACHINE  – let state='menu'|'playing'|'paused'|'gameover' (+ 'countdown','wreck'…); setState() toggles panels
  // 7 ENTITIES       – plain object arrays (enemies, bullets, particles, floatTexts) or small classes
  // 8 INPUT          – keys Set + keydown/keyup; pointerdown/move/up with setPointerCapture; virtual stick;
  //                    gamepad poll each frame; clear inputs on blur/visibilitychange
  // 9 UPDATE(dt)     – fixed step (1/60 or 1/120) with accumulator, MAX_STEPS≈8; dt clamped to ≤0.05–0.065
  // 10 RENDER        – clear → background/parallax → world → particles/effects → screen-space juice (flash, shake)
  // 11 HUD/UI SYNC   – write textContent only when values change; toast(); announce('WAVE 03')
  // 12 BOOT          – resize() with devicePixelRatio cap (≤2), load atlas/build world, show title, requestAnimationFrame(frame)
 })();
</script></body></html>
```

Conventions that show up again and again: **pause on `visibilitychange`/`blur`**. A **DPR cap of 2** for performance. **Quality presets** (Low/Medium/High/Ultra) that switch shadows, bloom and particle counts, sometimes picked automatically from `navigator.hardwareConcurrency`. **Every localStorage call wrapped in try/catch** with a comment about private browsing. A first-screen "landing page" with marketing copy, then gameplay.

## 5. Recurring techniques & tricks

- **Zero-asset audio.** Every sound is an oscillator with an exponential gain envelope and a pitch slide. Snares and hats are white noise through high-pass filters, kicks are sine waves with the pitch dropping fast, and merges and combos are arpeggios that rise with tier (e.g. `tone(330+type*80)`). The music is a step sequencer, and the good ones schedule ahead on `ctx.currentTime` (Vanta Pulse). Audio is unlocked on the first user gesture, and mute is saved.
- **Zero-asset art.** Textures, atlases, signs and HUD icons are drawn on an offscreen Canvas2D and wrapped as `THREE.CanvasTexture`. 3D models are built from primitives (box, cylinder, lathe, extrude) and merged. Fonts and logos come from ASCII bitmaps (Aura Farmer). Inline SVG is used for card and slot symbols (NOIR).
- **Hand-rolled simulation instead of libraries.** Verlet soft bodies with pressure (Melon Lab), BFS flow fields (Neon Strike), alpha-beta minimax (GILMOK), voxel meshing with face culling and AO (Voxel Vale), particle snow with sleep and wake (Snow Globe), and swept segment collisions against tunnelling.
- **Seeded determinism.** `mulberry32`, LCG or `Math.imul` hashes give stable scenery and charts, while gameplay randomness stays separate. Saving the world as a seed plus a list of edits keeps saves tiny.
- **Fixed timestep with an accumulator** (1/120 s is common) for stable physics, interpolated or rendered once per rAF, with a max-steps guard.
- **Juice package.** Screen shake (`trauma` or `shake` decaying with `smooth()`), white flash, hit-stop, floating score text, expanding rings and ripples, particle bursts, combo counters with escalating labels ("COOL! → ICE COLD! → LEGEND!"), danger countdowns ("快满了！3 秒"), wave banners, afterimages and speed lines.
- **Post-processing as a quality tier.** UnrealBloom, FXAA, ACES tone mapping and sRGB output, turned off on Low.
- **Design framing.** One-line hook taglines, a "how to play" in three bullets, a personal best shown on the title screen, a "one more try" game-over screen, an auto-demo or attract mode (Sunwing, Vanta), and hand-scripted first waves before procedural curves take over.
- **Robustness and accessibility.** `prefers-reduced-motion`, `pointer: coarse` detection, aria-labels and `aria-pressed` on toggles, rebindable keys, schema-validated saves (`validState`), commit-then-animate for RNG outcomes, and a WebGL2 → Canvas2D or WebGPU → WebGL2 fallback.
- **Self-verification hooks.** `audit*()` functions, debug toggles and lil-gui panels, and benchmark pages (AstralEngine broadphase). These suggest the authors iterated with the model on measurable checks.

## 6. Common failure modes / quality gaps

1. **Frame-rate-dependent loops.** Some games do `update(); draw(); rAF` with no dt (Astraea shmup), so speed depends on the refresh rate.
2. **Size bloat.** three.js (about 600 KB–1.5 MB) and base64 PNGs get pasted inline (Aura Farmer is 7 MB for a 36 KB game). That makes diffs and edits painful and wastes model context. A CDN importmap (swissmarley titles at 40–70 KB) is far leaner.
3. **"Single file" that isn't.** 13 collected files are Vite dev shells (`/src/main.js`) and are blank on their own. Bundled `dist/` builds (Rimefall, Dustwake, HARDWOOD) are minified and unreadable as reference.
4. **Meta-progression without persistence** (Astraea's hangar resets on reload), or the reverse: saves with no versioning or validation (the good ones version their key and validate).
5. **Bare-minimum genre implementations** when the prompt was generic, e.g. Tetris without a 7-bag, preview, hold, ghost piece or levels. The model reproduces only the surface of a genre unless the prompt lists the expected standard features.
6. **Shallow content.** Many games have one loop and no difficulty ramp past a scaling multiplier. Wave tables usually stop after about 7 entries (`[11,17,23,29,36,44,51][n-1]||0` silently spawns 0 enemies after wave 7).
7. **Overloaded text and marketing.** The landing-page copy ("Small blocks. Endless possibility.") can be longer than the tutorial, and the 6 importmap games load three.js from jsDelivr, so they **fail offline**. The inlined-library games trade size for working offline.
8. **Mixed-language UI and hard-coded strings.** Strings are inline in Chinese, Korean, Vietnamese, Portuguese or Russian with no i18n layer, which makes reuse harder.
9. **Global-state spaghetti in the larger files.** Dozens of top-level `let` variables (e.g. `let score=0,best=0,energy=100,aim=250,current=0,…` on one line) and multi-thousand-character minified lines from one-shot generation are hard to extend by hand. Prefer the class or module split seen in Astraea and ECHOSEA.
10. **Collection hygiene (for anyone building datasets).** Name-matching "astra" pulled in Astray (2013) and AstralEngine, and whole game-mirror repos brought in ripped commercial games. Always check provenance before you treat a file as model output.
