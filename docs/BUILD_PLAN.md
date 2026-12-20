# Stage 3: Step-by-Step Build Plan

**Target:** the "Shift Zero" playable version from `docs/MVP.md`
**Tech:** Three.js + plain JavaScript (ES modules), **no build tools**, hosted on GitHub Pages
**Pace:** 16 small steps. Each one ends with something you can **see and test in the browser**, and a git commit.

---

## 1. Coming from Unity: quick translation

| Unity (C#) | This project (JavaScript + Three.js) |
|---|---|
| Scene / Hierarchy | `THREE.Scene`, with objects added using `scene.add(obj)` |
| GameObject + MeshRenderer | `THREE.Mesh(geometry, material)` |
| Prefab | A **factory function**, e.g. `makeRelicMesh(type)` returns a mesh |
| MonoBehaviour `Update()` | **Systems**: plain functions like `updateOxygen(state, dt)` called every tick |
| `FixedUpdate()` | Our **fixed tick** (20/second) for game logic; drawing happens every frame |
| Inspector values | `src/config.js`: one file of all tuning numbers |
| ScriptableObject | Plain JS objects / data files (`gable-street.js`) |
| Colliders + Rigidbody | Our own **simple collisions**: the player is a sphere, walls are boxes |
| Coroutines | Timers stored in state (`grab.timeLeft -= dt`) |
| `Debug.Log` / Console | `console.log` + the browser's **DevTools** (F12) |
| Press Play | Save the file, **refresh the browser** |
| `Input.GetAxis` | Our `input.js`, which merges keyboard, mouse and controller into one set of actions |

**Python helps too:** you'll use `python -m http.server` to run the game locally.

---

## 2. Folder structure (where every script goes)

```
Deep-Sea/
├── index.html              ← the page; loads the game
├── css/style.css           ← HUD and screen styling
├── lib/three.module.js     ← Three.js, saved in the repo (no internet dependency)
├── docs/                   ← these design docs
└── src/
    ├── main.js             ← entry point: wires everything together
    ├── config.js           ← ALL tuning numbers (oxygen rate, quota, speeds…)
    ├── core/
    │   ├── loop.js         ← fixed-tick game loop
    │   ├── rng.js          ← seeded random numbers
    │   └── math.js         ← small helpers (clamp, lerp, distance)
    ├── sim/                ← GAME LOGIC: only the host runs this
    │   ├── state.js        ← creates the game state object
    │   ├── host.js         ← receives commands, runs systems each tick
    │   ├── commands.js     ← list of command types
    │   ├── collision.js    ← sphere-vs-box collisions
    │   └── systems/
    │       ├── movement.js
    │       ├── lamp.js
    │       ├── oxygen.js
    │       ├── relics.js
    │       ├── scan.js
    │       ├── lamplighter.js
    │       └── shift.js    ← timer, quota, ascend, results
    ├── world/
    │   └── gable-street.js ← the map as data (boxes, lamps, relic spots)
    ├── render/             ← DRAWING: reads state, never changes it
    │   ├── renderer.js     ← low-res PS1 renderer + fog
    │   ├── textures.js     ← pixel textures drawn in code
    │   ├── materials.js    ← PS1 materials (vertex wobble)
    │   ├── world-view.js   ← builds map meshes
    │   ├── player-view.js  ← camera + lamp light
    │   ├── relic-view.js
    │   └── creature-view.js
    ├── input/input.js      ← keyboard, mouse, controller → actions
    ├── ui/
    │   ├── hud.js          ← oxygen bar, timer, quota…
    │   └── screens.js      ← title, death, results, terminated
    ├── audio/audio.js      ← sounds generated with the Web Audio API
    └── net/                ← (empty until Stage 5)
```

### The one rule that makes multiplayer possible later
- `sim/` **changes** the game. `render/`, `ui/` and `audio/` **only read** it.
- `input/` never touches the state directly. It sends **commands** to `host.js`.
- `sim/` may use Three.js **math** classes (`Vector3`) but never meshes, lights or the scene.

In Stage 5, `host.js` runs on one player's browser, and everyone else's commands arrive over the network instead of from their own keyboard.

---

## 3. The steps

Each step: **what you build → how to test it → commit.**
Steps marked ⭐ are the riskiest. If they work, the rest is straightforward.

### Phase A: foundations (weekend 1)

**Step 0: Project setup and hosting**
- Create the folders, `index.html`, and download Three.js into `lib/`.
- Run locally: `python -m http.server 8000` in the repo folder, then open `http://localhost:8000`. (Opening the file directly doesn't work: browsers block modules loaded from `file://`.)
- Turn on GitHub Pages: repo **Settings → Pages → Deploy from a branch → `main` / root**.
- ✅ **Test:** the page says "Below Quota" locally *and* on your `github.io` link.

**Step 1: PS1 renderer ⭐**
- Render the scene into a tiny 320×240 image, then stretch it with blocky (nearest-neighbour) scaling. Add blue-green fog and a spinning test cube with vertex wobble.
- ✅ **Test:** the cube looks crunchy and pixelated, it wobbles slightly when moving, and resizing the window keeps the pixels sharp.

**Step 2: Input (keyboard, mouse, controller)**
- Pointer lock (click to capture the mouse) and keyboard state. The **Gamepad API** for controllers, with a dead zone. All of it merges into one `actions` object (`move`, `look`, `up`, `lamp`…).
- ✅ **Test:** an on-screen debug panel shows actions changing for both keyboard and a plugged-in controller.

**Step 3: Game loop, state and host skeleton**
- `state.js` creates the state object; `loop.js` runs `host.tick()` 20 times a second and drawing every frame. Commands go input → host.
- ✅ **Test:** the debug panel shows the tick counter rising steadily at 20 per second, even when the frame rate changes.

### Phase B: being underwater (weekend 2)

**Step 4: Swimming ⭐**
- First-person camera, full 3D swimming with drift (water resistance), up/down, and sprint.
- ✅ **Test:** movement feels floaty but controllable, you keep drifting a little after letting go, and sprint is clearly faster.

**Step 5: The map and collisions**
- Build Gable Street from data: seabed, 6 houses (2 with open doors), schoolhouse, streetlamps, the Minnow. Sphere-vs-box collision so you can't swim through walls.
- ✅ **Test:** swim the whole map, then try to swim through every wall. Add `?debug` to the URL to show the collision boxes.

**Step 6: Lamp and darkness**
- Spotlight on the camera, toggle on/off, a battery that drains and recharges inside the Minnow. Fog distance changes with the lamp state.
- ✅ **Test:** turning the lamp off makes the world nearly black, the battery runs out at about 3 minutes, and it refills in the sub.

**Step 7: Oxygen and death**
- Drain rate, sprint multiplier, refill zone inside the Minnow, low-oxygen warning, blur, death screen, restart.
- ✅ **Test:** wait it out → the warning comes at 20% → death at 0. Then sprint and confirm you die about twice as fast.

### Phase C: the game (weekend 3)

**Step 8: Relics**
- 10 relics at fixed spots. Look at one and press E to pick it up, Q to drop it. Weight slows you down. Bring it into the Minnow to store it in the hold.
- ✅ **Test:** the heavy relic visibly slows you, dropped relics sink to the floor, and the hold total goes up.

**Step 9: HUD**
- Oxygen bar, lamp battery, timer, carried relic value, hold/quota, scan ring. Styled with chunky pixel fonts.
- ✅ **Test:** every number on the HUD matches the debug panel.

**Step 10: The Lamplighter ⭐**
- Creature state machine: `dormant → watching → grab → (struggle)`. Picks 1 of 3 spots each shift. Glowing bulb that flickers out of step. Grab and struggle mechanics.
- ✅ **Test:** with the lamp **off**, you can swim past safely. With it **on**, it turns towards you, and at 4 m it grabs. Mash E to escape once; the second grab kills you.

**Step 11: Scanning**
- Hold right mouse / LT on the creature at 8–25 m for 3 seconds to earn $60 once per shift.
- ✅ **Test:** too close or too far doesn't work, looking away resets progress, and the payout is added only once.

**Step 12: Shift, quota and surfacing**
- 10-minute timer, hold Ascend in the sub, ascent sequence, results screen, next shift (quota ×1.5), terminated screen, auto-ascent at 0:00 (anyone outside dies).
- ✅ **Test:** play 3 full shifts: one success, one failure, and one where the timer leaves you behind.

### Phase D: atmosphere and release (weekend 4)

**Step 13: Sound**
- Web Audio: breathing loop (faster when low on oxygen), Lamplighter hiss (louder when closer), low-oxygen beep, ascent rumble, Gil's radio murmur.
- ✅ **Test:** with your eyes closed, you can tell roughly how close the Lamplighter is.

**Step 14: Gil and screens**
- Title screen ("Click to clock in"), Gil's 3 radio lines, death hints, the dark humour text.
- ✅ **Test:** a friend can play from the title screen to the results without you explaining anything.

**Step 15: Tuning and deploy**
- Playtest using the checklist in `docs/MVP.md`, adjust numbers in `config.js` only, then push to `main` for GitHub Pages.
- ✅ **Test:** it runs at 60 fps on a normal laptop in Chrome and Firefox, from the public link.

---

## 4. Tools you'll use

| Tool | Why |
|---|---|
| **VS Code** (free) | Editor. Install the "ESLint" extension to catch typos. |
| **Python** `http.server` | Local test server (you already have Python). |
| **Browser DevTools (F12)** | Console errors, a debugger with breakpoints, a performance graph. |
| **Git + GitHub** | Commit after each step, so you can always roll back a broken step. |
| **Debug mode (`?debug`)** | Our own: collision boxes, state panel, cheat keys (infinite oxygen, teleport to sub). Built in Steps 3–5. |

## 5. Trusted learning resources

These are the official sources, which are the usual recommendations on r/threejs and r/gamedev:

- [Three.js Manual](https://threejs.org/manual/): the official beginner-friendly guide. Read "Fundamentals" and "Fog" first.
- [Three.js Docs](https://threejs.org/docs/): the reference for every class.
- [Three.js Examples](https://threejs.org/examples/): working demos with source code.
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules): how `import`/`export` works.
- [MDN: Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API) and [Pointer Lock API](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_Lock_API): controller and mouse capture.
- [MDN: Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API): generated sound.
- [Game Programming Patterns: Game Loop](https://gameprogrammingpatterns.com/game-loop.html) (free online book): why we use a fixed tick.

## 6. Risks and how we handle them

| Risk | Plan |
|---|---|
| Swimming feels bad | Step 4 is early on purpose. All feel numbers are in `config.js`, so tune before building more. |
| PS1 effect hurts performance | Low resolution actually *helps* performance. Vertex wobble is one tiny shader change. |
| Darkness too dark / unreadable | Lamp-off still shows silhouettes and the glowing creature; tune fog in `config.js`. |
| Losing motivation mid-way | Every step produces something visible. Don't skip the commits. |
| JavaScript gotchas coming from C# | Watch for `==` vs `===` (always use `===`), and `this` in callbacks (use arrow functions). The code will be commented where these come up. |

---

**Next (Stage 4):** complete, commented code delivered **one step at a time**, starting with **Step 0 (setup) + Step 1 (PS1 renderer)**, with exact file locations and how to test each.
