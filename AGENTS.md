# Microwave: notes for AI agents

An assembly of separate objects that follow one control object. The pieces come from other repositories. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Microwave.json` | The recipe: every setting, part and position. **This is the master** |
| `Microwave.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, its settings, and which other repositories it needs |

## What to rely on

- **Origin:** the **Microwave** empty is under the middle, at the bottom of the feet. The door faces -Y.
- **Pieces:** `Microwave, <part>`, such as `Microwave, door`, `Microwave, digits` and `Microwave, turntable plate`.
- **To animate it,** key **Door open** and **Plate turned** on the empty.
- **Food** goes on the plate, 48.6 mm up, at X = -54.5 mm and Y = 4 mm.
- **On top of something,** put its height in **Above the floor**, so that the cord reaches the floor.

## Known traps

- **The case doesn't use Metal sheet or Metal strap.** They are made for forged iron, and used hundreds of times as many faces here.
- **The mesh, digits and printing are open on purpose,** so those pieces have `"open": true`.
- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.
- **Unused pieces are hidden, not deleted.** In `Microwave.blend`, drivers set `hide_render` and `hide_viewport`.

## Change it

Edit `Microwave.json`, then follow the shared guide. Check the smallest and largest sizes, with the door shut and open.
