# Material presets, shells and skies

DAZ material presets, shell products and render presets are stored straight from their files, with nothing imported into your scene. This page covers getting them into the library. Applying them is covered in [Materials and skin](../materials/index.md) and [Scenes, skies and lights](../scenes/index.md).

## Where to find the buttons

| Button | Sidebar, DAM tab, Assets panel | Asset Library window, catalog tree's **Import ▾** |
|---|---|---|
| **Store Material Presets** | Yes | Yes |
| **Store Sky Presets** | Yes | Yes |
| **Store Shells** | | Yes |

Each opens Blender's file browser with a **Catalog** field. From the window, the field starts on the catalog you're browsing.

!!! tip
    The file browser lists the presets' pictures too. Pick a picture and DAM stores the preset beside it, so you can choose by thumbnail.

All three kinds can also be sent from DAZ or dropped on the library window. See [Sending from DAZ](sending-from-daz.md).

## Material presets

Skins, makeup, eyes and layered images.

1. Click **Store Material Presets**.
2. Select the preset files. You can pick many at once.
3. Set **Catalog**, or leave it empty for **Material Presets**.

- **The thumbnail** is the preset's DAZ picture.
- **The tooltip** of the stored preset lists the surfaces and settings it changes.
- **Layered image presets** are tagged **Layered Image** and labelled **Layered** on their tile.
- **Storing a preset again** replaces it in place. With the Catalog field empty, it keeps its catalog.

!!! note
    DAM stores the preset's settings, not its textures. The maps are read from your DAZ content library each time you apply it, so keep the product installed.

## Shells

Shell products put a layer over the skin, such as Breast Utilities 2 (BU2). Each product becomes one **Shell** item with all its presets inside.

1. Click **Import ▾ > Store Shells…** in the library window.
2. Pick any file of the product. BU2's script file works.
3. Set **Catalog**, or leave it empty for **Shells**.

- DAM finds the shell in the product's folder and gathers every preset aimed at it into the item.
- Sent from DAZ or dropped as a whole product folder, the shell and its presets make one item, not one per preset.
- Like material presets, the item points at the product's files, so keep the product installed.

!!! warning
    Clear wet-look shells, such as Ultimate Moisture Shell (USM), can be stored, but DAM can't put them on a skin yet. Applying one says so.

## Skies

DAZ render presets become **World** items: DAM keeps the environment map and its intensity.

1. Click **Store Sky Presets**.
2. Select the render presets.
3. Set **Catalog**, or leave it empty for **Worlds/***the presets' folder*.

- **Several resolutions become one sky.** Presets whose names differ only by a resolution ending ("- 2k", "- 4k", "- 8k") are stored as one sky with a resolution menu, when you store them together.
- **The maps aren't copied.** They stay in your DAZ content library.
- **Storing again** keeps the sky's saved settings and its catalog.
- DAZ's own sky rotation, tone mapping and dome modes aren't taken. You set those up in Blender.

### Sky thumbnails

Some vendors' sky pictures are mosaics that don't show the sky well. Select one or more skies in the Library tab, or a whole catalog of them. The asset details then have:

| Button | What it does |
|---|---|
| **Render Thumbnail** (or **Render N Thumbnails**) | Renders a chrome ball on the sky's own ground as its thumbnail, in a background Blender. The status line shows progress. |
| **Edit Thumbnail Scene…** | Opens the scene the thumbnails render from in a new Blender. Save it there, and later thumbnails use it. |

Each sky renders as bright as it shows in Blender.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "no preset .duf beside it" | You picked a picture with no preset file next to it. |
| "no shell .duf found beside it" | The file you picked isn't part of a shell product. Pick a file from the product's own folder. |
| "is a clear shell (a wet look): these aren't supported yet" | Wet-look shells can't be applied yet. |
| Sky resolutions became separate skies | Store all the resolutions in one go. |
