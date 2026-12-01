# Hair cards: Fast Card Opacity

DAZ hair is mostly cards: layers of flat strips with a cutout map. In Cycles, every ray that crosses a card runs the whole shader, even on the empty parts, so hair that fills the frame renders slowly.

**Fast Card Opacity** lets Cycles skip the empty parts of marked cards while it traces. Hair renders much faster, with practically the same image.

!!! note
    Fast Card Opacity needs a Blender build that has it, and GPU rendering with OptiX. In other builds the card doesn't show.

## Turn it on

The **Fast Card Opacity** card is the last one in the Asset Library window's **Materials** tab.

1. Click **Off** to switch it **On** for the scene. DAM never turns it on by itself.
2. Check that the hair's materials are marked (highlighted). Mark them if not.
3. Render on the GPU with OptiX.

| Control | What it does |
|---|---|
| **On** / **Off** | The scene's switch. Affects only marked materials. |
| **Mark All Hair** | Marks every hair asset's materials that can use it. |
| **Clear All** | Unmarks every material listed. |
| A material's button | Marks or unmarks that material. |

The card lists every hair asset in the view layer, then the active mesh (with only its materials that have a cutout map). If the active device isn't OptiX, the card says "Needs GPU rendering with OptiX (Preferences > System)".

## Which materials are marked

- **Hair assets** imported with DAM materials are marked at import.
- **Hair in a whole DAZ scene import** isn't typed as hair, so it isn't marked. Select it and mark it on the card.
- **Earlier scenes** have no marks until you mark them on the card.

## What a material needs

Fast Card Opacity treats the cutout map as the material's whole opacity for shadows. So it only takes materials where that is true. A material that can't use it is greyed out; hover for the reason.

| Reason shown | What it means |
|---|---|
| Not a DAM Uber material | Only DAM's Iray Uber materials can use it. |
| More than one Uber | The material holds several shaders. |
| No cutout map | Nothing to skip. |
| Shells or decals over the Uber | Something sits between the shader and the Material Output. |
| Cutout Opacity below 1 | The card is partly see-through everywhere. |
| Has refraction | Glass would cast the wrong shadows. |
| Cutout isn't a plain image | The cutout passes through other nodes first. |
| UDIM or generated cutout | The cutout must be a plain image file. |
| Mapping on the cutout's UVs | The cutout must read the UV map directly. |

## Transparent bounces

Imports with DAM materials raise **Light Paths > Max Bounces > Transparent** to at least 64, so layered cards don't leave dark patches in shadows. Marked materials no longer use transparent bounces with Fast Card Opacity on, so for them the setting doesn't matter. Keep it for everything else: glass, shells, cards with Cutout Opacity below 1, and CPU renders.

## If something goes wrong

| Problem | What to do |
|---|---|
| No Fast Card Opacity card | This Blender build doesn't have it. |
| A hair material is greyed out | Hover it for the reason in the table above. |
| Hair renders no faster | Check the switch is **On**, the materials are marked, and the render uses OptiX. |
| "No hair assets in the scene" | The hair was imported as part of a scene. Make its mesh active and mark it there. |
