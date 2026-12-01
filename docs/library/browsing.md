# Browsing, searching and catalogs

The Library tab shows every asset in the library as a thumbnail. Catalogs on the left sort them into folders, as in Blender's Asset Browser.

## Thumbnails

Each thumbnail can carry a few marks:

- **Type**, top right: Figure, Wardrobe, Hair, Prop, Pose, Expression, Material, Morphs and so on.
- **Generation**, bottom left: **G8**, **G9**, or **G8 + G9** when the asset holds both versions.
- **MORPH**, bottom right, on a pose that needs a sculpted morph of its own, such as a character's expression shapes.
- **LAYER**, bottom right, on a material preset that goes on as a layer over what the figure already has, such as makeup or a layered image.
- **EXTRACT**, bottom right, on a material preset with makeup painted into the face map. See [Asset details](asset-details.md).
- **A tick**, top left, on a layered material preset whose layers are on the active figure, and on a shell the figure wears. A number beside it says how many times it's on.

Hover over a thumbnail to see its name, type, catalog and description. Change the look of the labels in the **Settings** tab. See [Reference](../reference/index.md).

## Selecting

| Action | What it does |
|---|---|
| Click | Selects one asset and shows it in the details. |
| ++ctrl++ + click | Adds or removes one asset. |
| ++shift++ + click | Selects a range. |
| ++ctrl+a++ | Selects everything shown. |
| ++esc++, or a click on empty space | Selects nothing. |
| Double-click, or ++enter++ | Runs the asset's main button: Append, Append and Fit, Append and Attach, or Apply for presets. |
| ++f2++ | Renames the asset. |
| ++delete++ | Deletes the selected assets, after asking. |

## Search and the Type menu

Type in the search box at the top to filter the grid. ++ctrl+f++ jumps to it.

- It searches names, types, tags, descriptions and authors.
- With several words, an asset must match all of them, in any order.

The **Type** menu beside it shows one type of asset. ++ctrl++ + click (or ++shift++ + click) a type to show several; the menu stays open for the next one. **All Types** shows everything again.

Search, Type and the catalog work together: the grid shows only the assets that match all three.

## Catalogs

Click a catalog to show its assets. Two entries are always at the top:

- **All Assets**: the whole library.
- **Unassigned**: assets that aren't in any catalog.

The number on each row is how many assets it shows, sub-catalogs included (see [Finding unsorted assets](#finding-unsorted-assets)).

### Making and arranging catalogs

| To | Do this |
|---|---|
| Add a top-level catalog | Click **+** in the Catalogs header. |
| Add a catalog inside another | Hover the row and click its **+**, or right-click it and choose **New Catalog Inside**. The new catalog is called "Catalog" and its name is ready to type. |
| Rename a catalog | Double-click it, or right-click and choose **Rename**. ++enter++ keeps the name, ++esc++ cancels. |
| Put a catalog inside another | Drag it onto that catalog. |
| Make a catalog top level | Drag it onto **All Assets** or the empty space under the tree, or right-click it and choose **Move to Top Level**. |
| Delete a catalog | Right-click it and choose **Delete Catalog**. |

!!! note
    **Delete Catalog** also deletes its sub-catalogs. Their assets move to **Unassigned**. No asset is deleted.

A slash can't be used in a catalog name. DAM turns it into a dash.

### Sorting assets into catalogs

- **Drag** thumbnails onto a catalog to move them there. Select several first to move them together.
- **Drag** them onto **Unassigned**, or right-click and choose **Move to Unassigned**, to take them out of their catalog.

The asset details show the catalog an asset is in, beside its type.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/sort_into_catalogs.mp4" controls autoplay loop muted playsinline></video>
*Making a catalog, nesting it and dragging assets into it.* -->

### Finding unsorted assets

The **☰** button in the Catalogs header has **Top Levels Show Sub-Catalog Assets**, on by default.

- **On:** a top-level catalog shows its own assets and those of every catalog inside it, as in Blender.
- **Off:** a top-level catalog shows only the assets filed directly in it. Those are the ones you haven't sorted into a sub-catalog yet.

Catalogs deeper down always show their sub-catalogs' assets.

### Adding to a catalog

The **Import** menu in the Catalogs header stores DAZ presets straight into the catalog you've selected: **Import Poses…**, **Store Material Presets…**, **Store Sky Presets…** and **Store Shells…**. You can also drop DAZ files on a catalog to store them there. See [Building the library](../library-building/index.md).

## The right-click menu

Right-click a thumbnail for these choices. With several assets selected, some apply to one asset only and are left out.

| Choice | What it does |
|---|---|
| **Append**, **Append and Fit**, **Append and Attach**, **Apply** | The same as the buttons in the asset details. See [Appending and fitting](appending-and-fitting.md). |
| **Rename** | Puts the cursor in the name field of the asset details. Type the new name and press ++enter++. |
| **Reveal DUF in Explorer** | Opens the folder of the DAZ file the asset came from, with the file selected. Shown only when DAM knows the file. |
| **Replace Thumbnail…** | Picks an image file as the asset's thumbnail. The file dialog opens in the DAZ file's folder. |
| **Move to Unassigned** | Takes the selected assets out of their catalog. |
| **Delete from Library** | Deletes the selected assets, after asking. |

!!! warning
    **Delete from Library** removes the asset from the library for good, with its thumbnail, every version and every part. ++ctrl+z++ doesn't bring it back.

Replace Thumbnail takes PNG, JPG, BMP, TGA, TIFF and WebP images.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Nothing matches" | Clear the search, set the Type menu to **All Types**, or click **All Assets**. |
| "Nothing unsorted here" | Every asset in this top-level catalog is in a sub-catalog. Turn **Top Levels Show Sub-Catalog Assets** back on to see them. |
| "DUF file not found" | The DAZ file isn't where it was when the asset was stored. |
| "*name* already exists" when moving a catalog | The target already has a catalog with that name. Rename one first. |
| A catalog won't drop onto another | You can't put a catalog inside itself or one of its own sub-catalogs. |
