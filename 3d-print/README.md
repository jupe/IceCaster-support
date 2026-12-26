# 3D-printed phone gantry for a table hockey table

<img src="images/photo-gantry.jpg" alt="The printed gantry on a table hockey table: two A-frames of broom handles on the long-side rails, joined by a printed beam with the phone in its clamp" width="560">

A snap-together gantry that holds your phone **70 cm above the middle of the rink, camera
straight down**: the view IceCaster needs to track the puck and players. It clamps onto
the two long-side rails of the table. Every part is printed except the broom handles: no metal screws
and no glue. The only tool you need is a saw for the broom handles, and the gantry comes off by hand.

- Two A-frames, one on each long side. Their legs are **cut broom handles** (Ø23 mm) or **printed tubes**.
- A printed beam joins the A-frames, with a **screw clamp for the phone** in the middle.
- Fits phones **130–175 mm long and 60–86 mm wide**. The jaws grip the lower half of the phone's
  long sides, so the side buttons stay free.
- The whole gantry stands on the table, so the picture stays still relative to the rink even when
  the table is knocked during play.

> **Status: December 2026, clamp v8.** The gantry with broom-handle legs has been printed and is in use
> on a **Stiga** table (the photos on this page). The printed legs (option B) have not been tested on
> a table yet. See [Will it fit my table?](#will-it-fit-my-table) before you print everything.
> Feedback and photos are welcome in an [issue](https://github.com/jupe/IceCaster-support/issues).

| From above | The phone in the clamp |
|---|---|
| <img src="images/photo-from-above.jpg" alt="The gantry from straight above: the beam crosses the rink and the phone lies along the table" width="420"> | <img src="images/photo-phone.jpg" alt="The phone in the clamp during a match, with IceCaster showing the rink" width="220"> |

The background and the league logos have been edited out of the photos.

| With broom handles | With printed legs |
|---|---|
| <img src="images/gantry-broom-handles.png" alt="Gantry with wooden broom-handle legs" width="380"> | <img src="images/gantry-printed-legs.png" alt="Gantry with printed octagonal legs" width="380"> |

## What you need

### Printed parts (one set)

<img src="images/parts.png" alt="The printed parts: two rail clamps, an apex, the beam, the phone clamp's bar, jaw, end block, screw, nut and wedges, a pin and the drill jig" width="640">

| File | Qty | What it is |
|---|---|---|
| [`icecaster-gantry-base_l.stl`](stl/icecaster-gantry-base_l.stl) | 2 | Rail clamp for the **short** legs (579 mm) |
| [`icecaster-gantry-base_r.stl`](stl/icecaster-gantry-base_r.stl) | 2 | Rail clamp for the **long** legs (603 mm), the mirror image of `base_l` |
| [`icecaster-gantry-apex.stl`](stl/icecaster-gantry-apex.stl) | 2 | Top of each A-frame: two leg sockets and a tenon for the beam |
| [`icecaster-gantry-center.stl`](stl/icecaster-gantry-center.stl) | 1 | The beam between the two apexes (236 mm) |
| [`icecaster-gantry-bar.stl`](stl/icecaster-gantry-bar.stl) | 1 | Phone clamp bar with the fixed jaw, snaps onto the beam |
| [`icecaster-gantry-jaw.stl`](stl/icecaster-gantry-jaw.stl) | 1 | Sliding jaw, pushed by the screw |
| [`icecaster-gantry-endblock.stl`](stl/icecaster-gantry-endblock.stl) | 1 | End block: holds the nut at the end of the bar |
| [`icecaster-gantry-screw.stl`](stl/icecaster-gantry-screw.stl) | 1 | Hand screw with a knob (Ø16 × 4 mm thread) |
| [`icecaster-gantry-nut.stl`](stl/icecaster-gantry-nut.stl) | 1 | Nut for the screw |
| [`icecaster-gantry-wedge.stl`](stl/icecaster-gantry-wedge.stl) | 2 | Wedge: locks the clamp bar to the beam without play |
| [`icecaster-gantry-pin.stl`](stl/icecaster-gantry-pin.stl) | 11 | Snap pin: 8 for the leg ends, 2 for the beam, 1 for the end block |

Only if you want to pin the broom handles (a tool, print once):

| File | Qty | What it is |
|---|---|---|
| [`icecaster-gantry-jig.stl`](stl/icecaster-gantry-jig.stl) | 2 | Drill jig for the pin holes in the broom handles |

Only if you print the legs instead (see [Option B](#option-b-printed-legs)):

| File | Qty | What it is |
|---|---|---|
| [`icecaster-gantry-rod_end.stl`](stl/icecaster-gantry-rod_end.stl) | 8 | Leg end piece (225 mm). The same piece goes at both ends of every leg |
| [`icecaster-gantry-rod_mid_s.stl`](stl/icecaster-gantry-rod_mid_s.stl) | 2 | Middle piece for the short legs (208.5 mm) |
| [`icecaster-gantry-rod_mid_f.stl`](stl/icecaster-gantry-rod_mid_f.stl) | 2 | Middle piece for the long legs (233.4 mm) |

### Legs: pick one

| | Option A: broom handles | Option B: printed legs |
|---|---|---|
| You need | **2 spruce broom handles, Ø23 × 1400 mm** (the standard size in hardware stores, about 2.50 € each) | 12 more printed pieces |
| Tools | Saw; a drill with a **Ø6 mm** bit only if you pin the legs | None |
| Extra print | None (2 drill jigs if you pin the legs: 1 h 10 min, 46 g) | 14 h 32 min, 524 g (about 6.30 €) |
| Cost | About 5 € of wood | About 6.30 € of PLA, no woodwork |

## Printing

The STL files are already in **print orientation**: place them on the bed as they are, without
rotating them. The ready-made 3MF projects below contain the parts already laid out on a
250 × 210 mm bed. **They do not contain print settings:** set the ones in the table below yourself.

| Project | Contents | Time | Filament |
|---|---|---|---|
| [`icecaster-gantry-plate-1.3mf`](3mf/icecaster-gantry-plate-1.3mf) | 2 × apex, endblock, nut, 2 × wedge, 4 × pin | 4 h 58 min | 190 g |
| [`icecaster-gantry-plate-2.3mf`](3mf/icecaster-gantry-plate-2.3mf) | center, bar, jaw, screw, 2 × base_l, base_r, 6 × pin | 6 h 46 min | 217 g |
| [`icecaster-gantry-plate-3.3mf`](3mf/icecaster-gantry-plate-3.3mf) | base_r, pin | 1 h 1 min | 28 g |
| **Set total** | | **12 h 45 min** | **435 g (about 5.20 € of PLA)** |
| [`icecaster-gantry-drill-jigs.3mf`](3mf/icecaster-gantry-drill-jigs.3mf) | 2 × jig (option A, only to pin the legs) | 1 h 10 min | 46 g |
| [`icecaster-gantry-printed-legs-1.3mf`](3mf/icecaster-gantry-printed-legs-1.3mf) | 2 × rod_mid_s, 2 × rod_mid_f (option B) | 5 h 15 min | 185 g |
| [`icecaster-gantry-printed-legs-2.3mf`](3mf/icecaster-gantry-printed-legs-2.3mf) | 6 × rod_end (option B) | 6 h 58 min | 254 g |
| [`icecaster-gantry-printed-legs-3.3mf`](3mf/icecaster-gantry-printed-legs-3.3mf) | 2 × rod_end (option B) | 2 h 19 min | 85 g |

Times and weights are from PrusaSlicer for an Original Prusa MK4S.

**Settings** (for a 0.4 mm nozzle; made for the Original Prusa MK4S, use the same ones on other printers):

| Setting | Value | Why |
|---|---|---|
| Material | **PLA** (PETG also works) | Stiff, so the joints flex less |
| Layer height | **0.25 mm** (on the MK4S: the 0.20 mm SPEED profile with the layer height changed) | Faster, still fine enough for the thread |
| Perimeters | **3** | The thin walls (sockets, clamps, snap arms) print solid anyway |
| Infill | **15 %** | Infill only fills the big blocks (apex, beam) |
| Supports | **On, from the build plate only**, overhang threshold 35° | Needed only under the rail clamps' leg sockets; every other part prints without supports |
| Brim | None | |

The longest part (the beam) is 236 mm, so the bed must be at least about 240 mm long.

## Option A: preparing the broom handles

1. **Cut** each broom handle into **one 579 mm and one 603 mm** piece. You get 2 short and 2 long
   legs. The lengths are also engraved on each apex, next to the socket each leg goes into
   (`579` / `603`, `Ø23`), so the cut list travels with the gantry.
2. **Try the legs in their sockets.** In the first build they sat tightly without pins, and then there
   is nothing to drill. If yours are loose, or you want to be sure the gantry stays together when it
   is lifted, **drill the pin holes** (Ø6 mm, 33 mm from each end) with the two printed jigs:
   1. Slide a jig onto each end of the leg until the end stops against the jig's floor.
   2. Lay both jigs on their flat side on the table, with scrap wood underneath.
   3. Drill through the guide hole of each jig **without turning the leg**. The two holes of a
      leg then come out parallel, as the sockets need.

## Option B: printed legs

<img src="images/printed-leg-pieces.png" alt="The printed leg pieces: a long end piece and the two middle pieces with dovetail keys and a spring arm" width="560">

Each leg is three pieces: **end + middle + end**. Use `rod_mid_s` for the short legs (the ones that
go into `base_l`) and `rod_mid_f` for the long legs (`base_r`).

1. Lay an end piece beside the middle piece, with its dovetail keys against the middle piece's slots.
2. **Push it sideways** into the slots. The keys are tapered, so the joint wedges tight.
3. Push until the spring arm's hook **clicks** over the end piece. The arm keeps pushing the joint
   into the wedge, so it has no play.
4. Do the same at the other end.

To take a leg apart, pull the tab at the tip of the spring arm about 2 mm outward and slide the end
piece back out.

The pin holes are already printed in the end pieces.

## Assembly

<img src="images/rail-clamp.png" alt="Close-up of a rail clamp on the table's side rail, with the leg locked into its socket by a black snap pin" width="480">

**Snap pins:** the beam ends, the end block and the leg ends (optional with broom handles that sit
tightly) are locked with the same printed pin. Push it in
through the hole until it **clicks**: its split tip opens out behind the far side. To take it out,
squeeze the two barbs at the tip together and push the pin back.

1. **Legs into the rail clamps.** Push a short leg into each `base_l` and a long leg into each
   `base_r`, line up the holes and lock each with a pin.
2. **Legs into the apexes.** Each apex takes one short and one long leg: the engraved lengths show
   which socket is which. Push the legs in and lock them with pins. You now have two A-frames.
3. **First A-frame onto the table.** Put the clamps over one long-side rail and press them down
   until they click: the top sits on the rail, the inner guide runs down the rink side and the hook
   snaps under the bottom edge of the rail's outer skirt. If your table has score counters on the
   rails, put the **short-leg (`base_l`) side next to the counter**: that foot is closer to the
   centre line, so the counter stays free.
4. **The beam.** Push one end of `center` onto the first apex's tenon (it goes about 35 mm into the
   pocket) and lock it with a pin from the top.
5. **Second A-frame.** Do the same on the opposite rail. The two rails are point-symmetric: the
   second A-frame is turned 180°, so its short-leg side is at the other end of the table. Guide its
   tenon into the beam's free end, clip its clamps onto the rail, and lock the tenon with a pin.
6. **Put the phone clamp together.** Slide `jaw` onto the free end of `bar`. Drop `nut` into the
   pocket of `endblock`, slide the end block onto the bar's end with the pocket towards the jaw, and
   lock it with a pin. Turn `screw` in from the outside until its tip sits in the cup in the jaw's back.
7. **Fasten it to the beam.** Push the two diamond-shaped pegs of the bar through two of the beam's
   diamond windows until they click, then push a `wedge` into the slit of each peg from behind the
   beam. The wedges take out the play. To take the clamp off, pull the wedges out by their flanges,
   squeeze the two halves of each peg together and pull.

<img src="images/phone-clamp-empty.png" alt="The beam with the phone clamp: the bar with its fixed jaw, the sliding jaw, and the screw in its end block" width="480">

### Putting the phone in

<img src="images/phone-clamp.png" alt="The phone lying on the clamp, screen up, gripped by its long sides" width="480">

1. Lay the phone **screen up** on the clamp (the camera looks down at the rink), with its long side
   along the table and its camera end over the beam: the top edge lies about 5 cm past the beam, so
   the lens ends up near the middle of the rink.
2. Push the phone's side against the fixed jaw.
3. Turn the knob until the moving jaw holds the phone. **Finger tight is enough**: the clamp is
   stepless, so it fits every width between 60 and 86 mm.
4. To release, unscrew the knob and slide the jaw back by hand. The screw only pushes.

Then start IceCaster and check the view: the whole rink should be in the picture.

### Taking it off the table

Pull each rail clamp's **finger tab** (below the hook, on the outside of the table) outward and lift
the clamp off the rail. Pull only as far as needed: PLA does not like being bent hard over and over.

## Will it fit my table?

The rail clamps are shaped for a **Stiga** table with these measurements:

- **480 mm** across the outer faces of the long-side rails
- Rail top **11 mm** wide, inner face **30 mm** above the ice
- Outer face drops **65 mm** to a step, where a **2.2 mm** skirt steps **4.8 mm** outward and runs
  **13 mm** down

Measure your table before printing everything. Print one `base_l` first (about 1 h, 28 g) and try it
on the rail. If your table is different, open an
[issue](https://github.com/jupe/IceCaster-support/issues) with your rail measurements and a
photo of the rail profile.

## No 3D printer?

<img src="../docs/images/setup-hero.jpg" alt="Illustration: a wooden stand holding a phone above a table hockey table" width="300">

*An illustration of a wooden stand, not a building plan.* Any stand you build yourself works if it

- holds the phone still, flat and screen up, about 70 cm above the middle of the rink,
- keeps the whole rink in the camera's picture, with nothing between the camera and the ice, and
- does not sway when the table is knocked.

## License

[![CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

The files in this folder (STL files, 3MF projects, images and these instructions) are
licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): you may print,
share and modify them for **non-commercial** use, with credit to this repository. See
[LICENSE](LICENSE). The IceCaster app, its name and its logo are not covered by this license.
