# Game Design Document — Stage 1

> Co-op underwater horror · 1–4 players · First-person · Desktop (keyboard/mouse + controller)
> Tech: Three.js + plain JavaScript, hosted on GitHub Pages · Host-authoritative peer-to-peer multiplayer
> Structure: roguelite · Art: PS1-style, all made in code to start (replaceable later)
> Gore level: **implied, not shown** (assumed; tell me if you want more)

---

## 1. Title ideas

| Title | Why it works |
|---|---|
| **Below Quota** | Joke and threat in two words. You're below the surface *and* below target. |
| **Lowlight** | Moody, short, and it ties into the central mystery (the light at the bottom). |
| **Deep Shift** | Plain and memorable: a work shift, and a shift in what you think is down there. |

The rest of this document uses **Below Quota** as the working title.

---

## 2. What makes it unique

1. **Light is a team language.** Every diver has a lamp in their own colour. One predator copies lamp light, so the rule is: *never swim towards a light you can't name.*
2. **The buddy system is a mechanic.** Divers share oxygen through a buddy hose, which means staying close. One predator only takes divers who are alone.
3. **Escapes have to be planned.** The submersible must pause at decompression stops on the way up. You can't just panic and leave, so the trip home is part of the danger.
4. **How you document a creature sets the risk and the pay.** Scanning from far away is safe and cheap. Photos, samples and live captures pay more and are much more dangerous.
5. **Your boss is a sound source.** The company radio contact's mandatory announcements can attract a sound-hunting creature. Silencing him costs money.
6. **Dead divers come back.** When your diver dies, their helmet (with name and serial number) can appear on a creature in a later run.
7. **A different story shape from Pressure.** Pressure is an escape through one facility on foot. Here you're on repeated paid work trips from a support ship, with a submersible as a mobile base, open swimming, and a quota. The horror comes from what the company is *feeding*, not from what it built.

---

## 3. The setting

**The Sallow Reach** is a cold, grey stretch of ocean. In 1962 the coastal town of **Port Calloway** slid into the sea overnight. The official explanation was an "undersea landslide". Below the drowned town, the seabed steps down through old industrial ruins, an abandoned research station and finally a trench called **the Hollow**.

Players live and work aboard the support ship **MV *Generous Terms***. Each shift they're lowered by cable in a cramped three-seat submersible, the **MRV-3 "Minnow"** (fits four "if everyone exhales").

---

## 4. Core loop

```
┌─ CONTRACT (3 shifts to reach the quota) ─────────────────────────────┐
│ 1. Accept contract, pick a dive site (zone + modifier, e.g. "strong   │
│    currents", "low visibility")                                       │
│ 2. Buy gear from the Company Store, share it out                      │
│ 3. Descend in the Minnow; leave through the airlock to explore        │
│ 4. Scan / photograph / sample / capture creatures; salvage valuables  │
│ 5. Go deeper (more pay, worse creatures) or head back to the sub      │
│ 6. Ascend with deco stops → surface → get paid                        │
│ 7. Upgrade gear; after shift 3, meet the quota or be TERMINATED       │
└───────────────────────────────────────────────────────────────────────┘
```

**Roguelite rules**
- **Each run** starts with cash = $0, basic gear and Zone 1 only. Missing a quota ends the run ("Your employment and oxygen privileges have been revoked").
- **Kept between runs:** the Creature Log, collected Documents, story progress, cosmetic helmet decals, and the names of divers who died (for the helmet feature).
- **Quota growth:** Contract 1 = $300, then ×1.5 roughly each contract. Meeting a quota unlocks the next zone for the rest of that run.
- **A shift lasts about 12–15 minutes underwater.** The sub's power runs down, and at zero the support ship winches it up, with or without you.

---

## 5. Underwater mechanics

| System | How it works | Why it matters |
|---|---|---|
| **Oxygen** | Tank drains steadily. Sprinting ×2, panic (near a creature, in darkness, low health) ×1.5. Refill inside the sub. **Buddy hose:** hold a button next to a teammate to split their tank 50/50. | Forces you to plan routes and stay close to others. |
| **Depth** | Each suit has a safe depth. Past it, the visor gets **cracks** (visible on screen), then **leaks** (oxygen drains faster). Fix with a Hull Patch. | Pushes deeper become a deliberate gamble. |
| **Light** | Lamp battery runs about 6 minutes on, then must recharge in the sub. Flares are bright, short and loud to some creatures. Light **attracts** Driftlings, the Lamplighter and the Bellwether, and **repels** Tenders. | No single right choice: it depends on what's nearby. |
| **Sound** | Every action makes a noise radius: swimming, sprinting (bubbles), dropping cargo, sonar ping, scooter motor, the company radio. The HUD shows a small "noise ring" icon. Voice chat (added later) adds noise too. | Gives the sound-hunter clear, learnable rules. |
| **Movement** | Full 3D swimming with drift (you keep moving after letting go). Cargo slows you by weight. Currents push you along fixed paths. Heavy salvage needs a **lift bag** (inflating it uses oxygen) or two divers. | The water feels heavy and teamwork matters. |
| **Ascent** | The sub must stop at deco stops (e.g. 30 seconds every 100 m). Skipping them gives **the bends**: blurry, shaking vision and slower movement next shift, or death if you skip too many. Divers swimming up alone face the same rule. | Escapes need planning. Panicking makes it worse. |

---

## 6. Creatures (8 across 4 zones)

**Zones:** 1 Drowned Calloway (0–150 m) · 2 The Cannery Shelf (150–500 m) · 3 Station Verity & the Slope (500–1,500 m) · 4 The Hollow (1,500 m+)

**Documentation methods (paid per creature, best method only):**
Scan (safe, from up to 25 m) < Photo (camera, within 10 m) < Sample (touch range) < Live Capture (special gear, heavy to carry)

### 1. Driftlings — *harmless* · Zone 1–2
- **Appearance:** fist-sized clear jelly blobs, each with one slow-blinking blue-green light. They drift in groups of 5–20.
- **Behaviour:** they follow your lamp. If touched, they flash brightly and make a soft chime.
- **Warning signs:** none (they *are* the warning). **When they all go dark at once, a predator is near.**
- **Survive:** they're harmless, but bumping into a swarm makes noise.
- **Document:** scan $5 · photo of 5+ in the frame $15 · capture in a jar $40.
- **Interaction:** they go dark when a Hushmaw or Lamplighter comes near, and the Lamplighter eats them. They're the game's natural danger alarm.

### 2. Shellback Warden — *defensive* · Zone 1
- **Appearance:** a crab the size of a car bonnet, its shell grown over with roof tiles and door hinges from drowned houses. It lives in doorways.
- **Behaviour:** it guards its den, a house full of salvage. It notices movement, not light.
- **Warning signs:** clicking that speeds up the closer you get. Fast clicking = one more metre and it snaps.
- **Survive:** back off slowly, or hold still (it ignores still divers). A snap cracks your visor and knocks you back. It won't chase.
- **Document:** scan $10 · photo $25 · sample (a shed shell fragment outside the den) $45.
- **Interaction:** it snaps at *anything* entering its den. Lure a predator past a Warden's door.

### 3. The Lamplighter — *predator, drawn to light* · Zone 2
- **Appearance:** a thin, 4-metre stalk standing among drowned streetlamps in the old harbour district. Its "head" is a glowing glass-like bulb. It looks exactly like a lamppost until it moves.
- **Behaviour:** it stays still and lets its lure shine. Divers who swim within 4 m of the lure get grabbed. If your lamp is on, it slowly sways towards you.
- **Warning signs:** a lit lamp in a town with no power. Its warm yellow light **flickers out of step with everything else**, and you hear a faint gas-like hiss.
- **Survive:** turn your lamp off (it loses track of you), and don't swim towards a light you can't name. Each teammate's lamp has their own colour for this reason. A grabbed diver can be freed if a teammate hits it with a flare within 5 seconds.
- **Document:** scan $40 · photo with the flash **off** $90 (flash makes it strike) · sample (a fallen bulb shard) $150.
- **Interaction:** eats Driftlings. A Loamback's silt cloud blinds it completely.

### 4. Loamback — *harmless giant* · Zone 2–3
- **Appearance:** a slow creature like a whale-sized sea cucumber, grey-brown, covered in wiggling feeding fronds.
- **Behaviour:** it grazes along the seabed, stirring up thick silt clouds. It can shove divers and block tunnels.
- **Warning signs:** a deep rumbling groan and drifting silt.
- **Survive:** it's harmless, but don't get pinned against walls (minor damage). Hide in its silt cloud to break line of sight.
- **Document:** scan the whole length (swim alongside for 10 seconds) $60 · sample (scrape) $80.
- **Interaction:** its silt blinds the Lamplighter. Tenders keep their distance from it.

### 5. Bellwether — *defensive* · Zone 3
- **Appearance:** a huge, slow, bell-shaped colony creature (like a giant jellyfish chain), 6 m tall and faintly ribbed, with a curtain of stinging threads.
- **Behaviour:** when bright light hits it, it rings: a deep, tolling *BONG* that carries a long way. If touched, it releases a stinging cloud (blurred vision and oxygen drain).
- **Warning signs:** it hums softly when a lamp first touches it. That's your 2 seconds to look away.
- **Survive:** dim your lamp or keep it off the bell, and don't touch the threads.
- **Document:** scan $50 · photo with a red filter (low light) $120 · hydrophone recording of its toll $140.
- **Interaction:** **its toll draws every Hushmaw in range.** That's dangerous, or useful: ring it on purpose to pull a Hushmaw away from your team.

### 6. Hushmaw — *predator, hunts by sound* · Zone 3–4
- **Appearance:** eyeless, eel-like, 8 m long, with an oversized hinged jaw and pale skin. Mostly heard, rarely seen.
- **Behaviour:** it swims towards the loudest noise in range: sonar, dropped cargo, the scooter, sprint bubbles, **the company radio**, and later voice chat.
- **Warning signs:** (1) Driftlings go dark, (2) background sound gets quieter and your heartbeat gets louder, (3) a low pressure "inhale" thump just before it lunges.
- **Survive:** stop moving and go silent. It circles and leaves within about 20 seconds. Throw a noisemaker away from the team. Buy the radio mute upgrade.
- **Document:** a hydrophone recording of its hunting call $200 (the safe way) · photo $350 (very risky).
- **Interaction:** the Bellwether's toll lures it. During the Wick's "Breath" it freezes.

### 7. Tender — *predator, avoids light* · Zone 4 (rarely Zone 3)
- **Appearance:** gaunt, long-armed, human-sized, wearing **old diving helmets**: Verity-era brass, old company helmets, and *the helmets of divers who died in your earlier runs*.
- **Behaviour:** it stalks in the dark and only takes **divers who are alone** (no teammate within 12 m). It drags them towards the Wick. It backs away from direct light.
- **Warning signs:** slow **tapping on your helmet glass or the sub hull**, and your radio playing your own breathing back with a delay.
- **Survive:** keep your lamp on and stay within 12 m of a teammate. Pointing a lamp at it pushes it back. A dragged diver can be saved by a teammate's flare.
- **Document:** photo (lamp on, so it backs away) $250 · photo of a helmet's serial number $100 bonus + unlocks a story file · live capture (late-game cage) $900.
- **Interaction:** it carries captured creatures and divers to the Wick. It avoids Loambacks and freezes during the Breath.

### 8. The Wick — *colossal, not fightable* · Zone 4 floor
- **Appearance:** a vast glowing shape buried in the floor of the Hollow. All you see is a slow, pulsing amber glow and huge ribbed walls that might be its body.
- **Behaviour:** every 2–3 minutes it **breathes**: a strong current pulls everything downward towards it for 10 seconds.
- **Warning signs:** all glowing creatures in the zone brighten together, a rising low tone, and loose silt starts sliding downhill.
- **Survive:** grab a handhold (hold a button near rocks or pipes) or get inside a structure. Being pulled into the glow means death.
- **Document:** depth-pressure reading at its rim $500 · the final contract objective: retrieve **"the Ember"** (see Endings).
- **Interaction:** everything freezes during the Breath. Tenders feed it.

### The Creature Log
An in-game handbook (a battered company tablet) that fills in as you learn:
- **Unknown:** a silhouette and "???".
- **Scanned:** name, zone and a description written by the company in the cheerful corporate voice.
- **Photographed:** a picture, warning signs and the payout table.
- **Sampled or captured:** survival tips and the creature interaction. A dead diver's handwritten notes appear in the margins: "DON'T follow the lights."
- **Death entries:** when a creature kills you, its entry gets a red stamp, "CAUSE OF UNSCHEDULED DEPARTURE", plus one hint about what you did wrong. That's how every death becomes a lesson.

Progress is kept across runs.

---

## 7. The Company

**Mirelight Ocean Recovery Co.**
*"Bringing the Deep to Light!"*

**Public image:** a friendly, eco-friendly salvage and ocean-research company. Its mascot is **Glim**, a smiling cartoon lanternfish with a hard hat. Its posters show sunrise over clean water. "Every specimen you recover helps us understand our oceans!"

**What it claims:** environmental surveys, heritage salvage of Port Calloway, and cataloguing new species for science.

**What it really wants:** the Wick's light keeps living things from ageing. Mirelight's founder, **Cornelius Vane**, found it in 1962, the night Port Calloway sank, and he's still alive at 131. Creatures brought to the surface are processed for glowing tissue for the board. But the Wick is **fading**, and it has to be fed. The quota is the board's medicine. Divers who don't come back count towards the tonnage.

### Your contact: Gil Harrow, Topside Liaison
Relentlessly upbeat, like a radio presenter from the 1970s. He calls deaths "unscheduled departures" and reads sponsored messages mid-emergency ("Lost a teammate? Grief counselling is now available for a low monthly fee!"). He always knows your name before you sign.

The truth, revealed slowly: Gil was **Diver #0014, hired 1971**. He was "promoted" and is kept alive by the Wick's light in a tank below deck. His transmissions sometimes come from *below* the sub.

Gil's broadcasts are mandatory and **loud**. They can draw a Hushmaw until you buy the Radio Mute upgrade ($150, "Requires manager approval. Approval granted.").

### Rules, fines and safety notices (shown on posters and loading screens)
- **Rule 3:** Company equipment is worth more than you. Act accordingly.
- **Rule 7:** Liaison announcements may not be muted, ignored or described as "a lot".
- **Rule 12:** Do not follow lights you cannot name. Do not name lights.
- **Rule 14b:** Remains of employees are company property and count towards quota at standard tonnage rates.
- **Fines:** surfacing without a teammate: $25 per teammate ("paperwork"). Lost camera: $80. Lost diver: $0 (diver not insured). Rapid ascent: $40 "medical review". Using the word "monster" on the radio: $5.
- **Safety notice:** "If you hear tapping, it is the hull settling. The hull does not settle."
- **Safety notice:** "Panic uses oxygen. Oxygen costs money. Please do not panic."
- **Termination letter:** "Thank you for your service. Your contribution has been weighed."

### 5 documents players can find
1. **Memo — "Re: Lamp Discipline" (Zone 2).** "Effective immediately, divers are to carry lamps in assigned colours. Three teams last quarter followed an unassigned lamp. One team came back. They would like to stop being asked about it."
2. **Payroll page (Zone 1, in the sub's glovebox).** "HARROW, G. — Hired 1971 — Status: ACTIVE (Liaison) — Pay rate: N/A, compensated in kind — Next review: N/A." A note in the margin: "How is he still on this?"
3. **Verity Deepworks diver's slate (Zone 3, Station Verity).** "The tapping is our helmet codes. Somebody down there knows our call signs. Rowe went out alone at 0300. The tapping is Rowe's code now."
4. **Board minutes, excerpt (Zone 3, sealed office).** "Asset Zero output down 14% this year. Chairman Vane's condition stable but declining. Motion carried: increase organic delivery. Clarification requested on whether staff count as organic. Answer: yes."
5. **A child's letter, 1962 (Zone 1, drowned schoolhouse).** "Dear Gran, a light came up the bay the night before the water did. Mr Vane from the cannery went out in a rowing boat to look at it. Mum says don't look at it. Everybody looked."

### Central mystery
**What is the light at the bottom of the Hollow, and why does Mirelight need it kept burning?**

### 2 endings (after the final contract: "Retrieve the Ember")
- **A — "Employee of the Month" (obey):** you bring the Ember, the Wick's glowing core, to the surface. The board is saved, and Vane personally shakes your (now oddly glowing) hand. Final scene: a new crew boards the *Generous Terms*, and the cheerful voice briefing them on the radio is **yours**.
- **B — "Lights Out" (defy):** the whole team goes dark and silent at the Wick's edge while one diver pulls the Ember and **lets it sink**. Every glowing thing in the ocean goes out, and every predator wakes. You make a final ascent in total darkness, with the deco stops still required. On the surface the ship's lights are off and the boardroom is full of very old, very still men. Gil's last broadcast: "Well. Somebody had to. Clock out, team." Final payslip: **$0.00 — Position eliminated.**

---

## 8. Equipment

| Item | Cost | Use | Catch |
|---|---|---|---|
| Helmet Lamp (coloured) | free | light | ~6 min battery; attracts some creatures |
| Scanner | free | safe, low-pay documenting | 3 s scan; makes a small beep |
| Camera | $60 | photos (medium pay) | flash attracts the Lamplighter |
| Sample Kit | $40 | samples (high pay) | needs touching range |
| Specimen Jar | $25 | capture small creatures | fragile: breaks if dropped |
| Hydrophone | $90 | record sounds (safe high pay for sound creatures) | must hold still for 4 s |
| Flare (×3) | $20 | bright burst; frees grabbed divers; pushes Tenders back | loud; draws Bellwethers |
| Noisemaker | $30 | throwable decoy for Hushmaw | single use |
| Buddy Hose | $35 | share oxygen | tethers you within 3 m while used |
| Spare O₂ Canister | $50 | +50% tank | heavy |
| Hull Patch | $45 | fix a cracked visor | takes 5 s, both hands |
| Red Filter | $40 | dim light for Bellwether photos | short range |
| Lift Bag | $55 | float heavy salvage (uses oxygen to inflate) | slow, and it pops if punctured |
| Dive Scooter | $200 | fast travel | very loud |
| Sonar Pinger | $120 | shows the area on the sub screen | heard by the Hushmaw |
| Containment Cage | $400 | late-game live captures | needs 2 divers to carry |

---

## 9. Progression

| Track | Upgrades |
|---|---|
| **Suits** (per diver, per run) | Standard (200 m) → Reinforced ($250, 600 m) → Deepshell ($600, 1,600 m) → Abyssal ($1,200, 2,500 m) |
| **The Minnow** (shared, per run) | Bigger hold · faster deco stops · brighter exterior lights · Radio Mute · longer shift timer |
| **Zones** | Zone 2 after Contract 1 · Zone 3 after Contract 3 · Zone 4 after Contract 5 · "Retrieve the Ember" contract after Contract 7 |
| **Story** (kept between runs) | Creature Log entries, Documents, Gil's slipping memories (new radio lines unlock as you find files), endings |

A full successful run takes about 8 contracts (roughly 2–3 hours). Most early runs will end in Zone 2 or 3, which is fine for a roguelite.

---

## 10. Scope check (honest warnings)

| Idea | Verdict | Plan |
|---|---|---|
| Full physics carrying (R.E.P.O. style) synced over the network | **Too ambitious for solo** | Fake it: items attach to the diver and slow them by weight. Two-person items need two grab points held at once. Only the host simulates. |
| Proximity voice chat | Doable later | Stage 5. Peer-to-peer audio over the same connection, with volume and creature noise based on distance. |
| Procedural maps in full 3D | Hard | Build from **hand-made room "chunks"** snapped together (like dungeon generators), not freeform caves. |
| 8 creatures with unique AI | Doable, slowly | Every creature uses the same simple **state machine** (idle → notice → hunt → attack → leave), with different triggers. |
| Voice-acted story | Not needed | Text radio messages with a filtered beep or murmur sound (the "Animal Crossing" trick). |
| PS1 graphics made in code | Very doable | Low-resolution rendering scaled up, vertex "wobble", fog and colour-limited textures drawn in code. |
| Controller support | Easy | The browser's Gamepad API. Planned into input from day one. |
| Strict-network players can't connect | Known limit | Free connection helpers work for most players. A paid relay server can be added later if needed. |

---

**Next step (Stage 2):** the smallest playable version. One map, one creature, oxygen, one item type, a quota and a way to surface, plus a list of what's left out for now.
