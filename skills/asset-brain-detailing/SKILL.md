---
name: asset-brain-detailing
description: Always-on detailing pass for realistic Blender scenes, maps, interiors and buildings built with Asset Brain - gives buildings seen from outside depth (massing, overhangs, recessed openings, shadow gaps, real material relief, layered planting, raking light) and adds the small things that make a place look lived-in (clusters of props on every surface, things on walls, soft furnishings, bevels, trims, switches, cables, wear), then checks everything with the scene check and the detail audit and improves what fails, and compares before and after. Use whenever a realistic scene, level, room, house, street or map is built or changed, before its final render, and when the user says "add details", "make it lived-in", "set dressing", "it looks empty", "it looks CG" or "it looks flat". Skip it when the user asks for low poly or stylized work, sets their own design rules, or says not to use Asset Brain's skills.
---

# Asset Brain detailing pass

A scene that is built but not dressed reads as CG: big furniture, bare tops, square props, sharp boxes. This pass
runs after the blockout and the big furniture, on every realistic scene, without being asked. **The user's word
wins:** low-poly and stylized scenes get a lighter version (step 3 only, clusters of 3, no wear) unless the user's
own rules say otherwise, and the pass is skipped when the user says not to use Asset Brain's skills or their design
rules leave no room for it.

Everything runs through the Blender MCP code tool with the add-on's API (`import asset_brain_api as ab`;
`print(ab.guide())` lists it all; the asset-brain skill covers searching and placing in depth). The checks:

- `ab.check_scene(style="realistic")`: floating, sunk, sticking out past an edge, overlapping, scale, light, camera,
  licences. Its summary says how many points each failed check cost.
- `ab.detail_audit()`: what is missing at the small scale. Print `["summary"]`. Each failed check names
  its objects and gives a fix:
  - `scale_mix`: too few small things.
  - `bare_surfaces`: tables, counters and shelf tops with nothing on them.
  - `bare_walls`: long walls with nothing hung on them or standing against them.
  - `too_neat`: small props set down at exact right angles.
  - `clones`: identical copies side by side.
  - `hard_edges`: hand-made boxes with no bevel.
  - `flat_colour`: hand-made props in one plain colour (give them a library material).
  - `faceted`: round hand-made parts shaded flat (`ab.soften(names)`).
  - `hard_lights`: bulbs and suns with no size, so razor shadows (`ab.photoreal()` sizes them).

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

## 0. Before

1. `ab.snapshot("before_detail")` and render every camera you will judge with `ab.render(path, size=1600)`:
   these are the "before" pictures. Keep cameras, sun, exposure and render size fixed from here on, or the
   comparison is worthless.
2. Run both checks and write the scores down.
3. Write a one-sentence story: who lives or works here and what just happened (for example "a couple with a
   toddler, Sunday morning, breakfast half cleared"). Every prop should agree with it. A prop that tells
   nothing is clutter.

## Buildings seen from outside (do this first)

Good modern buildings get their looks from proportion, shadow and material contrast, not from ornament. A CG
building looks flat for three reasons:
- every surface sits in one plane;
- every material is a printed picture;
- no light hits anything at an angle.

Whenever a building is in shot from outside, fix these before any props, in this order.

**Massing (the silhouette from 50 m)**
- Use two or three volumes, not one box.
  - A heavy base (stone, concrete) carries a lighter volume (timber, white render, glass).
  - The lighter volume slides past the base and cantilevers 2-4 m over a terrace or the entrance.
- Long and low: a modern villa is more than 3 times as wide as it is high.
  - Floor to floor is 3.2-3.6 m.
  - Slab edges show as thick horizontal bands.
- Walls run on into the landscape past the building (garden and retaining walls), so it is anchored rather
  than set down on the grass.

**Depth (the shadow lines from 10 m): the biggest single difference**
- **Overhangs:** roofs overhang glazing and terraces by 1.2-3 m, with a fascia 30-50 cm thick. Every soffit
  (the underside of an overhang) is warm timber with downlights.
- **Recessed openings:** never flush.
  - Glass sits 20-40 cm behind the face of a stone wall, and 10-20 cm behind render.
  - A front door sits 40-80 cm deep in a portal.
  - Model the reveal (jambs, head and sill) in the wall's material.
- **Shadow gaps:**
  - A 2-5 cm recessed dark joint where two materials meet.
  - One at the base, so the wall floats on a dark line.
  - A coping on every parapet that sticks out 2-3 cm.
- **Frames and screens:**
  - Mullions are about 5 x 12 cm, not lines painted on the glass.
  - Battens and fins stand 10-30 cm in front of the glass, with real gaps between them.
- **Test:** render once with every material replaced by plain grey (`view_layer.material_override`).
  - If the building still reads (overhang shadows, recessed openings, steps), the geometry is right.
  - If it turns into a box, add depth before you touch materials.

**Materials (what sells it at 2 m)**
- **Palette:** three or four materials, each with one job.
  - Stone: heavy, the base.
  - Timber: warm; soffits, screens, the door.
  - Render or concrete: the big planes.
  - Dark metal: frames and copings.
  - Plus glass.
- **Real-world scale:**

  | Material | Unit size |
  |---|---|
  | Stone | 20-60 cm |
  | Board-formed concrete boards | 10-15 cm |
  | Cladding boards | 10-15 cm |
  | Paving | 60-100 cm |

  Check one texture repeat against the 2.1 m door.
- **Real relief:** relief is geometry wherever the camera comes close or the light rakes across it.
  - On stone walls, use a Subdivision modifier with the material's displacement set to "Displacement and Bump",
    2-4 cm deep, or model the stones.
  - Bump alone reads as wallpaper.
- **Break up uniformity:**
  - Roughness noise of about ±0.1.
  - A large-scale colour noise of about ±5% value.
  - Variation per board or per stone.
  - Grime darkening the bottom 30-60 cm of walls (Ambient Occlusion node or a height mask).
  - Faint streaks under copings and sills.
- **Bevels:** 0.5-1 cm on slabs and walls, 2-3 mm on frames.
- **Glass:** a light reflection with the interior visible behind it (lights on, furniture, curtains). Never a
  black or mirrored pane.
- **Roofs seen from above:** gravel or a green roof, a parapet with coping, a vent or skylight. Never a plain
  grey plane.

**Planting (what makes it a place)**
- **No primitive trees:** never use procedural cones or blobs as trees.
  - Use library tree models.
  - When no library has the species, build it from real foliage: instance clumps of a real plant model over
    the crown shape, around a dark core.
- **Plant in layers and drifts:**
  - Ground cover first.
  - Then grasses and perennials in drifts of 5-15 of one kind.
  - Then shrubs, one or two multi-stem trees close to the building, and taller trees framing the view.
  - Never one of each spread evenly, and never bare soil showing in a bed.
- **Overlap:** planting overlaps the base of walls and the edges of paving. Beds are full and mulched with
  gravel or bark.
- **Vary repeats:** every repeated tree gets a different size (±20%) and turn.
  - A formal row is fine, but its trees still differ.
  - Turn on "Hide AI-generated" when choosing models.
- **The ground counts too:** a smooth, plastic-looking lawn ruins a good façade. Near the camera, use real
  grass or ground-cover models.
- **Variants:** library plant files often hold several variants under one empty. Instance each variant on its
  own, not the whole row.

**Light (what makes it read as 3D)**
- **Raking sun:**
  - The sun rakes across the main façade at 15-40°: never straight on, never fully behind.
  - The two faces of a volume that the camera sees should differ in brightness, one lit and one in shade.
- **When the story needs the sun behind the house** (a sunset over the view), light the shaded façade the way a
  photographer would at dusk:
  - uplights at the foot of textured walls, grazing up the stone;
  - soffit downlights;
  - uplights in key trees;
  - path lights;
  - warm interior glow (2700-3000 K) against the cool sky.
- **Exposure and atmosphere:**
  - Expose so the interior can be seen through the glass, not blown out.
  - Use a filmic view (AgX) with some contrast.
  - Add a little haze for distance.

**Camera**
- Keep verticals vertical: level camera, with lens shift instead of tilt.
- Eye level (1.6 m) or a low drone (8-25 m), at 24-35 mm.
- Show two faces of the main volume, and frame with something in the foreground (a branch, a plant, the end of
  a wall).

**Acceptance criteria for exteriors:** add these to the gauntlet list below.
1. In the grey-material render the building still shows three depth layers: overhang shadows, recessed
   openings, and a base shadow gap.
2. Every material reads at its real scale next to the door.
3. No surface the camera sees is a single flat colour or a printed relief; stone and timber show relief in
   raking light.
4. Trees and planting are real models in layered drifts, with no cones, no blobs and no bare soil.
5. The main façade has raking sun or grazing lamps, and the two visible faces of each volume differ in
   brightness.

## 1. Big to small, in three passes

Work from what the camera sees most. The densest detail goes where the eye lands (the focal point and the
foreground); far corners get less. Leave one or two resting areas empty on purpose.

**Pass 1, medium (soft and hanging):** rugs under seating groups, cushions and a throw on sofas, curtains or
blinds on every window, lamps (switched on in the interior shot), frames, a mirror or a clock on long walls,
plants in corners, a runner on the stairs.

**Pass 2, small (clusters):** every flat top the camera sees gets a cluster:
- 3 or 5 objects of different heights, one leaning or turned, off-centre, never in a row.
- Not evenly spaced: group them, and leave gaps.

| Zone | Typical cluster |
|---|---|
| Entry | shoes on the mat, keys or a bowl on a console, coat and bag on hooks, an umbrella, post |
| Living | books and a mug or remote on the coffee table, magazines, a candle, a vase; a cable from TV to wall |
| Dining | fruit bowl or a runner, one chair pulled out and turned, a glass or a newspaper |
| Kitchen | kettle, knife block, cutting board with bread, dish rack by the sink, utensil jar, oil and spice jars, a towel on the oven handle, a mug near the sink, a plant on the sill |
| Shelves | books in groups (some leaning, one lying flat), boxes, frames, a plant; no shelf filled end to end |
| Floor | a basket, a pet bowl, a toy, a bag by the door; rugs slightly off-axis |
| Walls | switches beside doors (about 1.1 m up), sockets above skirting and counters, a thermostat |

**Pass 3, micro (what makes it read real):**
- **Bevels:** `ab.soften(names)` on every hand-made prop (a bevel sized to it, hardened normals, smooth shading);
  `ab.soften(names, soft=True)` on cushions, mattresses and padding.
- **Trims:** skirting boards, door and window casings, sills.
- **Fixtures:** switch plates and socket covers.
- **Cables:** curves with a bevel depth of 3-4 mm, sagging, running to lamps and the TV.
- **Surfaces:**
  - Roughness that varies (noise into roughness, about ±0.1).
  - Slight grime in corners and along the skirting; crumbs or a water ring on the kitchen counter.
  - For edge wear and dirt masks, read the `blender-texturing` skill if installed.

## 2. Finding and placing the props

One call places a prop on a surface: it searches, downloads, turns, scales and rests the prop on whatever is
under it (the table top, not the floor):

```python
top = ab.bounds("Coffee Table")["max"][2]
r = ab.place("ceramic mug", location=(0.42, -0.1, top + 0.05), turn=17, max_faces=20000, style="realistic")
print(r["name"], r["size_m"])
```

- **Small props stay light:** `max_faces=20000` for anything under 30 cm, `50000` for furniture-sized props.
  A background cup should not cost 200k faces; a scan that heavy is a hero piece or nothing.
- **Check the size it arrived at** (`r["size_m"]`): a mug is about 0.1 m tall, a book 0.2-0.3 m, a plate
  0.25 m across, a dining chair 0.8-0.9 m. Pass `height=` when a model is off; never to make it "read better".
- **Turn it, always:** `turn=` a few to 30 degrees off square. Exact right angles are what `too_neat` flags.
- **Different props, one look:** `exclude=[uids already used]` gives the next-best match; `ab.more_like(uid)`
  finds props that look like one you already placed (same scan library, same lighting style), which keeps a
  cluster from looking assembled from five shops.
- **Repeat cheaply:** the same prop as a linked duplicate (`obj.copy()` keeps the mesh shared). Each copy
  gets a different turn, a ±5% scale and a different neighbour.
- **Surfaces:** `ab.apply_material(["Counter"], "marble")` for worktops, floors and walls: tileable library
  materials, applied to the named objects.
- **Poly Haven** props come at real scale and are CC0: the first place to look for realistic interiors.
- **Make by hand** when nothing fits, and bevel it:
  - Books: boxes 0.15-0.3 m with different heights, thicknesses and colours.
  - Paper: thin planes.
  - Switch plates: 8 x 8 x 1 cm.

## 3. Check everything

Run both checks after each pass and fix what they name before you look at pictures:
- **`check_scene`:**
  - "floating" and "sunk" mean a prop is in the air or inside the table: drop it again. "overhang" means a
    prop sticks out past the edge of what it stands on (a PC tower half off the desk): move it back on.
  - "overlaps" on props you just placed means they collide: move them apart.
  - Overlaps between architecture parts (frame and glass, door and casing) are expected in interiors; say so
    and move on.
- **`detail_audit`:**
  - Fix every warn.
  - Infos are judgement calls: a long wall behind the camera can stay bare.

Then look closely. Render 2-3 close-ups of the busiest areas (a camera at 0.8-1.2 m looking at the kitchen
counter, the coffee table, the entry) and check them yourself for:
- floating or intersecting props;
- wrong scale;
- stretched or missing textures;
- repeats that read as copies;
- the focal point hidden behind clutter.

## 4. Improve with blind critics (the gauntlet loop)

Follow the `asset-brain-gauntlet` skill (`ab.guide("gauntlet")`) for one or two rounds, with these acceptance
criteria added to the scene's own:
1. Every surface the camera sees in focus says something about who lives here; no flat top is empty by accident.
2. Props sit in clusters of different heights, turned and off-centre; nothing lines up in a row by accident.
3. Nothing floats, sinks into a surface or intersects another object.
4. No two identical props are visible side by side at the same turn and size.
5. Edges catch light: no razor-sharp CG boxes; surfaces show slight variation, not flat colour.
6. The clutter never hides the focal point or blocks the main path through the room.

Give critics the after render and its close-ups. Add a fourth critic with the lens **Detail**: "Look only at
props, surfaces and edges; does this read as a real, lived-in place or as a CG blockout?" Fix the single largest
gap per round, as the gauntlet says.

## 5. Compare before and after

1. Render the same cameras again with the same settings.
2. Give one fresh judge sub-agent the before and after renders as "A" and "B", in an order you choose by coin
   flip, with the criteria above: "Which is more believable as a real place? Reply WINNER: A or B / WHY: one
   sentence naming a visible difference." If the before render wins, the pass made the scene worse:
   `ab.restore(<before snapshot>)` and try again with less.
3. Run `ab.scene_assets()`: every prop you added should be `commercial_ok`; list the `needs_credit` ones.
4. Report to the user: both scores (check_scene and detail_audit) before and after, how many props you added,
   faces added, the judge's verdict, a side-by-side picture of each camera, and the licence picture.

## Never

- Leave a building as one box with flush windows and a paper-thin roof.
- Make trees out of smooth cones, spheres or blobs.
- Spread clutter evenly over everything, or fill a frame edge to edge: the eye needs resting areas.
- Hide the focal point, the walk path or the door swing.
- Use one colour family for every prop, or one prop repeated more than twice in view.
- Leave a prop floating, sunk into a table, or at the wrong scale (a 40 cm mug).
- Spend the face budget on tiny scans; keep the whole scene within what renders in reasonable time.
- Use assets that are not cleared for commercial use when the work is paid (`commercial_only=True`).
