# Outfits and environments

A DAZ outfit or environment product is stored as one library item. The whole outfit or set is the item itself, and each garment or prop is a part you can add on its own. This keeps the library to one tile per product instead of dozens.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/environment_parts.mp4" controls autoplay loop muted playsinline></video>
*An environment's parts panel: double-clicking a prop puts it at the 3D cursor.* -->

## Getting them in

Outfits and environments become items with parts only when they come in through [Send to DAM Library or a drop on the library window](sending-from-daz.md). Send the whole product folder's files, or the parts listed below.

| You send | You get |
|---|---|
| An outfit's full-outfit file | The outfit, with every garment as a part |
| Two or more garments of one outfit | The whole outfit, the same as above |
| One garment on its own | A Wardrobe item of its own |
| An environment's scene or set file | The set, with its props as parts |
| A prop on its own | A Prop item of its own |
| A camera preset on its own | Nothing: it's stored with its environment |

- A garment or prop sent alone is refused if a stored outfit or set already has it as a part ("already a part of …").
- [Store Selected](store-selected.md) stores an outfit or environment as it is in your scene, with no parts.

## Outfits

- **The item is named** after the product folder.
- **The whole** is the product's full-outfit file. If the product has none, it's every garment loaded together.
- **Parts** are the product's garment files.
- **Pieces only the full outfit has** (horns, a tail, wings) are parts too, named after their object, with no picture.
- **Other full-outfit files** of the product, such as colour or style variants, are parts as well.
- A garment's own pose, such as a heeled shoe's foot pose, is kept with its part.

!!! note
    Geometry shells sold as separate files (rivets, for example) can't be parts. DAZ Importer loads nothing from them on their own.

## Environments

- **The item is named** after the product.
- **Cameras** stay in the set. The dome and render settings don't come along.
- **A set with no cameras** gets the product's camera presets added to it.
- **Lights On/Off, emissive and render presets** of the product stay separate. Send them on their own; render presets become [skies](presets-shells-skies.md).
- **Parts** are the product's prop files, including props and prop groups the set itself doesn't place.

## Using the parts

Select the item in the Library tab. A parts panel opens under the grid, with a tile for each part.

| Action | Outfit | Environment |
|---|---|---|
| Click a part | Makes it the active part, and the asset details' Texture Sets show only that part's. Click again to clear it. | The same |
| Double-click a part | Appends it and fits it to the selected figure | Appends it at the 3D cursor, upright |
| The item's own Append and Fit or Append | Fits the whole outfit | Appends the whole set |

An environment's panel also has **Append Whole Set**, which appends the set with its cameras. A prop added from the panel brings only its own objects, not the room it sits in.

More on appending in [Appending and fitting](../library/appending-and-fitting.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "already a part of …" | That garment or prop is already a part of a stored item. Add it from the item's parts panel. |
| An outfit shows as several items | Its garments were stored one at a time. Send the whole product again to group it. |
| A camera preset was skipped | Send it with its environment. |
