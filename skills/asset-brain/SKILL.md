---
name: asset-brain
description: Find, place and dress 3D assets in Blender through the Asset Brain add-on and a Blender MCP connection - models, materials, HDRI skies, decals and shader presets from Poly Haven, ambientCG, Sketchfab, Poly Pizza, the Smithsonian and the user's own folders, at real scale, with licences tracked. Use it whenever the user wants something added to a Blender scene ("put a sofa in the living room", "add some trees", "give the floor an oak material", "set a sunset sky"), wants a room, level, diorama, environment or map built or dressed, asks for free or CC0 3D assets, or mentions Asset Brain, Poly Haven, ambientCG, Sketchfab or Poly Pizza - even when they never say "Asset Brain". Also the entry point for its three deeper skills - the gauntlet loop (asset-brain-gauntlet), the detailing pass (asset-brain-detailing) and taste for cozy, lived-in scenes (asset-brain-taste). Realistic and skill-led by default; a user's own style (low poly, stylized), design rules or "skip the skills" always win.
---

# Asset Brain

Asset Brain is a Blender add-on that keeps one local catalog of every free 3D library (over 7,000 assets once
synced) and imports any of them at real-world scale. You drive it from Python through the Blender MCP's code
tool. This skill is the craft of using it well: getting the right asset on the first search, putting it where it
belongs, and handing the user a scene they can actually ship.

## Realistic by default; the user's word wins

- **Default:** every scene, room, level or map built with Asset Brain aims to look real. Before building one, read
  and follow the asset-brain-taste skill (`ab.guide("taste")`: light, camera, dressing, photorealism), run the
  asset-brain-detailing pass (`ab.guide("detailing")`) before the final render, and use the gauntlet loop
  (`ab.guide("gauntlet")`) when the result has to be good. Search and place with `style="realistic"`.
- **The user's own words always win over these defaults:**
  - **Low poly, stylized or another named style:** build in that style (`style="lowpoly"` or `"stylized"` in
    search, place and `check_scene`) and leave out the realism parts (photoreal render settings, textures on
    everything, wear). Camera, lighting and story advice still helps where it fits their style.
  - **Their own design rules, style guide, reference or brief:** follow theirs. Asset Brain's skills only fill
    what theirs leaves open, never against it.
  - **"Don't use Asset Brain's skills"** (or "just place it", "nothing extra"): use the API only, exactly as asked:
    no taste, detailing or gauntlet passes, no props or lights they didn't ask for.
- **A one-off ask** ("add a chair", "give the floor oak") is just that: real scale, grounded, in the scene's style,
  without turning it into a whole scene pass.
- When instructions conflict, the user's latest one wins.

## Talking to Blender

Everything runs through the MCP's code tool (`mcp__blender__execute_blender_code` in Claude Code), one short
script per call:

```python
import asset_brain_api as ab
print(ab.status())
```

- **Print what you need.** Only printed text comes back. Print small things (a name list, a summary), not
  whole result dicts, so the conversation stays light.
- **One slow thing per call.** The first import of an asset downloads it (seconds for a prop, a minute or more
  for a big scan or a 4K material). Several imports in one script can run past the MCP's time limit; three or
  four props per call is comfortable.
- **Look at the result.** The MCP's look tool (`mcp__blender__look`) shows the viewport or camera. Use it after
  every few placements; numbers alone hide floating chairs and props inside walls.

### First call: status

`ab.status()` tells you what is possible. Act on it before anything else:

| What you see | What to do |
|---|---|
| `import asset_brain_api` fails | The add-on is off. Ask the user to enable Asset Brain in Edit > Preferences > Add-ons (or Get Extensions), then retry |
| `"assets"` is 0 or very low | Run `ab.sync()` once (a few minutes; metadata and thumbnails only, nothing big downloads) |
| A source has `key_needed_for` and `key_set: False` | That library can't download (Sketchfab still searches; Poly Pizza doesn't). Its search hits say `needs_key: True`: don't import those; `place()` skips them. Tell the user only if they need that library (Sketchfab has the most models) |
| `"ai": {"state": "ready"}` | Description searches ("something to sit on") and `more_like()` work. Otherwise keyword search only, which is still good |
| `"offline": True` | Only already-downloaded assets and local folders import |

## Finding the right asset

```python
for h in ab.search("oak dining chair", kind="model", style="realistic", limit=8):
    print(h["uid"], "|", h["name"], h["dims_m"], h["polycount"], h["licence"], h["source"])
```

How the search thinks, so you can feed it well:

- **Name the thing, not the vibe.** One or two concrete nouns plus at most one material or style word works
  best: "armchair", "oak table", "brick wall", "pine tree". Plurals, typos and common synonyms are handled
  (chairs -> chair, chiar -> chair, sofa -> couch). All words must match first; when nothing does, any word
  may match, so drop words rather than add them when results look off.
- **Use the filters instead of words.** `kind=` ("model", "material", "hdri", "decal", "shader") and
  `style=` ("realistic", "lowpoly", "stylized") are exact; writing "low poly" into the text only matches
  assets that say so in their name.
- **Descriptions go to the AI.** With the AI ready, a phrase like "something to sit on by a campfire" finds
  look-alikes even when no name matches. `ab.more_like(uid)` finds assets that look like one you already like:
  the fastest way to build a family of props in one look.
- **Read the result, don't take the first hit blindly.** Check `dims_m` (a 4 m "mug" is a scene, a 0.02 m
  "table" is a toy), `polycount` (a background cup should not cost 200k faces), `style`, and `licence`.
  `ab.info(uid)` gives the full description, every tag and the credit line when you need to decide.
- **Show the user before you place, when the choice is theirs.** `r = ab.preview(hits[:8])` downloads any
  missing thumbnails and makes one picture, `r["sheet"]`, with the candidates numbered 1, 2, 3... in the order
  given (`r["images"]` has each thumbnail's own file). Show that picture to the user the way your client shows an
  image or file (attach or send it; else give its path, or pass `open=True` to open it in their image viewer),
  list the numbers with names and licences, and let them answer "take 3". Look at it yourself too: a thumbnail
  shows what the name hides (a bare mesh, a whole scene, the wrong style).
- **Which library for what:** Poly Haven: realistic, real scale, CC0 (models, materials, HDRIs); ambientCG:
  tileable PBR materials, CC0; Smithsonian: CC0 museum scans (heavy, beautiful); Poly Pizza: low-poly, CC0 or
  CC-BY; Sketchfab: the widest range, mixed licences, needs a key to download; `local`: the user's own files.

## Placing models

```python
r = ab.place("armchair", location=(1.2, -0.4, 0), turn=200, style="realistic")
print(r["name"], r["size_m"], r["licence"])
```

`ab.place(what, location, height=None, turn=0, style=None, commercial_only=True, max_faces=None,
exclude=())` searches (or takes a uid), imports, turns, optionally scales to `height` metres, and drops the
model onto whatever is under it. It is the right call for almost every single prop. Notes:

- **Real metres.** Imports arrive at their real size, standing on their base. Scale with `height=` only when a
  model's own size is wrong (`dims_m` tells you) or a story needs it; scaling a correct chair to "look
  better" is how scenes start to feel wrong. A size that looks wrong for the name usually means the model holds
  more than the thing (a gamepad with its cable laid out, a lamp on a sideboard): `ab.preview(uid)` before you
  scale it, or the thing itself ends up tiny.
- **On a surface:** give the surface's top as z, plus a few centimetres: `location=(x, y, top + 0.05)`; the
  drop finds the table. Get a top with `ab.bounds("Table")["max"][2]`.
- **Turn things to face something.** A chair faces its table, a sofa faces the TV or the room, a lamp stands
  where it lights something. `turn` is degrees about Z; 0 means the model's own front.
- **Variety:** `exclude=[uid, ...]` takes the next-best match, so four chairs around a table need not be four
  copies of one model (or use one model, each turned differently, for a matched set).
- **Many of one thing** (trees, rocks, grass, crates): `ab.scatter("pine tree", count=12, area=30,
  center=(0, 0), avoid=spots)` adds linked copies with random turns that never overlap. Pass the same `avoid`
  list to every scatter so they leave each other room.
- **Swap or take away:** `ab.replace(name, "rattan armchair")` puts a different model at the same spot, turn and
  height (the old one goes only once the new one is in); `ab.remove(names)` deletes objects or a collection and
  the meshes and materials only they used. Unknown names raise an error that suggests the closest real ones.
- **Lower level control:** `ab.import_asset(uid, location=...)` returns the created names (the first is the
  asset's collection); `ab.drop_to_ground(names)`, `ab.bounds(names)` and `ab.frame_camera(names, view=...)`
  work on any objects.

## Materials, skies and looks

```python
ab.apply_material(["Floor"], "oak floor planks")      # a library material on named objects
ab.apply_material(["Vase"], "glass")                  # or a built-in shader preset
ab.set_sky("sunset")                                  # an HDRI sky by words or uid
ab.ground(size=40, material="forest ground")         # a ground plane with a tileable material
```

`apply_material` selects the objects for you and restores the selection; materials from ambientCG and Poly
Haven are tileable, so they suit floors, walls and ground. `ab.search("", kind="shader")` lists the presets
(gold, glass, toon and more), which need no download.

## Building a whole scene

For a scene that should look good, read the asset-brain-taste skill first (`ab.guide("taste")`): lighting,
camera, dressing and story numbers from real artists' cozy rooms and maps, and ready recipes. Then work from big
to small, and look after each layer:

1. **Ground and sky** set the light and mood: `ab.ground(...)`, `ab.set_sky(...)`.
2. **The hero**: the one thing the scene is about, placed first and framed: `ab.place(...)`, then
   `ab.frame_camera(r["objects"], view="three_quarter")`.
3. **Supporting pieces** around it, each turned to relate to the hero.
4. **Fill**: `scatter` for repeats (vegetation, rocks, crates).
5. **Check** (below), then **detail** for realistic scenes (the asset-brain-detailing skill).

For a quick starting point, `ab.build_level("forest camp", style="realistic", size=30, hero="stone fire pit",
props=["tree stump", "lantern"])` builds ground, sky, a hero, props and a camera in one collection. Treat it as
a draft to refine, not the answer.

## Checking the scene

```python
r = ab.check_scene(style="realistic"); print(r["summary"])
```

It grades camera, light, ground, floating, sunk and overlapping objects, scale, materials, framing, style and
licences, and names the objects and a fix for each failure. Fix the errors, run it again, then look at the
camera yourself. For realistic scenes also run `ab.detail_audit()` before the final render.

When the user wants the scene to be genuinely good rather than finished ("make it stunning", "iterate until it
looks right"), switch to the gauntlet loop: `print(ab.guide("gauntlet"))`, or the asset-brain-gauntlet skill.

## Licences and credits

- **Paid or published work: keep `commercial_only=True`** (the default in `place` and `apply_material`). It
  allows CC0, CC-BY and CC-BY-SA and the user's own files, never NC or ND licences.
- CC-BY credits collect automatically in the "Asset Brain Credits" text inside the .blend.
- Before you hand over, run `ab.scene_assets()` (objects and materials): every entry should have
  `commercial_ok` True; list the
  `needs_credit` ones and their `credit` lines for the user.

## When something fails

| Error says | Likely cause and next step |
|---|---|
| `No model for '...'` | Too many or too specific words: search one noun; drop `style=`; try a synonym; check `ab.status()` for a library without its key |
| `HttpError` / timeout on import | The library is slow or down: retry once, then `place(..., exclude=[that uid])` to take the next match |
| `No asset 'x'` | A uid from an old session: search again (uids are `source:id`) |
| `Find-by-look is not ready` | The AI model or index is missing: use keyword search; the user can set it up in the add-on's AI panel |
| A model is huge, tiny or below the floor | Check `ab.bounds(objs)`; use `place(..., height=...)` or `drop_to_ground` |
| `No object or collection named 'x' (did you mean ...)` | Use a name from the suggestion, or `r["objects"]` from `place()` |
| `polyhaven:x is a material, not a model` | That uid is another kind: search with `kind="model"` |

## What to tell the user at the end

What you placed (by name, not uid), anything you could not find and what you used instead, the licence
picture (all commercial-safe, or which are not), where the credits are, and the check score. Mention any
library that would have helped but needs their key or sign-in: that is their call, never yours.
