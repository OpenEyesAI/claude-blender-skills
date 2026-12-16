---
name: asset-brain-taste
description: Taste for 3D scenes built with Asset Brain - how real environment artists make cozy, lived-in rooms, interiors and small maps (lighting with motivated practicals and warm/cool contrast, camera height and lens, one focal point, clusters and breathing room, story props, real-size materials, grounding), distilled from references by real people (GDC talks, set-dressing breakdowns, interior photography, film lighting) into checkable numbers, a photorealism pass (real surfaces, soft shapes, sized lights, photo render settings) and three recipes (night gaming room, daylight cozy room, small outdoor cozy map). Use it before and while building any room, interior, diorama, level or small map that should look good, cozy, lived-in or "like a real photo", when the user asks for a scene with a mood, and whenever a render looks flat, empty, CG, cluttered or worse than expected. Skip it when the user asks for low poly or stylized work, sets their own design rules, or says not to use Asset Brain's skills.
---

# Asset Brain taste: cozy, lived-in scenes

Assets alone don't make a good scene. In a test, a room built from primitives with great lighting beat a room
full of real scanned props with flat lighting, a stretched wall texture and a floating lamp. What wins is what
environment artists do on purpose: **light with motivated sources, frame one focal point, dress in clusters that
tell one story, keep everything grounded and at real scale, and make every hand-made thing read as a real
object (section 5).** Asset Brain gives you real props and real materials; this skill is how to use them with
taste.

**When the user says otherwise, they win.** Low poly or stylized: keep the camera, light and story parts that
fit their style and drop the photorealism section. Their own design rules or style guide: theirs come first;
use this skill only where theirs is silent. "Don't use Asset Brain's skills": don't use this one.

Every rule below is a number you can check. Write the pass/fail list out before you call a scene done.

## Without the Asset Brain add-on

These rules work in any Blender an agent drives through a Blender MCP. The `ab.*` calls are shortcuts from the
Asset Brain add-on; when `import asset_brain_api` fails, do the same step by hand:

| Shortcut | By hand |
|---|---|
| `ab.place`, `ab.search`, `ab.scatter` | Your Blender MCP's asset tools (Poly Haven, Sketchfab) or the user's files; set each import's real size from `obj.dimensions` and rest its base on the surface below |
| `ab.apply_material`, `ab.set_sky` | A Poly Haven or ambientCG texture set and HDRI, mapped at real size (Box projection or a Mapping node in metres) |
| `ab.check_scene`, `ab.detail_audit`, `ab.drop_to_ground` | Check by script: ray-cast down from each object's lowest point to find floaters and sunk props; list hand-made meshes with no Bevel modifier, materials that are one flat colour, and point lights with zero radius |
| `ab.soften` | A Bevel modifier at the widths this skill gives, plus Shade Auto Smooth; soft things get a Subdivision Surface modifier |
| `ab.photoreal` | Cycles with denoising, AgX view transform, depth of field on the hero, and sized lights, as this skill says |
| `ab.render`, `ab.snapshot`, `ab.restore` | `bpy.ops.render.render(write_still=True)`; save a copy of the .blend before each round and reopen it to roll back |
| Credits | Write each asset's title, author, source and licence into a text block yourself |

## 0. Before you place anything

1. **Write the occupant brief** in one line, then 3-5 traits ("a streamer who stayed up late; plays retro games;
   keeps plants alive; messy but proud of the desk"). Each trait needs at least one visible object, or it doesn't
   exist (the Unpacking rule).
2. **Pick the recipe** (section 7) and the time of day. Every cue in the scene agrees with that time.
3. **Lock the camera first** (section 2), during blockout. Everything is dressed for that frame.
4. **Plan the surfaces**: which tops, shelves and walls get clusters, and which 1 in 3 stays nearly clear.
5. **Use the whole budget.** The first complete render is the start, not the end: do at least 2 critique-and-fix
   rounds after it (the asset-brain-gauntlet skill), then the detailing pass (asset-brain-detailing).

## 1. Lighting (the biggest lever)

- **Every light has a visible reason:** a lamp, a screen, a window, an LED strip, a fire. No anonymous fill
  lights floating in the room; a low world strength is the only unmotivated fill.
- **How many:** night room 6-9 sources (moon or window, 1-2 screens, 2-3 warm practicals, 1-2 coloured LED
  accents, PC or rim glow). Day room: sun + sky through the window + 0-2 dim practicals. Outdoor cozy spot: sun
  or moon + sky + 2-5 warm practicals (windows, lantern, fire, string lights).
- **Contrast (key:fill):** day 2:1-3:1, cozy night 4:1-8:1. Never flat 1:1, never pure black: the darkest big
  area stays above about 2% (sRGB ~15-20/255). A light room haze (volume scatter, density 0.002-0.01) shows beams
  and lifts the blacks.
- **Colour temperature** (Blackbody node or a matching colour): candle or fire 1800-2000 K, warm lamp 2200-2700 K,
  neutral ceiling 3000-3500 K, monitor 6500 K, golden-hour sun 3000-4000 K, midday sun 5000-5800 K, sky
  7000-10000 K. Moonlight is clearly blue (about RGB 0.55, 0.7, 1.0). One temperature dominates: at night the
  warm practicals win by area, about 65/35 warm to cool.
- **LED wall-wash** (what made the plain room win): a thin emissive strip or area light 3-10 cm off the wall
  behind the desk, monitor or headboard, aimed at the wall, fading over 0.4-1.0 m. The wall it hits must be
  mid-to-light (base colour value 0.35 or more): dark walls swallow coloured light.
- **Practical lamps:** the light sits inside the shade, the shade or bulb glows (emission), a pool of light shows
  on the surface below, and the lamp's base touches that surface. A library lamp's bulb is the part whose
  material is named "light" or "bulb": give that material emission and put the light at that part's
  `ab.bounds` centre. After turning an arm lamp, check its head hangs in free air, not inside a wall or shelf.
- **Screens:** emission at a level that reads 80-95% bright, not clipped, plus an optional faint screen-sized area
  light throwing cool light onto the keyboard and chair.
- **Windows:** by day the sun lands a visible patch on the floor, bed or desk, and a window-sized area light adds
  sky fill. At night a cool beam or area light comes through the window.
- **Exposure:** AgX (or Filmic), medium-high contrast; lamp shades just under clipping, the hero at mid-grey or
  brighter.

## 2. Camera and composition

- **Height:** room overview 1.2-1.6 m; intimate desk or bed shot 0.9-1.2 m. If the room reads flat or cluttered,
  raise the camera.
- **Lens (36 mm sensor):** overview 24-28 mm, tighter hero 35-50 mm, never below 18 mm.
- **Level verticals:** camera pitch 90 degrees (rotation X) within 2 degrees; frame up or down with lens shift Y,
  not by tilting.
- **Into a corner:** 25-45 degrees off the main wall, two walls and the floor in frame, ceiling under 15% of it.
- **One focal point** on a thirds line. It gets the brightest light and the most saturated colour; the accent
  colours cluster near it.
- **Three depth layers:** a partly cropped foreground object in the nearest quarter of the frame (bed corner,
  plant, shelf edge), the hero in the middle, a lit wall or window behind. The foreground takes at most a quarter
  of the frame, is lit enough to read (an unlit dark shape reads as a hole) and never hides the hero or its
  parts; the hero spans at least a third of the frame's width. Optional depth of field f/2.8-5.6
  focused on the hero.
- **Breathing room:** 25-40% of the frame stays calm (plain wall, floor, sky); clutter lives in 2-4 clusters.
- **Edges:** never cut an object by a sliver at the frame edge: show it or crop it decisively.
- Asset Brain: `ab.frame_camera(names, view="three_quarter")` is a starting point; then set height, lens, pitch
  and shift to the numbers above.

## 3. Set dressing and story

- **Layers:** shell, big furniture, medium (lamps, shelves, chair), small clutter, wall items, soft goods, wear.
- **Clusters:** each used surface gets 3-7 items (odd numbers), one tall, one medium, one low or flat, footprints
  slightly overlapping, turned 5-25 degrees off square. About 1 surface in 3 stays nearly clear.
- **No twins:** no two identical props side by side; vary scale 5-10%, turn and material.
- **Walls:** every visible wall gets at least one hung item (poster, frame, shelf, clock, panel), centred about
  1.45-1.6 m up, at least 15 cm from corners, touching the wall.
- **Floor:** a rug under the hero, plus 1-3 floor items (bag, laundry, box, bin, guitar).
- **Signs of use, at least 4:** a mug, an open book or a controller left out, a chair pulled out and turned 10-20
  degrees, a rumpled blanket, a snack wrapper, a jacket over a chair.
- **Cables:** every powered device shows a cable to an outlet or power strip. Outlets about 0.3 m up, switches
  1.1-1.2 m.
- **Density:** a 3 x 4 m bedroom seen at 24-28 mm shows about 60-150 distinct objects. Under 40 reads empty.
- **Three micro-stories** whose pieces connect (a stream setup with mic arm, LIVE sign and energy drink; a
  half-built model kit with its tools; laundry spilling from a basket), all at the same time of day.
- **Rough edges:** 2-4 imperfections (a crooked frame, a chipped mug, a stray sock, a scuff). Rooms that are too
  tidy read as a catalogue, not a home.

## 4. Grounding, scale and materials

- **Nothing floats:** every object rests on its support within 2 mm; hung things touch their wall or hang from a
  visible cord. `ab.drop_to_ground(names)` rests props on whatever is under them, and `ab.check_scene()` lists
  what floats. Things on walls (posters, shelves, screens) and pendants are not counted as floating.
- **Real sizes:** ceiling 2.4-2.7 m, door 2.0-2.1 x 0.8-0.9 m, window sill 0.8-1.0 m, desk 0.72-0.76 m high, chair
  seat 0.43-0.48 m, bed top 0.5-0.6 m, monitor centre 1.1-1.25 m, mug about 0.1 m, keyboard 0.44 x 0.13 m. Check
  each import with `ab.bounds(name)["size"]`; `ab.place(..., height=)` scales to a height, so fix a wrong
  width with `obj.scale`.
- **Scale cues:** keep at least 2 known-size objects (mug, keyboard, book, door) beside the hero.
- **Materials at real size:** `ab.apply_material` maps library materials at their real size, whatever the mesh's
  UVs. Apply scale to hand-made meshes first (`bpy.ops.object.transform_apply(scale=True)`) or the texture
  stretches with the object. Painted walls: no visible repeat, bump or normal only, no lumps; a wall's edge
  silhouette stays straight. Brick and stone may show more relief.
- **Roughness:** nothing at exactly 0 (except glass and mirrors) or 1; vary it 5-15%.
- **Bevels:** small props 0.5-1 mm, furniture 2-5 mm, trims 3-10 mm. No razor-sharp boxes near the hero.
- **Wear:** subtle edge wear or dust on hero furniture, 10-25% coverage.
- **Wall value:** base colour value 0.35-0.75. Very dark walls kill both the wall-wash and the coziness.

## 5. Photorealism: what makes it read as a photo

Judges spot CG in this order, so fix it in this order. Each step is done while building each prop, not as an
extra pass at the end, so it costs almost no time. **Photorealism never costs the camera, the lights or the
critique rounds:** a room with real textures but a muddy cast, a hidden hero or a grey window loses to a cleaner
room every time (a blind judge did exactly that).

**Real is not busy.** Real rooms are mostly calm surfaces: painted walls are smooth, with roughness variation and
no visible grain; cloth shows its weave only within a metre of the lens. Strong texture on big surfaces reads as
noise, not realism.

1. **Plain-colour hand-made props** (the surest tell): every hand-made prop gets a real surface, `ab.apply_material(
   names, "black plastic" | "fabric" | "leather" | "brushed metal" | "painted wood" | "linen" | "cotton fabric" |
   "carpet")`, which maps a library texture at real size (apply scale first). Screens, LEDs, glass and polished
   metal are exempt. `ab.detail_audit()` lists offenders as `flat_colour`. Walls and ceilings: smooth paint, so
   "painted plaster" with its normal map strength at 0.1-0.3, never stucco, rough concrete or peeling paint unless
   the story needs them. Check each cloth in a test render: if a duvet reads as wood grain or a curtain as
   ripples at room distance, swap it ("fabric" usually reads right) or lower its normal strength.
2. **Boxy shapes**: hard things get bevelled edges, soft things look soft, round things look round.
   `ab.soften(names)` bevels and smooths hard props (desk, monitor, PC, frames, cylinders);
   `ab.soften(names, soft=True)` rounds padding (cushions, mattress, duvet, pillows, a chair's seat, back and
   bolsters). The audit's `hard_edges` and `faceted` name what is still sharp or faceted.
3. **Machine order**: loose props turned 3-25 degrees and never centred on their support; cables sag; curtain
   folds uneven; a duvet drapes over the mattress edge. Perfect symmetry and straight lines read as CG.
4. **Razor light**: no light without a size. Bulbs 0.02-0.05 m radius, the sun a 1-3 degree disc, area lights the
   size of their fixture (`hard_lights` in the audit; `ab.photoreal()` fixes them).
5. **Impossible values**: base colour value 0.03-0.85 (black plastic 0.03-0.05, white paint 0.75-0.85, never 0 or
   1); roughness 0.2-0.9 on almost everything; metals metallic 1 with roughness 0.2-0.5; glass IOR 1.45-1.52 with
   roughness 0.02-0.08. Glossy surfaces (desk top, monitor bezel, glass) get a Noise Texture (scale 20-80) into
   Roughness, varying it by 0.05-0.1: smudges are how glass reads as glass.
6. **The window**: at night it is one of the darkest things in frame: deep blue sky in its upper part (blue, not
   black, or a judge sees no sky) with a few small, distant lights lower down, dimmer than the lit walls. Show it
   with a night HDRI as the world or a photo on a plane 1-3 m outside the glass; never model buildings or a big
   plane far outside (the checks count them as part of the room). A bright or warm window reads as day (a judge
   called a lit street "daytime"); a plain starfield blurs to grey dust and reads as a muddy wall. Moonlight: a
   sun or area light outside the glass, hidden from the camera, with the glass's shadow visibility off
   (`glass.visible_shadow = False`), or the glass blocks it; an area light inside the room shows as a white slab
   in haze.
7. **Night falls off**: warm practicals pool light on the desk and the bed, and between the pools the room drops
   into soft shadow; walls lit evenly read as day. A lamp's bulb may clip, the wall around it must not: its glow
   fades over 30-60 cm, and a wall patch that turns white means half the power. Fix a blue-grey cast by warming
   or adding one practical, never by raising exposure or adding fill. Shadow is not black: every wall the camera
   sees keeps visible texture (a room whose right half sank into muddy black lost a round), lifted by a dim
   practical or an LED wash on it.
8. **Render settings**: call `ab.photoreal(focus=[hero names])` before the final render: Cycles, denoising and
   bounces, AgX with a medium-high contrast look, depth of field on the hero (f/5.6 under 28 mm, f/4 at 28-50
   mm: the hero sharp, the foreground a little soft), sized bulbs. Keep haze at 0.003-0.006: thicker haze
   flattens contrast and reads as CG fog.

**Hand-built hero props** (gaming gear needs a Sketchfab key; build it like this when `needs_key` blocks it). Parent
each prop's parts to one empty named after it ("Gaming chair", "PC"): the scene checks then judge it as one thing,
not as dozens of floating or overlapping parts. Recolour a library material with `ab.apply_material(names,
"leather", color=(0.5, 0.04, 0.04))` and calm its relief with `bump=0.3`.
- **Gaming chair** (a boxy chair cost a winning room points; a plain black one read as an office chair; one
  filling half the frame lost too): it reads by its racing shape, so give it side wings on the back that taper
  toward the headrest, a neck and a lumbar pillow, and contrasting panels or piping (red, blue or white on black)
  in smooth leather, not a coarse fabric. It stands in the mid-ground beside the desk and takes at most a quarter
  of the frame. A 5-star base 0.65 m across on 5 casters
  (5 cm), a gas lift 5 cm thick; the seat 0.52 x 0.52 x 0.10 m with its top at 0.46-0.50 m; the back 0.55 m wide,
  0.80-0.90 m tall and 0.08 m thick, leaning back 10-15 degrees; side bolsters on the back standing 6-8 cm proud,
  a headrest pillow, two armrests. Seat, back, bolsters and pillow `soft=True`, then "leather" or "fabric"; base
  and arms "black plastic"; the lift "brushed metal". Turn it 10-25 degrees off the desk.
- **Monitor**: a 3 cm deep body with a 5-10 mm bezel; the screen a separate face 1 mm in front, emissive with a
  real picture (a game screenshot, a UI, a photo: `ab.download(uid)["photo"]` gives an HDRI as a picture) under a
  glossy clear layer (coat roughness 0.05-0.15) so it reflects the room; a stand in "brushed metal" or "black
  plastic"; screen centre 1.1-1.25 m up.
- **Keyboard**: a 0.44 x 0.13 x 0.03 m base tilted 3-6 degrees, keycaps 15 mm with 2-3 mm gaps (an Array
  modifier, one mesh), "black plastic"; mouse 12 x 6 x 4 cm, rounded with `soft=True`.
- **PC tower**: 0.45 x 0.21 x 0.47 m, standing fully on its support; a glass side panel (roughness 0.05, IOR 1.5)
  showing a motherboard, GPU, RAM and cooler inside; fans as glowing rings shaded smooth.
- **Cables**: curves with a 3-5 mm bevel depth and at least 3 points, sagging between device and a power strip
  or outlet. Never a straight line.
- **Bed**: mattress and pillows `soft=True`; the duvet a 4-6 cm slab, never a block (a thick soft block reads as a
  melted blob), 15-25 cm wider than the mattress and hanging over its edge, with 2-4 big folds (a Displace
  modifier, Clouds texture size 0.4-0.6 m, strength 0.03-0.05); pillows squashed to 10-14 cm; "fabric". Clothes
  left on it are flattened slabs too.
- **Curtains**: folds 8-15 cm apart with depths that vary 30-50%, the hem slightly uneven, "fabric".
- **Posters and frames**: a frame 1.5-3 cm deep, bevelled, with the print set 2-5 mm behind its front.

**The 100% look:** before the final render, crop a test render to the hero area at full size and ask: any box
that should be soft? any plain colour? any straight cable? any edge with no highlight? Fix those first; they cost
more photorealism than anything else.

**Time:** the same budget as without this section. Texture and soften each prop as you make it (seconds each);
`ab.photoreal()` is one call before the final render. Spend the time you would have spent on extra props on the
camera, the lights and the critique rounds instead.

## 6. Colour

- **60/30/10:** a dominant neutral (walls, floor), a secondary (wood, textiles), and 1-2 saturated accent hues.
- **Repeat each accent in 3 or more places** (cyan on the LED, a poster and a cushion) so it reads as designed.
- **Big surfaces stay below about 30% saturation;** saturation lives in light colours and small props.
- **Warm against cool** is the core cozy contrast: a warm interior against a blue window, warm wood against RGB.

## 7. Recipes

### Night gaming or streaming room
- Shell 3.2 x 3.8 m, ceiling 2.6 m, walls mid grey-blue or warm grey (value about 0.4), wood floor, a window
  with a curtain.
- Camera 1.3 m, 28 mm, from the opposite corner about 35 degrees to the desk wall; desk on the right thirds line,
  spanning a third or more of the frame; the gaming chair beside the desk, turned toward the camera so its
  racing shape reads, never a black shape in front of the lens; a bed corner as the cropped foreground.
- Lights (8): world very dark blue at 0.02-0.05; blue moon through the window landing on the floor and bed;
  LED wall-wash behind the desk (hue A, magenta or purple); a second strip under a shelf or the desk edge (hue B,
  cyan); monitor emission with a faint area light toward the chair; desk lamp 2700 K pooling on the desk;
  bedside or floor lamp 2200-2400 K in the far corner; PC case glow inside a glass case. Haze 0.003-0.006,
  key:fill about 6:1, ceiling light off.
- Props: two monitors or an ultrawide, keyboard, mouse on a large pad, headset on a stand, mic on a boom arm,
  webcam, LIVE sign, glass PC tower, gaming chair turned about 15 degrees, shelf with figures, books and a
  console, 2-3 posters, acoustic panels, a rumpled bed with a hoodie, laundry, a backpack, a bin, a plant, cans
  and a mug, cables.
- Story: "the stream just ended": game or stream UI on the screens, chair turned, headset off, a snack wrapper.

### Daylight cozy room (bedroom, study, reading nook)
- Warm white or cream walls (value 0.7-0.8), wood floor, 1-2 windows with sheer curtains.
- Camera 1.4 m, 24-28 mm, into a corner, the window in frame or just off it.
- Sun 4500-5500 K, low (15-30 degrees elevation), landing a patch on the bed or floor; sky through the window
  (HDRI or a window-sized area light) at 7000 K or more; 0-2 dim 2700 K practicals for the dark corners;
  key:fill 2:1-3:1; light haze for the sunbeam.
- Palette: warm wood, cream, one accent (sage, terracotta or dusty blue) repeated 3 or more times; plants by the
  window.
- Props: bed with a throw and 3-5 pillows, nightstand cluster (lamp, book, mug, glasses), bookshelf with leaning
  books and objects between them, rug, armchair with a blanket, framed prints, a laundry basket. 60-120 objects.
- Story: "Sunday morning": a book face-down, a tea mug, slippers by the bed.

### Small outdoor cozy map (camp, cabin, village corner)
- 20 x 20 to 40 x 40 m; one hero (cabin, tent and fire, a lit cottage window) framed by trees; map edges hidden
  by tree walls, a terrain roll-off and fog.
- Ground never flat: 0.1-0.5 m undulation, a path leading to the hero, three plant tiers (ground cover, shrubs
  0.5-1.5 m, trees 6-15 m), rocks half buried (`ab.ground`, `ab.scatter`, `ab.make_rock`).
- Camera: eye level 1.6-1.7 m at 35-50 mm, or a diorama view 3-6 m up at 50-85 mm; hero on a thirds line,
  branches or rocks framing the foreground.
- Golden hour: sun 3000-4000 K at 5-15 degrees, cool sky fill, warm windows 2700 K. Night: dark blue sky, moon
  fill, campfire 1800-2000 K (point light radius 0.2-0.4 m), lantern and windows 2200-2700 K, string lights
  2200 K, volumetric fog, key:fill 4:1-6:1.
- Clusters by the hero: a firewood stack and an axe in a stump, 2 chairs or logs by the fire, a kettle, a lantern
  on a crate, a bucket, boots by the door, a 1 m fence, a mailbox, a washing line.
- Story: "someone just stepped inside": smoke from the chimney, a door ajar, a mug on the porch rail.

## 8. Finding the props with Asset Brain

- Search one or two concrete nouns ("desk lamp", "potted plant", "bookshelf"), `style="realistic"`,
  `commercial_only=True`, and read `dims_m` and `polycount` before placing.
- Show the user the candidates when the choice is theirs: `ab.preview(hits[:8])` makes one numbered picture.
- Poly Haven and the Smithsonian have few modern electronics. Gaming gear (monitors, PCs, keyboards, headsets,
  gaming chairs) is mostly on Sketchfab and Poly Pizza, which need the user's free API key: when `needs_key` is
  True on the results you want, tell the user that adding the free key in the add-on preferences unlocks them.
  Until then, hand-build those hero props with care (bevels, emission screens, real sizes) and use the libraries
  for everything around them: plants, books, lamps, clocks, bottles, baskets, boxes, rugs, materials, skies.
- Library props are already detailed; spend your own modelling time on the hero and on lighting.

## 9. The final check (write it out)

Write each line as pass or fail, fix the fails, render again:

1. Every light has a visible source; night 6-9 lights / day sun + sky; key:fill in range; no pure black.
2. Warm and cool both present; one dominant temperature; accents repeated 3 or more times.
3. Camera height, lens and level verticals in range; one focal point on a thirds line; a foreground layer.
4. 25-40% calm; clusters of 3-7; no twins; every visible wall has a hung item.
5. At least 4 signs of use; 3 connected micro-stories; every brief trait has an object.
6. `ab.check_scene()` shows nothing floating, sunk or sticking out past an edge; real sizes; materials at real size with no lumps or
   visible repeats; bevels on hand-made boxes (`ab.detail_audit()`).
7. Photoreal: `ab.detail_audit()` shows no `flat_colour`, `faceted`, `hard_edges` or `hard_lights` near the
   hero; `ab.photoreal()` was called; the 100% crop of the hero shows no box that should be soft, no plain colour
   and no straight cable; walls and cloth read clean at room distance (no grain or noise); the window reads as
   night or day at a glance; the frame is warm-neutral, not blue-grey.
8. Then run the gauntlet loop (asset-brain-gauntlet) for at least 2 rounds with these lines as acceptance criteria.

## References by real people (what each teaches)

Study these when you want to see the rules in finished work. Links only; describe, don't copy.

Environment storytelling and set dressing:
- Harvey Smith and Matthias Worch, "What Happened Here? Environmental Storytelling", GDC 2010 -
  https://www.gdcvault.com/play/1012647 - clues must relate to each other so the viewer can read one story.
- Mark Brown (Game Maker's Toolkit), "How Level Design Can Tell a Story" - the whole space (architecture, wear,
  what belongs where) is the big story layer; small vignettes sit inside it.
- Wren Brier and Tim Dawson (Witch Beam), "Unpacking a narrative through 1,000 household items", GDC 2022 -
  https://www.gamedeveloper.com/gdc2022/gdc-2022-unpacking-a-narrative-through-1-000-household-items -
  a trait with no object doesn't exist; where an item ends up tells story; rooms greyboxed with placement slots
  first (https://www.gamedeveloper.com/design/telling-story-someones-belongings-unpacking).
- Robert Wisnewski and John Valenti (Bethesda), Starfield clutter and set dressing -
  https://news.xbox.com/en-us/2023/12/13/starfield-clutter-and-the-story-behind-bethesdas-love-of-junk/ -
  start from the occupant; build in layers; hand-place mugs, stains and scuffs.
- Come On Studio, Hozy breakdown - https://80.lv/articles/breakdown-come-on-studio-on-creating-the-cozy-sandbox-game-hozy/
  - warm sunlight carries the coziness; no two identical objects; deliberately rough room edges.
- Pounce Light (Anastasia Opara, Tomasz Stachowiak), Tiny Glade -
  https://80.lv/articles/tiny-glade-s-update-with-movable-clutter-multiple-lights-is-here/ - bounce light and a
  low warm sun do most of the cozy work outdoors.

Cozy room breakdowns:
- Natcha Ngamtweerat, painter's cozy bedroom -
  https://80.lv/articles/how-to-create-a-cozy-bedroom-with-rich-details-storytelling-in-blender - focal points
  first, lights placed at them, accents and rugs only at focal areas; raising the camera fixed a flat frame.
- Robert Roeder, "Creating Narrative in Interior Scenes" - https://80.lv/articles/creating-narrative-in-interior-scenes
  - warm interior against a cool snowstorm window, one green accent lamp, lights only where they make sense,
  displacement only on rug and brick.
- Göktuğ Yılmaz, The Fabricator's Apartment -
  https://80.lv/articles/how-to-design-an-environment-mixing-coziness-with-cyberpunk-vibes - closed rooms lit by
  their own fixtures and monitors, rim light on the hero, light fog against pure black, camera set at blockout.
- Margarita Posledovich, Witch's Study (day and night) -
  https://80.lv/articles/making-a-cozy-stylized-room-in-blender-and-photoshop - sun key plus one tint light by
  day; cold ambient, a moonbeam and a small light per candle by night.
- yassine_sidqui, Cozy Gaming Bedroom - https://blenderartists.org/t/cozy-gaming-bedroom-interior-visualization/1654058
  - warm ambient and pendant against cool PC RGB, neon and monitor glow; wood-slat wall with shelves and posters.
- Anton Mishchenko, Alan Wake 2-inspired cozy house -
  https://80.lv/articles/how-to-create-a-vintage-look-cozy-house-inspired-by-alan-wake-2-style-mood - a dark house
  stays cozy when its darkness is warm-tinted and lit by dim warm practicals.
- Debora Pape, a real gaming-room renovation - https://www.digitec.ch/en/page/from-cave-to-sea-of-lights-ive-renovated-36925
  - very dark walls swallowed the RGB light and made the room feel cramped.

Photorealism:
- Andrew Price (Blender Guru), "Photorealism Explained", Blender Conference 2016 - modelling, materials,
  lighting and camera each give a render away; real objects have rounded edges, varied surfaces and some mess,
  and a little camera imperfection (depth of field) helps the eye believe it.

Photography and film lighting:
- Interior photography guides (MPB, Digital Photography School) - camera at 1.2-1.5 m, 21-28 mm, level, into a
  corner.
- Night interior cinematography (TV Technology, PremiumBeat) - moonlight reads blue, practicals stay warm, night
  fill 2 or more stops under the key.

Open scenes by real artists to study, if the user downloads them (blender.org/download/demo-files; check each
licence there): Classroom (Christophe Seux), The Junk Shop (Alex Treviño), Lone Monk (Carlo Bergonzini),
Agent 327 Barbershop (Blender Studio), Barcelona Pavillon (eMirage). Measure camera height and lens, light count,
colours and strengths, bevel widths and texture scale. Ask the user before downloading any of them.
