# Shells

A DAZ geometry shell is a copy of the skin pushed out a little, with its own material. Vendors use shells for nipple and skin detail, tattoos and wet looks. In Blender DAM doesn't add extra geometry: a shell is a second material mixed over the skin through its cutout mask.

DAM handles shells in two ways:

- **Shells that come with a figure** when you import it, such as a character's body shell.
- **Shell products from the library**, such as Breast Utilities 2, stored as one item with all their presets.

## Shells that come with a figure

When DAM imports a figure with an Iray Uber shell, each skin surface gets the shell after its own shader. In the Shader Editor it is a Mix Shader labelled **Shell**, mixed by the shell's cutout opacity and mask, with the shell's own UV map.

**After [Collapse Skin to UDIM](skin-udim.md)**, each shell becomes one layer over the Skin, under any decal:

- The shell shows only on the surfaces that had it. **On** is off on Skin and on for each shell surface, so new surfaces and merged geografts never show it.
- Settings that differ per surface become that surface's own. Cutout masks on different tiles become one UDIM set on the shell's UV map.
- The Materials tab shows a grid per shell under the Skin Settings, titled **Shell:** *name*, with the UV map it reads. Its first column, **All**, holds what every shell surface uses.
- **Replace** in that grid's map panel puts the new map on the shell's UV map.

Limits:

- Only Iray Uber shells are read. A surface whose shell uses another shader keeps DAZ Importer's material.
- Nails or eye socket joined into an existing collapsed skin don't bring their shells.

## Shell products in the library

### Storing

In the Library tab, open **Import ▾** and choose **Store Shells…**. Pick any file of the product, for example its `.dse` script. DAM finds the shell and all the material presets aimed at it.

- One library item per product, labelled **Shell**, in the selected catalog or **Shells**.
- The presets stay inside the item, sorted by the vendor's folders.

### Applying

Select the item. The **Shell** box in the asset details has **Apply**, which turns into **Remove** once the target figure wears the shell. The tile gets a green check then.

- **What it goes on:** the pinned figure, or the active figure.
- **Apply** sets the shell up as the product does (for Breast Utilities 2: copies the Body surface, adds the nipple maps, detail and transition mask).
- **On separate materials**, the shell is a Mix Shader labelled **Shell** on each surface it covers. It starts as a copy of the skin's settings with its own copies of the maps, so its presets never change the skin.
- **On a collapsed skin**, the shell becomes a column in the Materials tab's Skin Settings grid, with a tinted header. Everything the shell doesn't own follows the skin, live. A **Shell** section on top has its **Opacity** and mask. **·** gives the shell its own copy of any setting and **↺** gives it back.

!!! warning
    On a collapsed skin, shells need a PBRSkin skin. [Convert to PBRSkin](pbrskin.md) first if the skin is Iray Uber.

### The shell panel

Picking a Shell item opens a panel under the library grid. Drag its top edge to resize it.

| Part | What it does |
|---|---|
| Header | The item's name and the surfaces it is on, or "Not on the target figure". |
| **+** (Add Setting) | Gives the shell its own copy of another setting, starting as the skin's. Collapsed skins only. |
| **⟳** (Reset to Product) | Puts the shell on again as the product sets it up, undoing its presets and settings. |
| Picture cards | Vendor folders that swap maps (Nipples Type, Skin Type, Transition). Click a card to apply it. Hover for close-ups of its maps. |
| Sliders and colour pickers | Vendor folders that only change values (Detail Strength, Translucency, Specular). Set when you release. |
| Setting rows | On a collapsed skin: each setting the shell owns or the product varies, with its map square and value. Faint rows show the skin's value; change one to make it the shell's. **×** gives it back to the skin. |

- Clicking a card or moving a slider puts the shell on first if the figure doesn't wear it yet.
- Over a setting row, ++backspace++ or ++ctrl+r++ gives the setting back to the skin. On Opacity it resets to 1.
- A struck map square means the shell takes the skin's map off there.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/shell_panel.mp4" controls autoplay loop muted playsinline></video>
*Applying a shell product, then trying nipple types and detail strength in the shell panel.* -->

### Saved presets

On a collapsed skin you can keep your own shell looks. The **Presets** box at the bottom of the item's details lists them.

- Type a name and click **Save**. It needs the shell on the target figure.
- Click a preset to apply it. It puts the shell on first if needed.
- Double-click to rename, **×** to delete.
- A saved preset holds only what the shell owns, not the skin's values. It carries over to other characters, and the faint rows keep following each one's skin.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "... is for ..., not ..." | The item is for another figure generation. |
| "... is a clear shell (a wet look): these aren't supported yet" | Wet-look shells such as Ultimate Moisture Shell can't be applied yet. |
| "Shells on a collapsed Iray Uber skin aren't supported yet" | Convert the skin to PBRSkin first. |
| "... doesn't copy the skin, and only such shells go on a collapsed skin so far" | Apply it to a figure with separate materials instead. |
| "Saved presets go on a collapsed skin" | Collapse the skin first, or use the vendor's cards and sliders. |
| "This skin can't vary ... under the shell" | That setting stays the skin's. The message names what was left out. |
| "Couldn't find ... in the DAZ content library" | Install the product in DAZ. |
