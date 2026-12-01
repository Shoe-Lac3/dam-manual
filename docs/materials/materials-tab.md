# The Materials tab

The Asset Library window's **Materials** tab works on whatever is active in Blender. It shows a card for each tool that has something to show:

| Card | Shown when |
|---|---|
| **Skin Settings** | The active figure has a [collapsed skin](skin-udim.md). |
| Shell grids | The collapsed skin has shell layers. See [Shells](shells.md). |
| **Material Settings** | The active mesh has DAM materials. |
| **Texture Sets** | The active object is an asset with a DAZ file. |
| **Applied Presets** | Presets or sets were applied to the active item. See [Material presets and layers](presets-and-layers.md). |
| **Fast Card Opacity** | Only in a Blender build that has it. See [Hair cards](hair-cards.md). |

Click a card's title to close it to one line.

## Texture Sets

Texture sets are the material presets a product ships for one item, such as the colours of a dress or a hair. They apply to clothing, hair and props. Figures take [material presets](presets-and-layers.md) instead.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/texture_sets_apply.mp4" controls autoplay loop muted playsinline></video>
*Loading a product's texture sets and double-clicking through the colours.* -->

### Loading sets

Click the folder icon (**Load Texture Sets**) on the card's title line. Blender's file browser opens. Pick the product's material preset `.duf` files, or their thumbnails, and confirm.

- Each set becomes a picture card. Names drop the words all the sets share, so "Dress 01 Blonde" shows as "01 Blonde".
- When an asset has several items (a hair and its clips, two chopsticks), each gets a row. Items listing the same sets share one row, and applying a set reaches all of them.
- The active item's row is marked.

### Applying and sorting

| Action | What it does |
|---|---|
| Double-click a card | Applies the set. |
| Click, ++ctrl++-click, ++shift++-click | Selects one or several cards. |
| Right-click a card | **Apply**, **Rename**, **Remove**. |
| × on a card (on hover) | Takes the set off the asset's list. |
| Drag cards onto a category | Moves them into it. |

Sets are sorted into groups by the surfaces they change, so a shoe's colours and its heel's metals sit apart.

- **+** (New Category) after the first group's name makes a category from the selected sets. Type its name.
- Double-click a group's name to rename it. Renaming an automatic group turns it into a category.
- Right-click a group for **Rename** and **Remove Category**. Its sets go back to their automatic groups.
- **Auto Sort** removes your categories and sorts everything again. Renamed cards keep their names.
- The arrow before a group's name closes and opens it.

**Rename** on a card changes only the name shown. Clear the name to get the file's own name back.

A set marked **LIE** is a layered image: it goes over the maps already there, such as a stain over a fabric colour. A green check shows that its layers are on the item. See [Layered images](layered-images.md).

### What an apply tells you

| Message | Meaning |
|---|---|
| "Updated N channels from …" | The set was applied. |
| "New shader on …" | The set brings another shader for that surface, so the material was rebuilt with it. |
| "Own material for …" | The set gives that surface different settings from the surfaces it shared a material with. |
| "N surfaces have no material slot" | The set names surfaces this mesh doesn't have. |
| "… kept DAZ Importer's shader, which only takes texture changes" | DAM couldn't build that material. Only its images changed. |
| "… is approximate: no translation yet for …" | See [Converting DAZ materials](converting-materials.md). |

## Push and Pull

When the library holds an asset stored from the same DAZ file, buttons at the right of the Texture Sets title line keep the two in step. They carry texture sets with their categories, painted vertex groups and Newton Cloth settings.

| Button | What it does |
|---|---|
| **Push** | Copies this item's sets, vertex groups and cloth settings to the library asset. |
| **Pull** | Replaces this item's with the library asset's. Vertex groups with the same name are overwritten. |
| **Synced** (greyed) | Both sides match. |

Only the button for the side that changed is shown. When both changed, both are shown, and each tooltip says what it replaces.

!!! tip
    Use **Push** after loading sets on an item you already fitted to a figure. Pull brings them into another blend without appending and fitting again.

The library's Info for an asset shows its stored sets as small read-only cards.

**Restore** on the same line puts a prop's original DAZ materials back. See [Restore DAZ Materials and slots](restore-and-slots.md).

## Skin Settings grid

The grid shows every setting of a collapsed skin, row by row, by DAZ section. The first column is **Skin**; the others are surfaces with their own settings, the active slot's surface, and any you add with **Show Surface…**.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/skin_grid_overrides.mp4" controls autoplay loop muted playsinline></video>
*Giving Face its own roughness in the Skin Settings grid, then sending it back to Skin.* -->

Each cell is a map square and a value. A surface owns each half on its own: Face can own its colour map and still follow Skin's colour.

| In a surface column | What it does |
|---|---|
| A dot (·) | The surface follows Skin. Click it to give the surface its own value, starting as Skin's. |
| ++backspace++ or ++ctrl+r++ over an own cell | Sends it back to Skin. Over a Skin cell, it resets to the shader's default. |
| ↺ in a column header | Sends all of that surface's own settings back. |
| ↺ N on a section row | Sends that section's own settings back (under Skin: on every surface). |
| – | Skin only: that setting can't differ per surface. Or the shader doesn't have it. |

- **Alt-drag** a number to move it by the same amount in every column. **Alt-click** an on/off, colour or menu (such as **SSS Method**) to set them all.
- Menu settings show as a button that opens their list of choices.
- With a map, the value shows as "× 0.800": it scales the map.
- Typed values can go past the slider's range, as in Blender.
- Dimmed cells change nothing right now, because a switch over them is off. Hover for the reason.
- Colours are linear, as in Blender. The swatch shows them in sRGB.
- **Own Settings Only**, the search box, and the picture size (S, M, L) are in the grid's toolbar.

### The map panel

Click a map square to open its panel beside the grid. It shows the picture, file, colour space and size, and which other settings read the same image ("Also read by …").

| Button | What it does |
|---|---|
| **Reveal in Explorer** | Shows the file. |
| **Replace…** | Picks a new picture in Blender's file browser. If other settings share the image, only this one gets the new picture. |
| **Replace Tile N…** | For a UDIM set: picks a new picture for that tile. |
| **Add Map…** | Gives a setting without a map one. |
| **Remove** | Unlinks the map. |
| **Give *surface* Its Own Map** | For a surface following Skin's map: gives it its own copy, which you can then replace. |

- **Replace Tile** never changes the old tile files, since other figures may read them. It writes a new set to the **UDIM Tiles** folder.
- Skin's whole UDIM set has no **Replace…**. Replace its tiles one by one.
- You can also drag pictures from Explorer onto the panel. A UDIM set takes several at once by the tile number in their names, such as `_1003`.
- A layered image shows its layers top first, each with a blend mode menu, an opacity slider and a remove button. See [Layered images](layered-images.md).

## Material Settings grid

The same kind of grid for the active mesh's other DAM materials: one column per material, in slot order. A collapsed skin's material isn't in it.

- Columns are whole materials, so there is no Skin column and nothing to follow. ++backspace++ resets a value to the shader's default.
- **Differences Only** shows just the rows where the materials differ.
- "(+N)" after a name means other meshes use that material too. Hover for their names.
- **≈** in amber marks an [approximate shader](converting-materials.md#shaders-dam-cant-fully-translate).
- Materials DAM didn't build, and linked ones, are left out. The grid's title line lists them after "not shown".

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Figures take Material Presets, not texture sets" | Use [material presets](presets-and-layers.md) on figures. |
| "Restore DAZ Materials first to load texture sets" | The prop's materials aren't DAZ's. Click **Restore** first. |
| "This object has no DAZ file to take texture sets" | The object didn't come from DAZ, or lost its DAZ record. |
| No Push or Pull button | The library has no asset stored from this item's DAZ file. |
| A setting shows – in a surface column | It feeds only Iray's volume. Turn [Surface SSS](converting-materials.md#surface-sss) on to set translucency per surface. |
