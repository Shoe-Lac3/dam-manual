# Material presets and layers

DAZ material presets (whole skins, eyes, makeup, tattoos, layered images) are stored in the library and applied to a figure from the Asset Library window. A preset changes only what it names, as in DAZ Studio.

## Storing presets

- In the Library tab, open **Import ▾** in the catalog list and choose **Store Material Presets…**, or use **Store Material Presets** in the sidebar's DAM tab, Assets panel.
- Pick one or more preset `.duf` files in Blender's file browser. Each becomes a library item, with the preset's own thumbnail.
- From the window, presets go into the catalog you selected. Otherwise they go into **Material Presets**.

Tiles of material presets carry a small tag:

| Tag | Meaning |
|---|---|
| **Layered** label | A DAZ layered image preset. It goes over the maps already there. |
| **LAYER** | Goes on as layers over what the figure has: makeup channel presets and extracted makeup. |
| **EXTRACT** | Paints makeup into a face or lips map. See [Makeup](makeup.md). |
| Green check | The preset is on the target figure. **×2** when it is on twice. |

## Applying a preset

Select the preset in the Library tab. The **Material Preset** box in the asset details has **Apply** and the options that fit this preset.

- **What it goes on:** the pinned figure's body when a figure is pinned in the Target menu, otherwise the active mesh or figure.
- **Only what the preset names changes.** A blush leaves the rest of the face alone.
- **Hierarchical presets** (a character's whole skin with eyes and mouth, or an outfit's materials) go on item by item: each mesh gets only the part of the preset that names it. With a garment active, the preset reaches the whole outfit. With a figure active, it reaches the eyes, mouth, lashes and brows, but never clothing the preset doesn't name.
- **Eye Refraction** stays on through an eye preset, even though DAZ's eye presets turn Thin Walled on.
- **Wrong figure:** a preset made for another figure is refused, because its surfaces and UVs differ. A Genesis 8 preset does go on Genesis 8.1: its Torso goes to Body and Head, and its maps read the Genesis 8 UV map. DAM adds both base UV maps when it imports a Genesis 8 or 8.1 figure.
- **Wrong shader:** an Iray Uber preset on a PBRSkin material is skipped. A PBRSkin preset that sets a surface's base colour rebuilds an Iray Uber material as PBRSkin, as DAZ does.
- **Surfaces sharing a material** (Ears in Face, Cornea in Eye Moisture): a surface the preset sets differently gets its own material. The message says "Own materials for surfaces the preset sets differently".
- **Materials linked from another blend** are left alone. Make them local first.
- **Materials DAM didn't build** (hand-made or from DAZ Importer) only get their maps swapped. Their settings stay.

## Options

The options are remembered in every blend and after a restart. **Ctrl+Z** takes back the apply, not the option.

| Option | Default | What it does | Shown for |
|---|---|---|---|
| **Keep Base Maps** | On | Puts the preset's layers over the maps the figure already has. The preset's own base map is left out. | Layered images and makeup |
| **Layers** (Replace / Stack) | Replace | What happens to layers an earlier preset put there. Needs Keep Base Maps on. | Layered images and makeup |
| **Both Channels** | Off | Puts a layered preset on both Diffuse Color and Translucency Color when it names only one. The other channel gets only the layers, over its own map. | Layered presets that name one of the two |
| **Textures Only** | Off | Swaps the preset's pictures and keeps every other setting. | Plain presets |
| **Rebuild Own Materials** | Off | Rebuilds a material DAM didn't make as PBRSkin or Iray Uber, from the preset. Only when the preset sets the whole surface. Greyed out while Textures Only is on. | Plain presets |

- **Keep Base Maps off** applies the preset as DAZ does: the vendor's base map replaces the figure's.
- **Whole character skins** never get Keep Base Maps or Layers. Their layered images are that character's face and replace what is there.
- **Textures Only** keeps a hand-tuned eye's colours and strengths. A map the preset clears stays. A PBRSkin preset's maps go onto an Iray Uber material through the channels both shaders have.
- **Rebuild Own Materials** keeps the old material as "*name* Old", with a fake user.

### Replace or Stack

DAM labels every layer with the preset that added it and the library catalog the preset is filed in.

- **Replace** takes out the newest apply from the same catalog and puts the new layers where those were. A liner tried after another liner replaces it and stays under a blush added later. Presets from other catalogs stack on top.
- **Stack** adds every apply on top, even the same preset again, as DAZ does.
- A preset in no catalog replaces only itself.
- The figure's own layers are never taken out.

!!! tip
    Sort presets into catalogs by kind (Eyeliner, Blush, Tattoos). Replace then swaps an eyeliner for another eyeliner whatever the vendor.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/preset_layers_restack.mp4" controls autoplay loop muted playsinline></video>
*Two makeup presets applied with Keep Base Maps, then restacked in Applied Presets.* -->

## Applied presets

Every preset on the figure is listed in two places:

- **The layer editor under the library grid.** Pick a tile with a green check. It shows that one preset.
- **The Applied Presets card** in the Materials tab. It lists every preset on the active item, top of the stack first. Click a name to open it.

Each row has:

| Control | What it does |
|---|---|
| **Opacity** | Scales all of the preset's layers. Each layer keeps the vendor's balance, so opacities you set by hand on single layers are overwritten. |
| **Strength** | For presets without layers (a lip gloss): blends numbers and colours between the settings before and after the preset. Switches, menus and maps keep the preset's state above 0. |
| **Tint** | A colour the preset's layers are multiplied by. White leaves them as painted. |
| **×** | **Remove Preset** (below). |

Opened, a preset shows one row per channel: picture, channel, materials, mix mode and opacity. The mix mode menu and single layers are explained in [Layered images](layered-images.md).

### Remove Preset

**×** removes the preset from the figure: every layer it added, and the settings and maps it changed.

- A setting you changed by hand since stays, and the message names it.
- Removing presets in any order ends where you started.
- A whole character skin keeps no record, so it can't be removed this way. It also clears the records of earlier presets on the materials it touches.

### Restacking

With two or more presets that have layers, drag a row by its **⠿** grip in the Applied Presets card. The top of the list is the top layer.

- The order is per preset, not per channel: Diffuse and Translucency layers always move together.
- Layers inside one preset keep the vendor's order.
- The layer editor in the Library tab can't restack.

## On a collapsed skin

Presets work on a skin made with [Collapse Skin to UDIM](skin-udim.md). Each surface's settings go where that surface reads them.

- A preset for a few surfaces gives those surfaces their own settings, only the ones it changed.
- A preset for every skin surface puts shared settings on Skin.
- In the Skin Settings grid of the Materials tab, **·** in a cell gives a surface its own copy of a setting (**Add Own Setting**), and **↺** sends own settings back to Skin (**Back to Skin**). See [The Materials tab](materials-tab.md).
- On a skin collapsed from Iray Uber materials, a whole PBRSkin skin preset converts the skin to PBRSkin first. A partial PBRSkin preset is skipped there, unless Textures Only is on.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| Apply is greyed out | Make a mesh or figure active in Blender, or pin a figure. |
| "... wasn't applied: ... the preset is for ..." | The preset is for another figure. Pick the version for this figure. |
| "Skipped ... preset on ..." | The material uses another shader. Turn on **Textures Only** to bring over just the maps, or [convert to PBRSkin](pbrskin.md). |
| "Left linked materials as they are" | Make the material local, then apply again. |
| Keep Base Maps and Layers aren't shown | The preset is a whole skin or has no layers. |
| A makeup preset replaced the face map | Turn **Keep Base Maps** on, or run [Extract Makeup Layers](makeup.md) on it first. |
| "... images not found" | The preset's maps aren't in your DAZ content library. Install the product. |
