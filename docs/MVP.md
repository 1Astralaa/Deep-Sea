# Stage 2: Smallest Playable Version ("Shift Zero")

**Goal:** prove the core loop is fun in about 10 minutes of play: *go down, grab loot, avoid one creature, manage oxygen, get back, meet the quota.*
If this isn't tense and fun with boxes and fog, more content won't fix it.

It's single-player, but built **host-style from day one** (see "Multiplayer-ready rules" below), so Stage 5 adds networking instead of rewriting the game.

---

## The one map: "Gable Street", Drowned Calloway (Zone 1, about 60 m deep)

- **Size:** about 80 × 80 m and about 25 m tall. Hand-built from simple boxes in code.
- **Layout:**
  - The **Minnow** sits on the seabed at one end. Its airlock is the start and the exit.
  - One drowned street runs away from it, with **6 tilted houses** (2 can be entered), a collapsed **schoolhouse** at the far end, and broken **streetlamps** along the road.
  - A raised rock ledge and an alley give an alternative route back.
- **Visibility:** heavy blue-green fog. You can see about 12 m with your lamp on and about 4 m with it off. Beyond that is darkness.
- **Valuables:** 10 relics placed at fixed spots, with the best ones deepest in (the schoolhouse).

## The one creature: the Lamplighter

It's moved to Zone 1 for this test because drowned streetlamps are the perfect hiding place for it.

| | |
|---|---|
| **Placement** | 1 Lamplighter standing among 5 real (unlit) streetlamps. Its spot is randomly chosen from 3 each shift, so players can't memorise it. |
| **Rule** | If **your lamp is on** and you're within 15 m, it slowly turns towards you. If you come within **4 m** of its glowing bulb, it **grabs** you. |
| **Warning signs** | Its bulb is the only lit lamp in a dead town. Its light **flickers out of step** with the music. A faint **hiss** gets louder the closer you are. |
| **Survive** | Turn your lamp off and go around it. It never chases: it's an ambush creature. |
| **Grabbed** | 3 seconds of struggling (mash the interact button) can break free once per shift. A second grab = death. |
| **Document** | Hold Scan while looking at it from 8–25 m for 3 seconds = **$60** bonus, once per shift. |

Every death is avoidable: the creature is visible, audible and never moves from its spot.

## Oxygen

- 100% tank lasts **4 minutes** of normal swimming.
- **Sprinting** uses oxygen ×2. **Being grabbed** uses it ×3.
- **Refill:** enter the Minnow (fills 25% per second).
- **At 20%:** alarm beeps and heavier breathing. **At 0%:** 10 seconds of blurring vision, then death.

## The one item type: Relics

- One code type, `Relic`, with a few looks (pocket watch, church bell, typewriter) and two numbers: **value** and **weight**.
- **Carry one at a time.** Weight slows swimming (a light relic is −10% speed, a heavy one −40%).
- **Drop** at any time. Dropping heavy items makes a thud (no effect yet; it's a hook for the Hushmaw later).
- Bring it into the Minnow to put it in the hold. Only relics in the hold count.
- The 10 relics are worth about **$400** in total.

## The lamp (part of the diver, not an item)

- Toggle on/off. Battery lasts about **3 minutes** while on and recharges inside the Minnow.
- It's the main decision: **lamp on = see more, but the Lamplighter notices you.**

## Quota and the shift

- **Quota: $200** in one shift. A shift timer of **10 minutes** is shown on the sub's dashboard and watch.
- At 0:00 the Minnow ascends **automatically**. Anyone outside is left behind (dies).

## Surfacing

- Inside the Minnow, **hold Ascend for 2 seconds** → 15-second ascent sequence (shaking camera, creaking, Gil's radio line).
- **Results screen:**
  - **Quota met:** payout, "Shift approved. Your contribution has been weighed." → **Next shift** (quota ×1.5, relics reset).
  - **Quota missed:** "TERMINATED" → restart from shift 1.
- **Dying** shows the cause of death and one hint, for example: *"Cause of unscheduled departure: The Lamplighter. Hint: lights that flicker on their own are not lights."*

## Controls

| Action | Keyboard/Mouse | Controller |
|---|---|---|
| Look | Mouse | Right stick |
| Swim | WASD | Left stick |
| Up / Down | Space / Ctrl (or C) | RB / LB |
| Sprint | Shift | Left stick click |
| Lamp on/off | F | Y / Triangle |
| Interact / grab / struggle | E | A / Cross |
| Drop | Q | B / Circle |
| Scan (hold) | Right mouse | Left trigger |
| Pause | Esc | Start |

## HUD (kept small, PS1-style)

Oxygen bar, lamp battery, shift timer, carried relic's value, money in the hold / quota, and a scan progress ring. Nothing else.

## Look and sound (minimum)

- **PS1 look:** renders at **320×240** then scales up pixelated, vertex "wobble", fog, and small blocky textures drawn in code.
- **4 sounds made in code:** breathing loop, Lamplighter hiss, low-oxygen beep, ascent rumble. Plus Gil's radio "murmur" beeps under his text messages.

## Gil (minimal)

3 text radio lines: on descent, at 2 minutes left, and on ascent. Example: *"Morning, team! Reminder: company equipment is worth more than you. Act accordingly!"*

---

## Multiplayer-ready rules (built in from the start)

These cost little now and save a rewrite later.

1. **The game state lives in one place** (`state`: players, relics, creature, timer, money). Rendering only *reads* it.
2. **Input becomes commands** (`{type:"move", ...}`, `{type:"grab", relicId}`). In single-player, commands go straight to the local "host".
3. **Only the host changes game state** (oxygen, grabs, relic ownership, money, creature AI). Later, clients will send commands and receive state updates.
4. **Fixed update tick** (20 updates per second) for the simulation, with smooth rendering in between.
5. **Random numbers come from a seed**, so the host can share the seed and everyone generates the same thing.

---

## What's left OUT for now

| Left out | Comes back in |
|---|---|
| Multiplayer, buddy hose, proximity voice | Stage 5 |
| The other 7 creatures, Creature Log | Stage 5 |
| Procedural maps, other zones | Stage 5 |
| Store, money between runs, upgrades, suits | Stage 5 |
| Depth limits, visor cracks and leaks | Stage 5 (no depth change in a 60 m map) |
| Deco stops and the bends | Stage 5 (the ascent is just a timed sequence for now) |
| Sound/noise system and the Hushmaw | Stage 5 |
| Currents, lift bags, two-person items | Stage 5 |
| Camera, samples, captures (only Scan exists) | Stage 5 |
| Documents, story, endings, Gil's full script | Stage 5 |
| Settings menu (just sensitivity and volume sliders) | Polish |
| Saving (a run lasts one session) | Stage 5 |

## How we'll know it works (playtest checklist)

- [ ] A new player understands "lamp on = danger near flickering lights" within 1–2 deaths.
- [ ] Players feel the pull between going to the schoolhouse (best loot) and running out of oxygen.
- [ ] At least one "I almost didn't make it back" moment per shift.
- [ ] Runs at 60 fps on an ordinary laptop in Chrome and Firefox.
- [ ] A controller works with no setup.

**Estimated build time** for an intermediate solo developer: about **2–4 weekends**, following the Stage 3 plan.
