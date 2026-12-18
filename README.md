# Room Designer

A single-file room planner: draw a room to real millimetre dimensions, place walls,
angled corners, doors, windows, kitchen units, furniture and appliances, then export
a scaled PDF, a PNG or a reusable `.room.json` file.

Everything lives in [index.html](index.html) — no build step, no dependencies, no
network access. Open the file in a browser and it works, including from a USB stick
or GitHub Pages.

## Running it

Double-click `index.html`. There is nothing to install and nothing to serve — it runs
straight from `file://`. A hosted copy is at
<https://paulsgamedevhub.github.io/room-designer/>.

## What it does

**Room** — set the inside width, depth and ceiling height in mm. Outer walls are drawn
100mm thick. Changing the room size keeps everything already placed and pulls anything
now outside back in.

**Wall pieces** snap to the room walls and to each other's faces. The first snap also
picks the orientation; after that the piece keeps its orientation but can move to any
wall. Click any dimension label to type an exact value — gaps perpendicular to the
wall resize the piece, gaps along the wall slide it.

**Angled corners** are right-angled triangles with a rotatable anchor. Dimensions show
the gap from each leg tip to the next surface beyond it. They are solid: wall pieces
stop flush against a splay rather than sliding through it, and gap dimensions measure
to the splay.

**Everything clips to every wall.** Doors, windows, kitchen units, furniture and wall
pieces all snap to the room walls, to the faces of other wall pieces, and to angled
faces — 15 combinations, asserted as a single test. On an angled wall an item turns
to lie flush along it, slides along it, clamps at each end, and is dimensioned along
that wall. Angled walls appear in the elevation selector too, so you can see what is
against them at true heights.

To get an item off an angled wall, rotate it (units and furniture) or drag it away.

**Doors and windows** spawn floating in the middle of the room and snap when dragged to
a wall — including to the hypotenuse of an angled corner. Doors draw a leaf and a
quarter-circle swing arc; windows draw a reveal. Sizes, sill height and swing side are
set in the sidebar.

A window always sits on the **inside** face of its wall. A door does too by default, but
keeps a **Flip opening side** button, because a door genuinely swings into the room or
out of it; a window has no outside to sit on, so it has no button. The whole of a
window's reveal is clickable, not just the strip over the wall line.

**Kitchen units** — base, wall, tall and island, with real carcass and door depths.
Wall units are drawn dashed to show they are overhead.

Units only get in each other's way when they occupy the same **heights**. A wall unit
hangs at 1500 and a base unit stands at 0, so in plan they share the same stretch of
wall on purpose — the base unit goes underneath. A tall unit runs the full height and
blocks both.

**Sloped ceilings** — angled boxing hanging under the ceiling: a wedge with a level
top and a sloping underside. The room's ceiling height is never altered; the boxing
is added beneath it. Starts as a 1m square patch falling 300mm with its top flush
to the ceiling, snaps its nearest edge to any wall, and rotates in 90° steps taking
its footprint with it.

It is described the way it is built: a **drop from the ceiling** for where the top
sits (0 means flush), and a **fall** for how far it comes down over its length.

What it is really for is headroom. In plan the zone is shaded, darkest at the low
end, with an arrow up the slope and a dashed line where the underside passes 2000mm.
In Elevation the ceiling stays where it is and the boxing is drawn as a hatched
wedge below it, with the lowest clear height called out. Anything taller than the
clear height above it — a 2100mm tall unit under 1400mm of clearance — is outlined
in red and labelled with the overshoot. In plan, a selected slope is dimensioned both ways: its size, and the gap to each of the
four walls. Click any gap and type it to move it. So the zone is sized and placed in
plan, then checked and adjusted in Elevation.

Both heights can be set by clicking them in
Elevation as well as in the sidebar, and a chain under the elevation gives its
**position along that wall** — the gap to one end, the run, the gap to the other.
Click either gap and type it to slide the slope along the wall; the size and the
heights stay as they are. The two far walls are mirrored, so each reads from its own
left-hand end. The schedule reports the area under boxing, the
lowest clear height, and how much floor keeps full headroom.

**Flooring** — lay a plank floor and find out how much to buy. Type the plank size
(1220 × 190 for a typical laminate) and how many planks come in a box, and the
schedule reports the planks used, the offcut, the waste allowance and the number of
boxes to order.

The count is a **simulated lay, not an area sum**. Planks run in rows; each row is
laid end to end and cut at both ends, and the offcut from one row starts the next
whenever it is longer than the shortest usable piece (300mm by default). That is what
a fitter actually does, and it is why the direction and the starting point change the
total — the same room can want two or three planks more or fewer depending on how it
is set out.

**Offcuts come in two kinds and they are not interchangeable.** Cut a plank and one end
is sawn while the other is still the factory tongue, and it cannot be turned end for end
to swap them — that would put the long edge's tongue on the wrong side. So a sawn end
can only ever face a wall or an obstacle, never another plank; two sawn ends will not
join at all.

```
end stock     factory | ---- | sawn      can only finish a run
start stock      sawn | ---- | factory   can only begin a run
```

Cutting the last piece of a run leaves a start stock, which is exactly why *start the
next row with the offcut* is the standard way to lay a floor. Cutting the first piece of
a run leaves the other kind, good only for finishing one. Trimming either kind down
again leaves a piece sawn at both ends, which is scrap. All of this is modelled, because
which offcuts are available is what decides where each row can start.

### How the rows are staggered

Two things have to be avoided, and they pull against each other.

**Joints too close together.** End joints in touching rows are kept at least **300mm**
apart, which is the rule every laminate manufacturer asks for. And a joint must not
land back on one **two rows up** — that draws an H across the floor with the middle row
as its bar. Both are enforced on the lay itself rather than left to the stagger pattern
to get right: letting the offcut decide is what makes a floor look natural, but on some
room sizes it drops a joint straight onto the one below.

**Rows marching in step.** A strict half or third plank breaks no rule and still steps
the same amount every row, running a staircase of joints diagonally across the floor.
It reads as obviously machine-laid. Rules alone cannot prevent this, because a rule
satisfied the same way every time *is* a repeating pattern — so the rules decide what is
allowed and a fixed pseudo-random pick decides where in the allowed range each row goes.
Seeded on the row number, so a floor is the same floor every time it is drawn.

The three stagger settings are therefore a **preference for where a row would like to
start**, not a promise about the geometry; the rules always have the final say. The
schedule reports the closest joint in touching rows and two rows up, so both can be
checked rather than taken on trust, and both minimums are editable.

The 300mm between touching rows is published; the 300mm two rows up is not —
manufacturers say to avoid H-joints without giving a number. That one was measured
rather than guessed: swept from 0 to 310mm across six rooms and all three stagger
settings, it leaves the fewest rows marching in step (19% at worst, against 33% at 200mm
and 40% at 150mm) for the same plank count. Asking for more than the lattice can deliver
eases the rule rather than abandoning it, because dropping it brings back the very
H-joints it exists to prevent.

Joints sit on a lattice one plank long, so they can never be more than **half a plank**
apart in touching rows, nor more than **a third** across three rows at once — a 300mm
rule needs planks of at least 600mm. Ask for more than the plank can give and it says
so, and lays to the best it can manage rather than pretending.

Laying properly is not quite free. A room that divides exactly, like 4000 × 2000 in
1000 × 500 planks, could be laid in exactly 16 planks with no waste at all — by putting
every joint on the one below and the one two above. Done correctly it takes 17.

**The first and last row widths are both shown**, because ripping the first row is what
decides the last, and you want both numbers before the saw comes out. They appear as
dimensions on the plan whenever the floor is selected — click either one and type it, and
the other follows — and as a pair of fields in the panel, alongside which wall each is
against. **Even up first and last row** splits the leftover between the two ends, which
is the usual set-out and often costs nothing: an 80mm last row becomes 135mm at both
ends.

**Thin cuts at a wall are flagged**, not forbidden. Anything under 60mm is too little to
hold the locking profile, easy to snap, and it shows — but it cannot always be avoided,
so those pieces are tinted red on the plan and in the PDF and counted in the schedule.
Both kinds count: a short piece at the end of a row, and a whole first or last row
ripped down thin. The threshold is editable, and setting it to 0 turns the warning off.

**Find the best pattern** clears those before it saves planks, because that is what
setting out a floor is for. Measured over eight rooms, every one has a layout with no
thin cuts at all and reaching it costs at most two planks. It tries 144 layouts — both directions, three stagger patterns,
six joint positions along a row and four places to split the rows. Splitting the rows
matters as much as the joints: a 40mm sliver row against a wall is both a thin cut and a
full row of planks ripped down to make it.

The pattern is drawn on the floor and **can be dragged**. Grab the round grip on the
first plank and slide it, or press `R` to turn the planks the other way; a whole
plank's shift returns it to where it was, so the numbers stay readable.

It is **cut around** walls, wall stubs, angled splays, floor-standing kitchen units
and boxing that reaches the floor. Wall units are overhead so the floor runs under
them, and loose furniture is not fitted so it is ignored. One button switches to
running under the units instead. The area reported is measured as laid — a plank
running into a splay counts whole, because you buy it and then cut it.

**Boxing** — a run of casing hiding a beam, a soil stack or pipework. One click adds
a 1000 × 100mm piece the size of a wall stub, full height from floor to ceiling.
Length, depth, height and height off the floor are all typed in, so the same tool
covers a beam boxed along the ceiling (height 200, off the floor 2200) and pipes boxed
up a corner (full height). It snaps to walls like anything else, and is drawn hatched
inside a solid outline so it reads as built rather than placed.

It **turns like a wall piece, not like a unit**: it keeps the wall it is against and
pivots about the edge that touches it, so a length running along a wall becomes a stub
running out from it, and two turns put it back exactly where it started. Once turned it
keeps that orientation, so sliding it along the wall cannot untwist it.

Kitchen units deliberately **ignore** boxing: a unit may sit inside it and gap
dimensions measure straight past it, because the point is to show the carpenter where
a carcass has to be scribed or cut. The schedule lists each piece of boxing and, under
it, every unit that clashes with how far into it each one runs.

**Radiators** — Type 11 single panel, Type 21 single plus, Type 22 double panel and
towel rails. Panel depth follows the type (60 / 80 / 100mm), which matters in plan
because a double panel stands noticeably further into the room. Standard lengths from
400 to 2000mm against heights of 300 / 450 / 600 / 700mm, or any size typed by hand.
They sit 150mm off the floor, snap to any wall, join runs, and appear at true height
in Elevation.

The schedule lists them by type and size and totals the room's output in watts. Those
figures are approximate, at ΔT50, scaled from a per-metre rate — a guide for sizing,
not a substitute for the manufacturer's data.

**Sockets and switches** — double socket, single socket, light switch, fused switch
and cooker point. Each has a default height measured from the finished floor to the
centre of the plate: 1100mm for sockets, the fused switch and the cooker point,
1300mm for a light switch. Type a different height before adding, or change it
afterwards. They snap to any wall including angled ones, show their code (2G, 1G,
SW, FCU, CCU) in plan, and appear at their true height in Elevation with a dashed
centre line — which is the view that matters when setting them out. The schedule
groups them by type and height, so the same socket at two heights lists separately.

### Pinning and locking

Click any dimension on the plan and type a figure, and two things happen.

**A typed distance pins that edge.** Put a door 2000 from the left and the left edge is
fixed there: widen it from 900 to 1200 and only the right edge moves. Pin it from the
right instead and the right edge is the one that holds. **The last side typed wins** —
type 2000 from the left, then 2000 from the right, and the object keeps its size and
slides, with the right now the fixed edge.

**Any typed figure locks the object.** A locked object stops answering the mouse and
moves only when another figure is typed; before you have typed anything it drags as
usual. The padlock in the sidebar reads *Locked to a typed edge* when there is a pin,
and unlocking clears the pin so it is free again. Turning an object clears the pin too,
since a quarter turn swaps which way its width and depth run.

Typed positions and sizes **stop at the nearest wall or object** rather than overlapping,
and say so: *Size limited to 1750mm*, *Stopped at the nearest wall or object*. The limit
is measured from the pinned edge, so a unit pinned flush to a wall can grow the whole way
to its neighbour.

It applies to wall pieces, doors, windows, kitchen units, furniture, radiators and
boxing. Angled corners and sloped ceilings lock but are not pinned — a corner is set out
from its anchor and a slope from its own run and fall, so there is no edge to hold.
Drawn walls and room labels are left out of it entirely. A gap typed *across* a wall
piece that is snapped to a wall still resizes it against that wall, as it always has;
that only locks it. Pins and locks are saved in the `.room.json` file and survive undo.

**Runs.** Two items on the same wall never overlap: drag one into another and it is
pushed out to touch. Bring one within 150mm of a neighbour and it clicks flush, so a
run adds up exactly — three units of 600, 600 and 500 measure 1700mm with no slivers
between them. The same applies to a wall stub, an opening reveal or an angled splay,
because they are the same obstacle edges the gap dimensions use. Furniture joins runs
as well, so a chest of drawers butts up against a base unit.

**Furniture and appliances** — around 45 items across living, dining, bedroom, kitchen
appliance, bathroom and storage categories, each with realistic sizes. Items that
normally sit against a wall snap to one; free-standing items do not. Any item can be
resized, rotated and given its own height off the floor.

**Elevation view** shows one wall face-on at the real ceiling height, with everything
against it drawn at its true height — window sills and heads, door heights, worktop
lines, plinths and overhead units. The two far walls are mirrored, because you are
standing inside the room looking at them.

**Schedule** computes floor area, perimeter, gross and net wall area, internal wall run,
worktop run, unit counts by type and width, a furniture list, and the flooring order.
Enter optional rates to get an indicative cost.

**Exports**
- **PDF** — a real vector PDF at 1:20, 1:50, 1:100 or 1:200, on A4 or A3 landscape
  chosen automatically, with a title block and full dimension chains. Falls back to
  fitting the page and reports the actual scale if the requested one will not fit.
  A second page carries the schedule.
- **PNG** — the current view at 2× resolution, rendered by the same code that draws the
  screen, so it cannot disagree with what you see.
- **GLB** / **GLTF** — the room shell as 3D geometry, for ArtiCAD. See below.
- **`.room.json`** — the full model. Files saved by earlier versions still load.

### GLB and GLTF export for ArtiCAD

Measure a room on site, then hand the shell to ArtiCAD instead of keying it in again.
The **GLB** button writes a binary glTF of the room itself — walls, angled corners,
returns, drawn walls, the floor and ceiling, and the openings cut through them.
Nothing from a catalogue goes out: no kitchen units, no furniture, no fittings.

Two buttons, one format. **GLB** is the binary container: the document and the mesh
data packed into a single file. **GLTF** is the same document as plain text with the
mesh data embedded in it as base64 — still one file, about a third larger, and
openable in a text editor. Nothing is written alongside either one, so there is no
`.bin` to lose. The tests assert the two carry byte-identical geometry.

The file is written to match the glTF ArtiCAD exports, because that is the only
documentation of the format there is — their own output was read byte for byte and
the conventions copied:

| | |
| --- | --- |
| Units | metres, so a 2960mm wall is `2.96` |
| Axes | Y up; plan *x* stays *x*, plan *y* becomes *z* |
| Origin | the inside face of the top-left corner, floor at `y = 0` |
| Transforms | none — every mesh is baked into world space |
| Shading | flat, `doubleSided`, one material per context |

What makes it more than a mesh dump is `extras.context` on every node. ArtiCAD tags
its own nodes that way, and this export reuses the same vocabulary rather than
inventing names: `wall`, `floor`, `ceiling`, `window_frame`, `window_glass`,
`skirting`, `coving`. Walls are split around every opening exactly as ArtiCAD splits
them — a jamb each side of a door, a spandrel under a window, a head over it — so an
importer sees openings rather than holes.

Doors come out as the opening only, with no leaf, so ArtiCAD can hang its own.
Windows get a frame and a pane, which is what makes an opening read as a window
rather than as a doorway.

The **trim** box next to the button adds 100mm skirting and 75mm coving. It is off by
default, since neither is a measurement. Skirting stops either side of a doorway and
runs on under a window sill.

Whether ArtiCAD accepts the file is a separate question from whether the file is
correct — the geometry is verified against the room model by the test suite, but the
import itself has to be tried.

**Autosave** — the current room is written to `localStorage` so closing the tab does
not lose it. On opening, if there was anything there, it is restored and a prompt
asks whether to keep it or start empty, listing what it found and when it last
changed. Starting empty keeps the room size, clears the contents, and overwrites the
stored session so it cannot reappear. Escape keeps the work.

Storage is per address, so the hosted copy and a local `file://` copy remember
separate sessions. Use Save for anything you want to keep properly — autosave is a
safety net, not a filing system.

### Angled corners

The angled face is dimensioned on the plan whether or not the corner is selected,
and clicking that figure lets you type a new one — both legs scale together, so the
splay keeps the angle it was set out at and only its size changes. It stops when the
first leg reaches a room wall and says so.

The walls either side report what is left of them. A 500mm splay in a 3000mm wall
leaves 2500mm, and that is the figure shown, on screen and on the printed plan.

## Keyboard

| Key | Action |
| --- | --- |
| `Del` / `Backspace` | delete selection |
| `Esc` | cancel dimension edit, then deselect |
| arrows | nudge 10mm (`Shift` 100mm) |
| `R` | rotate selection |
| `Ctrl`+`Z` / `Ctrl`+`Y` | undo / redo |
| `Ctrl`+`S` | save |
| `F` | fit view |
| `P` / `E` | plan / elevation |
| `+` / `-` or wheel | zoom (wheel zooms to the cursor) |
| middle-drag or `Space`-drag | pan |

## Optional features

Near the top of the script in `index.html`:

```js
const FEATURES = {
  drawWall: false,
};
```

Change a value to `true` to switch that feature on. Nothing else needs editing.

- **`drawWall`** — a "Draw wall" toolbar button. Click two points and a 100mm-thick
  wall is placed at that angle on the second click; length and thickness are then
  editable in the sidebar. Complete and covered by tests, but switched off because
  "Add wall" and "Angled corner" cover the usual cases. Nothing snaps to a drawn
  wall, which is the reason it is not the default way to add one.

## Build stamp

The bottom-right corner shows which build you are looking at, e.g.
`v16 · 2026-08-06 17:35`. Compare it with the stamp quoted when a change was
deployed — if it is older, you are on a cached copy and need a hard refresh
(Ctrl+F5). Before committing, refresh the stamp:

```bash
node tools/stamp.js
```

It rewrites the `BUILD` line in `index.html` and prints the new value. A test
fails if the stamp is ever left at its placeholder.

## Tests

```bash
node test/run.js
```

Three stages, no dependencies:

- **`wiring.js`** — checks every id the script looks up exists in the markup, and that
  every name used by an inline `onclick` is reachable from global scope. That second
  check exists because `const fn = () => …` at script top level is *not* visible to
  inline handlers, which is a silent "button does nothing" bug.
- **`smoke.js`** — shims a DOM, boots the app, then drives the model: snapping, undo and
  redo, rotation, the schedule maths, elevation for all four walls, save round-trips,
  loading a v15 file, autosave, and PDF generation. Includes byte-level validation of
  the PDF (xref offsets, stream lengths, balanced `q`/`Q` and `BT`/`ET`, string escaping).

  A test signals failure with `fail('why')`. Returning a bare string is a *pass* with a
  note. This distinction matters: the harness originally treated any non-`false` return
  as a pass, so several tests that returned a description of what had gone wrong were
  reported green. If you add a test, every negative branch must go through `fail()`.

  The GLB tests parse the `.glb` back out of its own `ArrayBuffer` — chunk alignment,
  accessor counts against the bytes actually written, indices against their vertex
  lists, and the wall coordinates against the room model — rather than inspecting the
  parts list, so a bug in the binary writer cannot hide behind a correct-looking
  intermediate. `out.glb` is left behind for pointing a glTF viewer at, the same way
  `out.pdf` is.
- **`pdfcheck.js`** — parses the generated PDF's content streams and confirms every
  coordinate lands inside the page box.

## Layout

```
index.html      the whole application
backup/         v15_16_3 exactly as downloaded, plus a sample room file
test/           test suite (run.js is the entry point)
```

## History

Grew out of roughly 130 iterations named `room_designer_v12` … `v15_16_4` in the
Downloads folder. `backup/room_designer_v15_16_3.original.html` is that last version
kept byte-for-byte.

Fixed on the way to this version:

- PNG and PDF export placed every door on the right-hand wall. The export renderer only
  understood the pre-`snapAxis` opening format and read `o.wall`, which the current snap
  code sets to `null`. Kitchen units were not exported at all. Both exports now go
  through the same geometry helpers as the screen.
- Undo was off by one: the drag handler snapshotted state *after* the move, so the first
  undo restored what you had just done. Snapshots are now taken before each change.
- A precedence bug in the wall dimension chain (`isVert && A || B`) made the second test
  ignore its guard, producing phantom split points.
- `gapDims` was defined twice, the first copy dead. `addCorner` had a duplicate `rx` key
  and a stray `cy`. `snapDoor` carried a dead `closestX` calculation.
- Adding a window ignored the size inputs that adding a door read.
- A saved file whose kitchen units lacked a `label` crashed the renderer; every field the
  renderer needs is now backfilled from the spec table on load.
- Mouse movement forced a full redraw on every event, and each redraw stroked ~130 grid
  lines individually. Frames are now batched to `requestAnimationFrame`, the grid is
  batched into two paths and dropped entirely when it would be sub-pixel, and the canvas
  is `devicePixelRatio`-aware instead of blurry.
- Angled corners were not solid. A triangle cannot be expressed as a snap edge and
  snapping only ever considered axis-aligned surfaces, so units, furniture and wall
  pieces slid straight through a splay — a 600mm base unit overlapped one by
  149,000mm². Snapping now evaluates candidate walls nearest-first and rejects any that
  would leave the item buried, which also fixed a dead spot where an item snapped to an
  internal wall piece's face, landed inside the splay, and could not escape because a
  wall-snapped item may only slide along its own wall.
- The view never recovered if the canvas container was first laid out at zero size
  (background tab, collapsed pane, un-laid-out iframe): the re-fit guard only triggered
  when `scale` was exactly `0`, which it never was, and `ResizeObserver` callbacks are
  part of the rendering steps so a non-rendered document never receives them.
