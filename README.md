# Claude Blender skills: photoreal, lived-in rooms from one prompt

Free agent skills that teach Claude Code, and any other agent that reads `SKILL.md` files (Codex, OpenCode,
Gemini CLI, Cursor), how environment artists make a 3D room read as a photo: lights with a visible source, camera
height and lens, one focal point, props in clusters that tell a story, materials at real size, a detailing pass
and a loop where blind critics judge each render.

![A cozy living room in late-afternoon sun, rendered in Cycles](docs/room.jpg)

Claude Opus 5.5 built this room in Blender from one prompt, using these skills: "Build a cozy, photoreal living
room in Blender with Asset Brain, starting from an empty scene." The run took 37 minutes, with critic rounds.
Watch it, sped up: https://youtu.be/WDvBqwGqEEY. All 28 models, materials and the sky are CC0 from Poly Haven
([credits](docs/room_credits.txt)).

## The skills

| Skill | What it teaches |
|---|---|
| [`asset-brain-taste`](skills/asset-brain-taste/SKILL.md) | Lighting, camera, set dressing, colour and photorealism as numbers you can check, from real artists' cozy rooms, plus three recipes: night gaming room, daylight room, small outdoor map |
| [`asset-brain-detailing`](skills/asset-brain-detailing/SKILL.md) | The pass that makes a built scene look lived in: clusters on every surface, things on walls, bevels, trims, cables, wear, then a before and after check |
| [`asset-brain-gauntlet`](skills/asset-brain-gauntlet/SKILL.md) | Build, check, render, let critics with fresh context judge the picture, fix the single largest gap, keep the best round, repeat |
| [`asset-brain`](skills/asset-brain/SKILL.md) | How to drive the Asset Brain add-on: search, place, materials, skies, credits (only useful with the add-on) |

The user's own words always win: ask for low poly or stylized, or give your own design rules, and the skills
step back.

## Install

You need Blender and a Blender MCP server connected to your agent, such as
[blender-mcp](https://github.com/ahujasid/blender-mcp).

Claude Code on macOS or Linux:

```sh
git clone https://github.com/OpenEyesAI/claude-blender-skills
cp -r claude-blender-skills/skills/* ~/.claude/skills/
```

Claude Code on Windows (PowerShell):

```powershell
git clone https://github.com/OpenEyesAI/claude-blender-skills
Copy-Item -Recurse claude-blender-skills\skills\* $HOME\.claude\skills\
```

Codex, OpenCode, Gemini CLI and Cursor read skills from `~/.agents/skills/`: copy them there instead.

## Do I need Asset Brain?

No. The skills call `ab.*` shortcuts from [Asset Brain](https://assetsbrain.gumroad.com/l/asset-brain), a paid
Blender add-on, and each of the three craft skills has a table, "Without the Asset Brain add-on", that maps every
shortcut to the plain Blender way. Without the add-on your agent does more of the work by hand.

What Asset Brain adds: one search box over the free libraries (Poly Haven, ambientCG, Sketchfab, Poly Pizza, the
Smithsonian and your own folders), imports at real-world size resting on the surface below, a filter that keeps
only licences that allow commercial use, a credits list written for you, and scene checks for floating props, bare
surfaces and sharp edges. It installs these same skills for the agents it finds on your computer.

## Licence

GPL-3.0-or-later, the same as the Asset Brain add-on. See [LICENSE](LICENSE).
