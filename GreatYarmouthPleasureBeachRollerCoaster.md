# Great Yarmouth Pleasure Beach Roller Coaster Blueprint Guide

Guide by [Warren Woodhouse](https://warrenwoodhouse.github.io/) with support from [Cirrus](https://warrenwoodhouse.github.io/blogs/cirralis).

Build guide for Planet Coaster: Console Edition and Planet Coaster 2: Console Edition

**No Mods and No DLC Content Packs**

This is a blue wooden rollercoaster known as the Scenic Railway at Great Yarmouth Pleasure Beach in Great Yarmouth, East Anglia, England, United Kingdom.

---

# 1. Real-ride targets

| Item | Target |
|---|---:|
| Type | Wooden scenic railway |
| Layout | Triple out-and-back |
| Footprint | About 140 m × 30 m |
| Track length | 982.4 m |
| Maximum height | 21 m |
| Largest drop | 16 m |
| Top speed | 72 km/h / 45 mph |
| Inversions | 0 |
| Drops | 9 |
| Lift | One chain lift |
| Duration | About 3 min 20 s |
| Trains in normal operation | 3 |
| Cars per train | 3 |
| Riders per train | 30 in real life |

The real ride has no track brakes in the modern sense. A brakesperson rides on the train and controls its speed. Neither Planet Coaster game can reproduce a working onboard brakeman without mods, so this blueprint uses gentle trim/block brakes only where the game needs them for safe operation. Keep them visually discreet.

---

# 2. Shared plot and orientation

Reserve a long, narrow seaside plot:

- **Length:** 140 m
- **Width:** 30 m
- On a 4 m grid: approximately **35 × 8 grid squares**
- Long axis running left-to-right in your park
- Station on the front/long side, roughly one-third from the left
- Large circular turnaround at the left/south end
- Smaller rounded turnaround at the right/north end
- Lift hill along the rear edge
- Blue cladding wrapped around most of the structure
- Sea/promenade side kept open so the blue silhouette reads clearly

Simplified plan:

```text
SEA / PROMENADE SIDE
┌──────────────────────────────────────────────────────────────────────┐
│  Big circular       Upper out-and-back runs        Rounded end     │
│  turnaround   ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~   turnaround    │
│      ◎          Drops and bunny hops crossing centre      ◎        │
│  Blue drum      Station roof / maintenance shed      Lift hill ↗   │
│        Queue → STATION → dispatch → return brakes                  │
└──────────────────────────────────────────────────────────────────────┘
PARK PATH SIDE
```

The key visual features are:

1. Bright blue cladding
2. Dark-blue band with white stars
3. Red and white stripe details
4. White railings along exposed track edges
5. Huge circular blue drum at one end
6. Long, low, wave-like roofline
7. Track repeatedly crossing over itself inside a narrow footprint
8. Station tucked into the front side rather than standing separately

---

# 3. Track sequence and height plan

Build in ride order. Heights are above the station/platform level.

| Section | Height guide | Build notes |
|---|---:|---|
| Station | 4 m | Long station inside blue building |
| Dispatch curve | 4 m → 3 m | Gentle curve out of station |
| Approach to lift | 3 m | Straighten along rear edge |
| Chain lift | 3 m → 21 m | Long, steady lift; do not make it too steep |
| Crest and first turn | 21 m | Rounded turn at high end |
| Drop 1 | 21 m → 7 m | Large first drop, about 35° maximum |
| Rise | 7 m → 15 m | Climb into structure |
| Drop 2 / headchopper | 15 m → 5 m | Dive beneath an upper track/support section |
| Rise and turnaround | 5 m → 13 m | Sweeping end turn |
| Drop 3 | 13 m → 5 m | Long descending run |
| Bunny hop 1 | 5 m → 8 m → 5 m | Small airtime hill |
| Bunny hop 2 | 5 m → 8 m → 5 m | Repeat rhythm |
| Rise | 5 m → 12 m | Climb toward opposite end |
| Drop 4 | 12 m → 5 m | Descending turn |
| Rise | 5 m → 11 m | Cross over lower track |
| Drop 5 | 11 m → 5 m | Keep banking gentle |
| Bunny hop 3 | 5 m → 7 m → 5 m | Smaller hop |
| Rise | 5 m → 10 m | Final high turnaround |
| Drop 6 | 10 m → 5 m | Long return run |
| Bunny hop 4 | 5 m → 7 m → 5 m | Airtime |
| Drop 7 | 7 m → 4 m | Low sweeping descent |
| Rise | 4 m → 8 m | Final climb inside blue drum |
| Drop 8 | 8 m → 4 m | Circular descending turn |
| Final rise | 4 m → 6 m | Prepare for station approach |
| Drop 9 | 6 m → 4 m | Gentle final descent |
| Brake run | 4 m | Long, gentle brakes into station |

This gives nine recognisable drops without making the layout feel like a modern hypercoaster. Keep banking modest: mostly **0–35°**, with the strongest banking only on end turnarounds. The real ride feels fast because it is long, low, wooden and close to the structure, not because it has extreme elements.

## Making the triple out-and-back fit

Think of the layout as three long passes inside the blue shell:

1. **Pass 1:** Lift, first large drop, headchopper drop
2. **Pass 2:** Return run with bunny hops and crossover
3. **Pass 3:** Final return, circular drum descent and station approach

Alternate high and low passes so the track crosses over itself in the centre. If you run out of width, tighten the end turnarounds before shortening the long straights; the long narrow silhouette is essential.

---

# 4. Blueprint A — Planet Coaster: Console Edition, PS5, no DLC

## Coaster choice

Use **The Monster** wooden coaster as the main no-DLC choice.

Why:

- Classic wooden-coaster look
- Philadelphia Toboggan-style trains suit a historic scenic railway better than modern Millennium Flyer-style trains
- Better capacity and train length than the side-friction option
- Easier to complete a long 982 m layout reliably

Alternative for authenticity: **Hop The Gaps**, the wooden side-friction coaster, if it is available in your base-game menu. It looks closer in concept, but its small trains and side-friction behaviour make a full-length, multi-train recreation harder. For a playable Great Yarmouth recreation, The Monster is the safer blueprint choice.

Avoid DLC wooden types such as Zephyrus and Aces Sky for this build.

## Setup

1. Use Sandbox or a flat seaside park.
2. Mark a 140 m × 30 m rectangle with paths or temporary fences.
3. Place the station first, raised about 4 m.
4. Build the track before the blue cladding.
5. Use medium track pieces on straights and short pieces on turnarounds and bunny hops.
6. Smooth transitions after each pass.
7. Save separate versions:
   - `Yarmouth PC1 Track`
   - `Yarmouth PC1 Blue Shell`
   - `Yarmouth PC1 Final`

## Station and trains

1. Station length: approximately **28–34 m** to suggest the long real trains.
2. Try **3 trains** for normal operation.
3. Use the longest train length that fits the station without awkward overhang.
4. The game will not reproduce 30 riders per train exactly; prioritise the long-train look.
5. Add block brakes only where needed:
   - Before the lift, if trains stack
   - On the final brake run
   - One discreet mid-course trim only if the train is far too fast

## Build order

1. Station and dispatch curve.
2. Rear straight and chain lift to 21 m.
3. High turnaround.
4. Drop 1.
5. Rise and headchopper Drop 2 beneath the lift/upper structure.
6. End turnaround.
7. Return pass with Drops 3–5 and bunny hops.
8. Centre crossover.
9. Final pass into the big circular drum.
10. Circular descending turn.
11. Final rise, Drop 9 and brake run.
12. Connect to station with hand-built short pieces; use autocomplete only for a short aligned gap.

## Blue shell in Console Edition

Build the shell after the track tests successfully.

1. Use large flat wall panels in bright blue.
2. Build the long sides as a series of slightly angled wall sections following the wave-like roofline.
3. Build the big end drum from curved wall pieces if available, or many short flat panels arranged in a circle.
4. Add a dark-blue horizontal band.
5. Add white star shapes or small white signs along the band.
6. Add thin red and white stripes above and below the dark-blue band.
7. Add white railings along exposed upper track edges.
8. Add arched window/door shapes near ground level on the drum.
9. Put `PLEASURE BEACH YARMOUTH` and `ROLLER COASTER` signs on the drum and upper cladding.
10. Leave openings where track passes through the shell; do not bury the whole coaster inside a solid box.

Console performance tip: build the shell as a separate scenery group/blueprint. If the Oswald-Eugene counter becomes a problem, reduce individual stars and railings first, not the main blue silhouette.

---

# 5. Blueprint B — Planet Coaster 2: Console Edition, PS5, no DLC

## Coaster choice

Use **Kingdom Isle — Wooden**.

It is a standard-edition/base-game wooden coaster and gives the rougher, classic wooden feel wanted for a scenic railway.

Alternative base-game choice: **Grand Coasters Worldwide — Wooden**, if you prefer its train/track look. It is also standard edition. Kingdom Isle is the first recommendation for Great Yarmouth because the ride should feel old, lively and slightly rough.

Avoid these for this no-DLC build:

- City Peninsula — Wooden
- Eddie Fun Mitchell Company — Wooden/Side Friction
- Whitelake Amusement Shore — Wooden/Wild Mouse

Those are the tempting scenic/side-friction options, but they are DLC-marked in the ride guide.

## Setup

1. Reserve the same 140 m × 30 m plot.
2. Place the station on the front long side.
3. Build track first, shell second.
4. Use heatmaps to check speed and airtime on bunny hops.
5. Use custom supports or support colour changes to keep the structure timber-like.
6. Save track-only and final versions separately.

## Station and trains

1. Station length: **28–34 m**.
2. Station height: about **4 m**.
3. Start with **1 train** for testing.
4. Move to **3 trains** once block brakes and dispatch timing behave.
5. Use the longest practical train that fits the station.
6. Keep final brakes long and gentle to imitate the brakeman bringing the train in smoothly.

## Build order

Follow the shared height plan:

1. Station dispatch curve.
2. Rear approach and chain lift to 21 m.
3. High turnaround.
4. Drop 1.
5. Headchopper Drop 2 under upper track.
6. End turnaround.
7. Return pass with bunny hops.
8. Centre crossover.
9. Final pass and circular drum descent.
10. Drop 9 and final brake run.
11. Hand-connect to station.

## Planet Coaster 2 refinements

1. Use blue wall panels with a dark-blue star band.
2. Add red/white pinstripes.
3. Build the circular drum with curved pieces or segmented panels.
4. Add white railings and walkway strips beside exposed track.
5. Add signs:
   - `ROLLER COASTER`
   - `PLEASURE BEACH`
   - `YARMOUTH`
   - `SCENIC RAILWAY`
6. Add seaside details outside the footprint:
   - Promenade path
   - Sand/terrain edge
   - Lamp posts
   - Small kiosks
   - Fencing along the road side
7. Use warm evening lighting inside the station and cool white floodlights on the blue shell.

---

# 6. Colour palette

Use these as starting points and adjust under your park lighting:

| Part | Colour |
|---|---|
| Main cladding | Bright sky blue |
| Star band | Dark navy blue |
| Stars | White |
| Stripes | Red and white |
| Track | Weathered pale wood / light grey-brown |
| Supports inside shell | Dark timber brown |
| Railings | White |
| Station roof | Dark grey |
| Signs | Red lettering on white or blue |
| Trains | Try red, green and yellow train colour variants if the game allows separate train colours |

The screenshot’s identity comes from the blue shell. If you only have time for three scenery details, do:

1. Blue cladding
2. Dark-blue star band
3. Big circular drum

Those three will make it recognisable immediately.

---

# 7. Operations and testing targets

Aim for:

- **Length:** 900–1,050 m
- **Height:** 20–22 m
- **Top speed:** 65–75 km/h
- **Drops:** 9
- **Inversions:** 0
- **Duration:** about 3–3½ minutes
- **Trains:** 3
- **Fear:** moderate
- **Nausea:** low to moderate
- **Excitement:** boosted by length, airtime, headchoppers and scenery

If the ride is too slow:

- Raise Drop 1 entry to the full 21 m.
- Reduce braking.
- Make bunny hops slightly lower so the train keeps speed.
- Smooth kinks at turnarounds.

If the ride is too fast:

- Add a gentle trim before the final drum.
- Raise bunny-hop crests slightly.
- Lengthen the final brake run.
- Do not add a launch or steep modern drop; that would break the scenic-railway character.

If trains stack:

- Increase dispatch interval.
- Check block brake placement.
- Reduce to two trains for smoother operation, then try three again after lengthening the brake run.

---

# 8. Final checklist

- [ ] No mods used
- [ ] No DLC coaster or scenery required
- [ ] 140 m × 30 m plot reserved
- [ ] Station on front long side
- [ ] One chain lift to about 21 m
- [ ] Triple out-and-back layout
- [ ] Nine drops
- [ ] Headchopper second drop
- [ ] Bunny-hop sequence
- [ ] Big circular blue drum
- [ ] Bright blue cladding
- [ ] Dark-blue band with white stars
- [ ] Red and white stripes
- [ ] White railings
- [ ] `ROLLER COASTER` signage
- [ ] Three trains tested
- [ ] Final brake run long and gentle
- [ ] Seaside/promenade setting added
- [ ] Track-only and final blueprints saved separately

Build the wooden track first, get the nine drops working, then wrap it in the blue shell. That is the secret to this one: the coaster is the skeleton, but the blue cladding is the face everyone recognises.
