# Collapse Skin to UDIM

A DAZ figure arrives with one material per skin surface: Torso or Body, Face, Lips, Ears, Head, Arms, Legs, the nails and EyeSocket. **Collapse Skin to UDIM** turns them into one **Skin** material that reads UDIM tiles. Each surface keeps the settings where it differs.

Why collapse:

- One place to change the whole skin's look, such as its specular or translucency.
- No seams where two skin materials meet, such as at the lip line and the edge of the head, where Cycles can draw a faint line.
- Material presets, makeup and shells then work on the whole skin.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/collapse_skin_udim.mp4" controls autoplay loop muted playsinline></video>
*Collapse Skin to UDIM: the figure's skin slots become one Skin material.* -->

## Before you start

- Set the **Asset Folder** in DAM's preferences. The tile files are written to its **UDIM Tiles** subfolder.
- Be in Object Mode.
- Make the figure's body mesh active.

## Collapse

1. Open Material Properties > **DAM**.
2. Click **Collapse Skin to UDIM**.
3. Check the options and click **Collapse**.

| Option | Default | What it does |
|---|---|---|
| **Join Eye Surfaces** | On | Genesis 8 and 8.1 only. Cornea takes the EyeMoisture material, and Pupils and Sclera take the Irises material, replacing their own settings. |
| **Prune Identical Slots** | On | Merges slots that share the same shader and values. |
| **Rename Materials** | On | Names the materials after the armature and the surface, such as "Genesis 9 Face". |
| **Overwrite Existing** | Off | Replaces tile files already in the folder. |

The options also run on a skin that is already collapsed.

## What you get

- **One Skin material** for every skin surface. Its shader (PBRSkin, Iray Uber or whatever the skin used) sits inside a group named "*figure* Skin".
- **UDIM image sets** for each map, one tile per UV tile, like the maps in DAZ but read as one image.
- **Per-surface settings.** Where a surface differed from the main surface (Face's own roughness, a Lips colour, a layered image on Face), it keeps that setting as its own. Everything else follows Skin.
- **Separate materials stay separate:** mouth, teeth and eyes, and any skin surface whose shader isn't the main surface's.

In the node editor, the skin group's node has a **Skin** panel with the shader's inputs, and one panel per surface holding just that surface's own settings. All panels start closed. Editing is easier in the window's [Skin Settings grid](materials-tab.md#skin-settings-grid).

**Genesis 9 eyes** are their own mesh and aren't touched.

## Mixed UV sets

Some characters set a different UV set on some surfaces, such as Genesis 8 maps on a Genesis 8.1 head. Collapse picks the UV map every skin surface fits, numbers the tiles on it and makes it the mesh's active and render UV map. The status bar says when it changed the UV map.

When no UV map fits every surface, it takes the one that moves the misfits least and warns "… use another UV layout than …; their maps will be placed differently".

## Collapsing again

Running Collapse on a collapsed skin:

- Joins skin surfaces that are still on their own material (for example nails that were left out) into Skin, each with its own settings where it differs.
- Otherwise says the skin is already one UDIM material.

!!! warning
    With **Overwrite Existing** off, tile files already in the folder are kept, even ones written by an earlier Collapse of another character or UV set. If the skin's maps changed since, turn it on.

## Per-surface settings

A surface can own single settings, not whole sections. Its own setting overrides Skin on that surface's faces. The rest follows Skin.

- Change them in the window's [Skin Settings grid](materials-tab.md#skin-settings-grid): give a surface its own value, edit it, or send it back to Skin.
- A setting that ends up equal to Skin's goes back to Skin by itself after a preset.
- Settings that only feed Iray's volume are Skin only. With [Surface SSS](converting-materials.md#surface-sss) on, translucency and SSS settings can be per surface too.
- Own settings have hard edges at the surface borders, like separate materials in DAZ.
- Faces of a merged geograft have no surface of their own and use Skin.

A surface you merged into the Skin slot by hand after collapsing (nails that were Iray Uber, say) shows in the grid's **Show Surface…** menu. Its first own setting makes it a surface of the skin.

## After collapsing

- [Material presets](presets-and-layers.md) apply to the collapsed skin: each surface's settings go where that surface reads them.
- **Convert to PBRSkin** turns a collapsed Iray Uber skin into PBRSkin. See [Convert to PBRSkin](pbrskin.md).
- **Rebuild Original Slots** gives each surface its own slot again, all holding the one Skin material. See [Restore DAZ Materials and slots](restore-and-slots.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Set the Asset Folder in DAM's preferences first" | Set it in DAM's preferences. |
| "Skin surfaces already share a material across tiles. Rebuild the original slots first" | Click **Rebuild Original Slots**, then collapse. |
| "This mesh has no UV map" | The mesh lost its UVs. Re-import the figure. |
| "These skin surfaces have no image maps to convert" | The skin has no maps; there is nothing to put on tiles. |
| "… has no UV tile in the UDIM range and stays its own material" | That surface's UVs are outside the tiles. It keeps its own material. |
| "… uses …, not …, and stays its own material" | That surface has another shader. Expected. |
| A surface shows the wrong part of a map after collapsing | Tile files from an earlier collapse were kept. Undo the collapse with ++ctrl+z++ and collapse again with **Overwrite Existing** on. |
