---
name: asset-brain-gauntlet
description: Build or improve a Blender scene, level or map with the Asset Brain add-on through a gauntlet loop - build, pass the scene checks, render, let blind critics with fresh context judge the picture against a losable bar, fix the single largest gap, keep the best round, repeat. Use when the user wants a stunning or high-quality 3D scene, level, diorama or map in Blender, says "gauntlet", "loop until it's good", "make it stunning", or asks an agent to iterate on a Blender scene. Needs Blender open with Asset Brain and a Blender MCP connection. Skip it when the user asks for low poly or stylized work, sets their own design rules, or says not to use Asset Brain's skills.
---

# Asset Brain gauntlet loop

A plain loop asks "is it finished?". A gauntlet loop asks "is it good?" and lets someone other than the builder
answer, from evidence. You are the builder and the orchestrator. You never grade your own work: the scene checks
and the critics' verdicts decide. The user is the brake. Their rules also win: a requested style (low poly, stylized), their own acceptance
criteria or design rules replace this skill's defaults, and when they say not to use Asset Brain's skills, don't run
the loop.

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

## Tools

Everything in Blender goes through the Blender MCP's code tool (`mcp__blender__execute_blender_code` in Claude
Code) with the add-on's API:

```python
import asset_brain_api as ab
print(ab.guide())            # the full API: search, place, replace, scatter, ground, sky, camera, checks
```

The asset-brain skill (`ab.guide("skill")`) covers searching and placing well; read it first if you have not.

| Step | Call |
|---|---|
| Starting point | `ab.build_level(theme, style=..., size=..., hero=..., props=[...])`, or `ab.place` + `ab.scatter` by hand |
| Changes | `ab.place(what, location, turn=, height=)`, `ab.replace(name, what)`, `ab.remove(names)`, `ab.apply_material(names, what)` |
| Gate (the tests) | `r = ab.check_scene(style=...)`, then `print(r["summary"])`. Each failed check names its objects and gives a one-line fix |
| Evidence | `ab.render(path, size=1280)`: a PNG of the scene camera, for critics |
| Ratchet | `ab.snapshot("best")` saves the scene; `ab.restore(path)` puts it back |
| Your own quick looks | the MCP's look tool (`mcp__blender__look`, mode `camera`). Builder side only: critics get files |
| Loop folder | `ab.loop_folder()`: renders, snapshots, `brief.md` and `journal.md` live here |

## 0. Brief and a losable bar (before any building)

Write `brief.md` in the loop folder and show it to the user in one short message:

1. Goal in one sentence: what the scene is, and the moment or story it shows.
2. Style: `realistic`, `lowpoly` or `stylized`. It filters search, and the style check enforces it.
3. Reference: 1-3 real images the user gave you, saved in the loop folder. With no images, write the criteria so
   they can be failed on sight (point 4); never "make it look premium".
4. Acceptance criteria: 5-8 numbered lines, each something a critic can see fail in one picture, for example:
   - The hero object fills 20-45% of frame height and is the brightest or most saturated thing in frame.
   - Three depth layers: foreground prop, mid-ground hero, background silhouette or sky.
   - Key light from the side or behind: cast shadows are visible on the ground.
   - No two copies of one model side by side at the same size and turn; no visible texture tiling.
   - Every object touches the ground or something it rests on; nothing intersects by accident.
   - One colour family plus one accent; nothing blown to white or crushed to black.
   - Style: every object matches the style (no photo-scanned rock next to a toy-like low-poly tree).
5. Budget: rounds or minutes, with the cost stated: each round runs 3 critic sub-agents plus a ratchet judge from
   round 2, so a 5-round loop is about 19 short sub-agent runs.
6. Stop rules, written now and not changed later (see 4).

Do not lower the bar mid-loop to make a round pass. If the bar turns out to be wrong, stop and ask the user.

## 1. Zero to one

Build a decent first version before looping: the loop polishes, it does not invent. Use `ab.build_level` or
`ab.place` the hero and its supporting pieces by hand (each turned to relate to the hero), `ab.scatter` the fill,
then `ab.frame_camera(hero["objects"], view="three_quarter")`.

## 2. One round

1. **Gate.** Run `ab.check_scene(style=...)`. While it reports errors, fix them and run it again; no critic
   sees a scene that fails its own checks. Warnings go into the journal and to the critics' brief if visible.
2. **Evidence.** `p = ab.render(f"{folder}/round_{n}.png")`. The picture is the only thing critics judge, so
   check it is not black, cropped or empty before sending it (look at it yourself, never describe it to them).
3. **Critics.** Start 3 fresh sub-agents (Agent tool) in parallel, one per lens, each in a new context every
   round. Give each one only: the render path, the reference paths, the acceptance criteria verbatim and the
   critic contract below. Never your notes, the journal, earlier verdicts or what you changed.
   - **Frame**: composition, camera, focal point, depth layers, horizon, how it reads as a small thumbnail.
   - **Light**: key light, shadows, contrast, exposure, colour harmony, mood against the goal.
   - **World**: scale, ground contact, intersections, repetition and tiling, density, style consistency.
4. **Ratchet judge** (from round 2). One more fresh sub-agent sees this round's render and the best round's
   render as "A" and "B", in an order you choose by coin flip, and must pick one. If it picks the best round,
   `ab.restore(best_path)`: this round's change is undone. If it picks the new render, `ab.snapshot("best")`
   and keep its path. Round 1 is the first best: snapshot it.
5. **Adjudicate.** Approval needs every critic; rejection needs one. A rejection that does not name a specific,
   visible gap ("could be better") does not count: run that critic once more with a fresh context. Of the gaps,
   pick the single largest distance from the bar (not the quickest fix): failed criteria seen by two critics
   first, then anything that breaks the goal sentence.
6. **Build.** Fix that one gap, in Blender, as one focused change. Note the other gaps in the journal and leave
   them for later rounds.
7. **Journal.** Append to `journal.md`: round, gate score, each critic's verdict and gap, the gap you fixed and
   how, ratchet result. One line each.

### Critic contract (paste into every critic's prompt)

```
You are a hostile acceptance critic for a 3D scene. Judge only the image(s) at the paths below; read them.
Assume the scene fails until the picture proves otherwise. REJECT is a normal answer.
You see no notes from the builder, on purpose. Do not suggest fixes.
Acceptance criteria:
<criteria, verbatim>
Your lens: <Frame | Light | World>, but report any criterion you see fail.
Reply in exactly three lines:
VERDICT: PASS or REJECT
CRITERION: the number of the criterion that fails worst, or none
GAP: one sentence - what, where in the frame (for example "lower left third"), and why it fails that criterion
```

Ratchet judge prompt: "Two renders of the same scene, A and B. Read both. Which better meets these criteria?
<criteria>. Reply in two lines: WINNER: A or B / WHY: one sentence naming a visible difference."

### Fix playbook: a critic's gap, the one change that answers it

| Gap the critic names | One change |
|---|---|
| Floating, sunk or intersecting | `ab.drop_to_ground([name])`, or move it with `obj.location` and drop again |
| Wrong style next to the rest | `ab.replace(name, "<what it is>", style="<the brief's style>")` |
| Copies side by side | `ab.replace(name, "<what it is>")` takes the next-best model (or `ab.more_like(uid)` for a sibling); else turn and scale it ±5% |
| Wrong size | `ab.replace(name, uid)` keeps the spot; `ab.place(..., height=)` for a new one at a stated height |
| No focal point, hero too small | `ab.frame_camera(hero_objects, view="hero")` or move the camera closer; never scale the hero up |
| Flat or empty foreground | `ab.place` one prop in the near third, partly cropped by the frame |
| Flat light, no shadows | `ab.set_sky("<time of day>", strength=)` plus a sun lamp from the side or behind |
| Plain or tiled surface | `ab.apply_material(names, "<surface words>")`, or a different tileable material |
| Bare composition | 2-3 props at the hero's base (`ab.place(..., turn=)`), clustered, different heights |

Only the gap the round picked; the rest wait for their round.

## 3. Evidence rules

- Judge renders, not descriptions. A critic that cannot see the image returns no verdict and the round is re-run.
- A verdict from bad evidence (black frame, wrong camera, half-loaded textures) is worse than none: fix the
  evidence and re-run that round's critics.
- Keep render size and camera fixed between rounds unless the gap is about the camera, so A/B is fair.

## 4. Stop rules

Stop when any of these is true, and say which:
- **Pass**: the gate passes and all three critics PASS in the same round, twice in a row with fresh critics.
- **Oscillation**: the same gap comes back a third time. The bar and the scene conflict: report it and ask.
- **Budget** spent. Report the best round, not the last one (`ab.restore(best_path)` if the last one lost).
- **The user stops you.** Never stop on a round count alone.

At the end, run `ab.scene_assets()` and tell the user: which stop rule fired, the best render's path, the gate
score, the gaps still open (from the critics, not from you), the licence picture (all `commercial_ok`, and the
`needs_credit` lines), and anything the add-on could not do.

## Rules that keep the loop honest

- The builder never grades its own work. Your opinion of a render is not a verdict.
- Critics are fresh every round: a critic that saw the last draft grades the improvement, not the bar.
- Feed back critics' gaps only, never your guesses about what they meant.
- One gap per round. Several changes at once make the ratchet useless.
- Keep `commercial_only=True` for paid work. Credits collect in the "Asset Brain Credits" text in the file.
- Downloads, purchases and accounts stay the user's call: if a library needs a key or sign-in, ask the user.
