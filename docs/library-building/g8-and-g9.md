# G8 and G9 versions

Many products ship a Genesis 8 and a Genesis 9 version. DAM stores them as one library item with two versions, so the library shows one tile and picks the right version for the figure you fit to.

## How DAM pairs them

Two files are versions of one product when their paths differ only by:

- the Genesis 8 or Genesis 9 folder, and
- a generation ending on the name, such as G8, G8F, G9, G9F, "- G8" or "for Genesis 9".

DAM reads which generation each one is from its bones, so a file with no generation in its name still lands on the right side.

The tile's generation label then reads **G8 + G9**.

## Storing both versions

**From DAZ** ([Send to DAM Library or a drop](sending-from-daz.md)): send either file, or both. The other generation of an item already stored is added as its version. The status line says so, for example "SU Leather Shoes (G9 version)".

**With Store Selected:** import and store one version as usual. Then import the other version, select it and click **Store Selected**. The dialog says which item it adds to and offers:

| Choice | What it does |
|---|---|
| **Add Version** | Adds this generation to the stored item. |
| **Store as New** | Stores it as a separate item. |

Selecting both versions in one Store makes one item straight away.

- **The item is renamed** without its G8 or G9 ending when it gets its second version.
- **Storing a version again** replaces only that version.
- **The thumbnail and catalog** stay those of the first version stored.

## What you get when appending

| Button | Version used |
|---|---|
| **Append and Fit** | The one matching the selected figure's generation. Without a match, the item's first version. |
| **Append** | The one matching the active figure, else the first version. |

The report names the version, for example "SU Leather Shoes (G9)".

**Texture sets:** a version with no texture sets of its own uses the other version's.

## Poses

A pose's G8 and G9 files also become one item when you import them. See [Poses](poses.md).

## Limits

- Items already stored as two separate items aren't joined. Delete one and store it again as a version.
- **Delete from Library** removes both versions.
