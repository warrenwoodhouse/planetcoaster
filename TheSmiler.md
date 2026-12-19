# The Smiler — Complete Design Blueprints for PS5

## Planet Coaster: Console Edition and Planet Coaster 2

Prepared for Warren Woodhouse. No mods are required.

> Important correction noted: this is **The Smiler**, as shown in your screenshots, not “The Screamer”.

---

# 1. The real ride you are recreating

The Smiler at Alton Towers is a Gerstlauer Infinity Coaster in X-Sector. Use these target figures in both games:

| Item | Target |
|---|---:|
| Track length | 1,170 m |
| Maximum height / largest drop | 30 m |
| Top speed | 85 km/h / 53 mph |
| Inversions | 14 |
| Lift hills | 2 — first inclined chain lift, second vertical chain lift |
| Trains | 4 trains |
| Cars per train | 4 |
| Riders per car | 4 across |
| Riders per train | 16 |
| Approximate footprint | 120 m × 50 m |
| Ride duration target | About 2 min 45 s including lifts and brakes |
| Maximum G target | About 4.5 G |

Do not worry if the game reports a slightly different length or duration. A faithful-looking layout with the correct element order, two lifts and 14 inversions matters more than forcing the exact metre count.

## Correct inversion order

1. Heartline roll
2. Corkscrew
3. Dive loop
4. Dive loop
5. Reverse sidewinder
6. Sidewinder
7. Corkscrew
8. Corkscrew
9. Sea serpent — first inversion
10. Sea serpent — second inversion
11. Cobra roll — first inversion
12. Cobra roll — second inversion
13. Corkscrew
14. Corkscrew

Inversions 5 and 6 together form the batwing. Inversions 13 and 14 form the final double corkscrew.

---

# 2. Shared layout plan for both games

## Plot size and orientation

Reserve a flat rectangular plot:

- **Length:** 120 m
- **Width:** 50 m
- If you use the 4 m building grid, reserve approximately **30 × 13 grid squares**
- Put the station along the lower-left/long edge
- Put the Marmaliser near the centre
- Put the first lift along the rear edge
- Put the vertical lift near the centre-right
- Keep the entrance plaza outside the track footprint, at the yellow arch end

Use this simplified plan while building. It is a guide to the relationships between elements, not a survey-accurate top-down tracing.

```text
REAR OF PLOT
┌────────────────────────────────────────────────────────────────────┐
│  First lift  →→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→  │
│        ↓ turn/corkscrew                         Batwing            │
│   Dive loop ⇄ Dive loop              Sea serpent      Cobra roll  │
│              Airtime hill       MARMALISER       Airtime hill     │
│   Corkscrew          Vertical lift ↑          Double corkscrew    │
│  Station → drop → heartline roll → block brake      Final brakes  │
└────────────────────────────────────────────────────────────────────┘
ENTRANCE / YELLOW ARCH / QUEUE
```

The real layout is deliberately tangled. Build the track in ride order, but leave generous space around the centre until the batwing, sea serpent and cobra roll are placed. Those three elements need to interlock visually without colliding.

## Height plan

Use these heights as starting points. “Height” means track height above the station/platform level, not necessarily above the park ground if you sink the station into a pit.

| Section | Entry height | Exit height | Notes |
|---|---:|---:|---|
| Station | 6 m | 6 m | Raised station inside grey building |
| Station drop and heartline roll | 6 m | 2 m | Sweeping 180° left drop |
| Block brake before lift 1 | 2 m | 2 m | Short straight section |
| First chain lift | 2 m | 30 m | Inclined lift, about 40–45° |
| Turn and downward corkscrew | 30 m | 18 m | Inversion 2 |
| First dive loop | 18 m | 8 m | Inversion 3 |
| Second dive loop | 8 m | 8 m | Inversion 4; keep compact |
| Trimmed airtime hill | 8 m | 10 m | Small hill, gentle trim if too fast |
| Batwing | 10 m | 8 m | Inversions 5–6; largest-looking element |
| Corkscrew | 8 m | 6 m | Inversion 7 |
| Mid-course block brake | 6 m | 6 m | “Halfway” stop |
| Vertical lift | 6 m | 30 m | Straight up |
| Turn and downward corkscrew | 30 m | 18 m | Inversion 8 |
| Sea serpent | 18 m | 10 m | Inversions 9–10 |
| Trimmed airtime/photo hill | 10 m | 11 m | Small ejector-style hill |
| Cobra roll | 11 m | 9 m | Inversions 11–12 |
| Double corkscrew | 9 m | 6 m | Inversions 13–14 |
| Final turn and brakes | 6 m | 6 m | Return to station level |

If the train stalls, raise the entry to the failing element by 1–2 m before adding drive tyres. The real ride does not use a launch, so avoid launch track except as a last-resort testing cheat that you later remove.

## Colour scheme

- **Track rails/spine:** pale silver-grey
- **Supports:** black or very dark grey
- **Trains:** black with bright yellow fronts, seats and detailing
- **Station building:** mid-grey and dark grey panels
- **Entrance arch:** bright yellow with a black-and-white smiling face
- **Queue fences:** black metal
- **Ground inside footprint:** pale concrete
- **Marmaliser:** dark grey/black truss with yellow details
- **Signage:** yellow, black and white
- **Lighting:** white floodlights, yellow accents, occasional green/white strobes in the indoor heartline-roll section

---

# 3. Blueprint A — Planet Coaster: Console Edition on PS5

## Coaster choice

Use **Infinite**, the Gerstlauer Infinity Coaster type.

Important: in Planet Coaster: Console Edition, **Infinite is DLC content** in the Magnificent Rides Collection / Deluxe Rides Collection. It is not a mod. Your screenshot shows a Smiler creation installed with DLC required, so you may already own the necessary pack.

If Infinite is locked and you do not want to buy DLC, use **Barghest**, the Gerstlauer Eurofighter type, as the closest base-game substitute. The layout can still be built, but the trains will look less accurate and the ride will feel more like a Eurofighter.

## Sandbox setup

1. Start in Sandbox or a flat custom park.
2. Turn on angle snap while laying out the station, lifts and brake runs.
3. Turn angle snap off, or use a finer snap, for element transitions.
4. Set track length to medium pieces for general track and short pieces for tight transitions.
5. Enable smoothing after each major element rather than waiting until the whole coaster is finished.
6. Save a separate copy after the first half and again before scenery. Console blueprint limits make it sensible to keep the coaster and heavy scenery as separate blueprints if necessary.

## Station

1. Place a station approximately **24–28 m long**.
2. Raise it about **6 m** above the concrete slab.
3. Orient the dispatch end toward the left-hand sweeping drop.
4. Build the station inside a grey rectangular building.
5. Leave the dispatch end open or use a dark tunnel mouth.
6. Add a separate exit path and a baggage/queue merge area if you want the full X-Sector feel.
7. Set the train to **4 cars** if the selected coaster type permits it.
8. Start with **3 trains** for testing. Increase to **4 trains** only after block brakes are working without constant stacking.

## Track build order — Console Edition

### Section 1: Station to first lift

1. From the station, build a short straight section.
2. Curve **180° left** while dropping from 6 m to about 2 m.
3. Insert a **barrel roll / heartline roll** prefab, or build a manual inline twist using four short pieces with banking progressing through approximately 90°, 180°, 270° and 360°.
4. Keep the roll low and enclosed by the station building or a short tunnel.
5. Add a short straight **block brake** section.
6. Turn toward the rear of the plot.
7. Build the first **chain lift** up to 30 m. Use an inclined lift of roughly 40–45°, not a vertical lift.

### Section 2: Corkscrew and double dive loop

1. At the top of lift 1, make a compact **180° right-hand turnaround**.
2. Drop slightly and insert a downward **corkscrew**. This is inversion 2.
3. Continue dropping toward the centre of the plot.
4. Insert the first **dive loop** prefab. This is inversion 3.
5. Immediately follow it with a second **dive loop** in the opposite visual rhythm. This is inversion 4.
6. Keep the two dive loops close together; they should look like a tangled pair rather than two separated elements.
7. Add a small **airtime hill** with a gentle trim brake only if testing shows excessive speed.

### Section 3: Batwing and first-half finish

1. Build the batwing from a **reverse sidewinder** followed by a **sidewinder**. These are inversions 5 and 6.
2. If the prefab list does not offer the exact named pieces for Infinite, build the shape manually:
   - Half-loop upward
   - Half-corkscrew out
   - Short banked transition
   - Half-corkscrew in
   - Half-loop down
3. Make the batwing the visual centrepiece around the Marmaliser.
4. Exit into a **corkscrew**, inversion 7.
5. Add a straight **block brake** section. This is the halfway stop.
6. Add a sign here if desired: “Halfway” or “Process incomplete”.

### Section 4: Vertical lift and sea serpent

1. From the mid-course brake, turn into the **vertical chain lift**.
2. Build straight up to 30 m.
3. At the top, make a compact **180° left-hand turnaround**.
4. Drop into a downward **corkscrew**, inversion 8.
5. Continue into a **sea serpent** prefab if available. This gives inversions 9 and 10.
6. If no exact prefab is available, combine two half-loops with opposite half-corkscrews so the train exits travelling in the same direction it entered.
7. Add the second small **airtime hill**. Put the on-ride photo point here.

### Section 5: Cobra roll and finale

1. Insert a **cobra roll** prefab. This gives inversions 11 and 12.
2. Position it so it visually interlocks with the batwing.
3. Exit directly into two consecutive **corkscrews**, inversions 13 and 14.
4. Make a **180° left turn** into the final brake run.
5. Add final brakes, then a gentle return curve into the station.
6. Use autocomplete only for the last short connection. If autocomplete creates a kink, delete it and hand-build the final curve with short pieces.

## Console Edition smoothing and testing

1. Smooth each transition between prefabs.
2. Do not smooth the whole ride in one pass; it can distort the vertical lift and tight element spacing.
3. Test with one train first.
4. Check for:
   - Stalling before the batwing
   - Excessive lateral G in the dive loops
   - Head-chopper collisions with supports or scenery
   - Trains stopping awkwardly on the vertical lift
   - Final brake run failing to slow the train before the station
5. Add trim brakes only on the two airtime hills and final approach.
6. Once one train completes the circuit reliably, enable block-section operation and add trains one at a time.

## Console Edition scenery

Build scenery after the track works:

1. Pale concrete slab under the whole layout.
2. Grey station building with yellow window strips.
3. Yellow entrance arch with a smiling-face sign.
4. Black queue fences and switchbacks.
5. Marmaliser: five dark truss legs meeting above a central hub, with yellow details.
6. Add the five Marmaliser leg names on signs if you like:
   - The Inoculator
   - The Tickler
   - The Flasher
   - The Giggler
   - The Hypnotiser
7. Add industrial pipes, vents, crates, floodlights and warning signs.
8. Keep scenery out of the track clearance envelope. Test again after placing the Marmaliser legs.

---

# 4. Blueprint B — Planet Coaster 2 on PS5

## Coaster choice

Use **Jerry St. Lauer — Limitless**.

Limitless is Planet Coaster 2’s Gerstlauer Infinity-style coaster and supports the important features for The Smiler, including vertical chain lift options and inversions. It is the correct first choice. Do not use a launch for the main layout; The Smiler is lift-driven.

## Sandbox setup

1. Reserve the same 120 m × 50 m plot.
2. Place the station first and lock in the footprint before building inversions.
3. Use the special-pieces tab for loops, rolls and corkscrews where the exact element is available.
4. Build custom transitions between special pieces with short standard track sections.
5. Use heatmaps during testing for speed, vertical G, lateral G and airtime.
6. Save versions named:
   - `Smiler PC2 Track Only`
   - `Smiler PC2 Station`
   - `Smiler PC2 Marmaliser`
   - `Smiler PC2 Final`

## Station and trains

1. Station length: approximately **24–28 m**.
2. Station height: about **6 m** above the slab.
3. Train: **4 cars**, 4 riders across if the Limitless train configuration permits.
4. Start testing with **1 train**, then move to **3**, then **4**.
5. Use block brakes before lift 1, before the vertical lift, and on the final brake run.
6. Set dispatch timing so trains do not stack on the vertical lift.

## Track build order — Planet Coaster 2

### Section 1: Indoor heartline roll and lift 1

1. Dispatch straight out of the station.
2. Build a sweeping **180° left drop** from 6 m to 2 m.
3. Insert a **heartline/barrel roll** special piece, or build a manual inline twist.
4. Enclose this section in the station building or a dark tunnel.
5. Add block brakes.
6. Turn to the rear edge and build the inclined **chain lift** to 30 m.

### Section 2: First inversion cluster

1. Compact **180° right turn** at the top.
2. Downward **corkscrew** — inversion 2.
3. Drop into **dive loop** — inversion 3.
4. Immediate second **dive loop** — inversion 4.
5. Small trimmed **airtime hill**.
6. **Batwing** using reverse sidewinder + sidewinder, or the closest special-piece combination — inversions 5 and 6.
7. **Corkscrew** — inversion 7.
8. Mid-course **block brake**.

### Section 3: Vertical lift and second half

1. Turn into the **vertical chain lift** and climb to 30 m.
2. Compact **180° left turn**.
3. Downward **corkscrew** — inversion 8.
4. **Sea serpent** — inversions 9 and 10.
5. Trimmed **airtime/photo hill**.
6. **Cobra roll** — inversions 11 and 12.
7. **Double corkscrew** — inversions 13 and 14.
8. **180° left turn** into final brakes.
9. Return curve into the station.

## Planet Coaster 2 refinements

Planet Coaster 2 gives you better tools for making the recreation look right:

1. Use custom supports or support adjustments where track passes over paths and the Marmaliser.
2. Use darker support colours and pale track to match the real ride.
3. Build the station with large flat wall panels, narrow yellow window strips and a flat roof.
4. Use custom signs for:
   - `THE SMILER`
   - `JOIN US`
   - `HALFWAY`
   - `PROCESS COMPLETE`
   - `MINISTRY OF JOY`
5. Add queue TVs or sign panels if available in your scenery set.
6. Add mist/fog effects around the Marmaliser legs if performance allows.
7. Add white and yellow floodlighting for night mode.
8. Keep the entrance arch bright yellow so it reads instantly from across the park.

## Planet Coaster 2 testing targets

Aim for approximately:

- **Length:** 1,100–1,200 m
- **Height:** 29–31 m
- **Top speed:** 80–88 km/h
- **Inversions:** 14
- **Duration:** 2 min 30 s to 3 min
- **Maximum vertical G:** ideally below about 5 G
- **Nausea:** high is expected; The Smiler should not feel like a family coaster

If nausea is too extreme for guests to ride, reduce speed into the final double corkscrew with a gentle trim before the cobra roll rather than removing inversions.

---

# 5. Marmaliser build guide

The Marmaliser is the giant five-legged structure in the middle of the layout.

## Shape

1. Mark a central point in the middle of the plot.
2. Build five legs radiating outward like a spider.
3. Each leg should rise diagonally toward a central hub about **18–22 m** above the slab.
4. Keep legs outside the track clearance envelope.
5. Add a circular or hexagonal hub at the top.
6. Add yellow rings, lights or panels around the hub.
7. Hang signs or themed devices beneath selected legs.

## Five legs

Label them:

1. The Inoculator
2. The Tickler
3. The Flasher
4. The Giggler
5. The Hypnotiser

You do not need working effects. The silhouette matters most: five dark legs, central hub, yellow details, and track weaving underneath.

---

# 6. Entrance, queue and station theming

## Entrance

- Bright yellow rectangular arch
- Large black-and-white smiling face
- `THE SMILER` sign above or beside the arch
- Black fences guiding guests into switchbacks
- Warning-style signs with yellow/black striping

## Queue

- Outdoor switchbacks beside the track
- Views under the batwing and cobra roll
- Indoor section with grey walls, yellow light strips and Ministry of Joy signs
- Baggage shelves near the station if you want detail

## Station

- Grey industrial building
- Flat roof
- Yellow-framed windows
- Dark dispatch tunnel
- Indoor heartline roll immediately after dispatch
- Exit path separated from the queue

---

# 7. Troubleshooting

## Train stalls before an inversion

- Raise the previous element exit by 1–2 m.
- Reduce trim braking.
- Shorten the distance between elements.
- Smooth the transition; a kink can steal speed.

## G-forces are too high

- Make dive loops and the cobra roll slightly larger.
- Raise the low point of the element.
- Add a gentle trim before the element.
- Avoid entering corkscrews too fast.

## Track will not connect cleanly

- Delete the last two or three pieces.
- Rebuild with shorter pieces.
- Change the approach angle earlier rather than forcing the final piece.
- Use autocomplete only for a short, nearly aligned gap.

## Trains stack up

- Check block brake placement.
- Increase dispatch interval.
- Reduce to three trains.
- Make sure the mid-course brake and final brake are separate block sections.

## Layout looks too spread out

- Move the batwing, sea serpent and cobra roll closer to the Marmaliser.
- Overlap elements visually at different heights.
- Keep the station, lifts and final brakes on the plot edges and let the inversions occupy the centre.

## Layout looks too tall

- Cap both lifts at 30 m.
- The real ride is dense and tangled rather than towering.
- Lower the station building roof if it hides the heartline roll.

---

# 8. Final checklist

Before calling it finished, check:

- [ ] Correct coaster type selected
- [ ] Station raised and enclosed
- [ ] Indoor heartline roll after dispatch
- [ ] First inclined chain lift
- [ ] Corkscrew
- [ ] Two dive loops
- [ ] Airtime hill
- [ ] Batwing
- [ ] Corkscrew
- [ ] Mid-course block brake
- [ ] Vertical lift
- [ ] Corkscrew
- [ ] Sea serpent
- [ ] Airtime/photo hill
- [ ] Cobra roll
- [ ] Double corkscrew
- [ ] Final brakes
- [ ] 14 inversions counted
- [ ] Four trains tested, or three if operations are smoother
- [ ] Yellow entrance arch built
- [ ] Marmaliser built with five legs
- [ ] Track silver-grey, supports black, trains yellow/black
- [ ] Queue and exit paths connected
- [ ] Night lighting checked
- [ ] Blueprint saved separately from the park

---

# 9. Recommended build order

For both games, build in this order:

1. Concrete slab and plot markers
2. Station
3. First lift and vertical lift positions
4. Track in ride order
5. Test with one train
6. Smooth and fix stalls/G-forces
7. Block brakes and multi-train testing
8. Station building
9. Entrance arch and queue
10. Marmaliser
11. Signs, lights and small scenery
12. Final test and blueprint save

That order prevents the most common recreation problem: building beautiful scenery first and then discovering the track no longer fits.
