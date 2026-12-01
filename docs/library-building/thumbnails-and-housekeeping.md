# Thumbnails and housekeeping

Each library item keeps a picture, and the library window draws labels over it so you can tell kinds and generations apart at a glance. This page covers those labels, changing a thumbnail, deleting items, and converting an older library.

## Thumbnail labels

| Label | Where | Shows |
|---|---|---|
| **Type plate** | Top right | The item's kind: Figure, Wardrobe, Hair, Environment, Prop, World, Pose, Expression, Material, Layered, Shell or Morphs |
| **Generation** | Bottom left | **G8**, **G9** or **G8 + G9** |
| **MORPH** tag | Bottom right | A pose that sets a morph with its own file (see [Poses](poses.md)) |

- Each family of kinds has its own colour: figures; wardrobe and hair; environments, props and worlds; poses and expressions; materials, layered images, shells and morph sets.
- Labels are drawn by the window, not baked into the picture. Changing their look never touches your stored pictures.
- **The generation label follows the item.** It reads **G8 + G9** as soon as a second version is added. Environments and worlds have none.
- Items of kinds outside that list (such as plain Assets or Actions) have no type plate.

### Changing their look

Open the Asset Library window's **Settings** tab. Its **Thumbnail Labels** page has a live preview and these sections:

| Section | What you set |
|---|---|
| **Family Colours** | The colour of each family |
| **Label Text** | The word shown for each kind, and its family |
| **Tags** | Text, colour and size of the MORPH and other tags |
| **Generation** | Whether the generation label shows, and its colour |
| **Text** | Font, text colour and size |
| **Plate**, **Plate Shadow**, **Text Shadow** | The plate's size and the shadows under the plate and the text |

- **Apply** puts the new look on the library's thumbnails.
- **Undo** and **Redo** step through your changes; **Revert** goes back to the applied look; **Defaults** goes back to DAM's own look.
- Each section has a **Reset** for just that section.

## Replace Thumbnail

Right-click an asset in the Library tab and choose **Replace Thumbnail…**.

- Windows' Open dialog starts in the folder of the item's DAZ file.
- Pick any image. DAM scales it and uses it as the item's thumbnail.
- Blender's own Asset Browser shows the new picture too.

**Reveal DUF in Explorer**, on the same menu, opens the folder of the DAZ file the item came from, with the file selected.

## Delete from Library

Select one or more assets in the Library tab, then:

- click **Delete from Library** in the asset details, or
- right-click and choose **Delete from Library**, or
- press ++delete++.

A dialog lists what will go. Click **Delete** to confirm.

!!! warning
    Deleting can't be undone. It removes the item's file and picture, its other generation's version, and the parts of an outfit or environment. ++ctrl+z++ in Blender doesn't bring it back. Your DAZ content library isn't touched.

**Delete Catalog** (right-click a catalog in the tree) deletes only the catalog. Its assets move to **Unassigned**.

## Convert Library

An older DAM library kept every asset in one large blend. Convert Library gives each asset its own file, as DAM's library needs. While a library is still one blend:

- the sidebar's DAM tab, **Assets** panel, says "The library is still one blend" and shows **Convert Library**;
- the Asset Library window says to use Convert Library in Blender's DAM tab, and lists nothing.

Click **Convert Library** once. A background Blender writes every asset out to its own file.

- When every asset converts, the old blend is kept in the asset folder, renamed `daz_assets.blend.before_split`, and DAM no longer reads it. Delete it yourself once you're happy.
- If some assets fail, the report names them and the old blend is left in place.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "This library is still one blend" | Use **Convert Library** in the sidebar's DAM tab, Assets panel. |
| "The asset folder has no daz_assets.blend to convert" | The library is already converted. |
| "Converted N assets, M failed" | The old blend is left in place. Check the named assets. |
| "Thumbnail unchanged" | The Open dialog was cancelled. |
| A label covers part of a thumbnail you need to see | Make it smaller in **Settings > Thumbnail Labels**. The generation label can also be turned off there. |
