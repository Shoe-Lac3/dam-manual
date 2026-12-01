# Store Selected

Save what you've imported into Blender as a library asset. Use it for figures, clothing, hair, props and environments that are already in your scene, set up the way you want them.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/store_selected.mp4" controls autoplay loop muted playsinline></video>
*Store Selected: a hair imported with DAZ Importer goes into the Hair catalog.* -->

## Where to find it

- **Store Selected…** in the Asset Library window's Library tab, at the right of the top bar.
- **Store Selected** in the 3D Viewport sidebar, DAM tab, **Assets** panel.

Both open the same kind of dialog. The window's version starts on the catalog you're browsing.

## Storing

1. Select what you want to store. Selecting a figure's armature or any of its meshes is enough: everything that belongs to it comes along.
2. Click **Store Selected**.
3. Pick a **Catalog**. Leave it on **Unassigned** to sort it later.
4. Click **Store** (or **OK** in the sidebar dialog).

The window's dialog lists each asset it will make, with its kind and how many objects it holds.

## What becomes one asset

| Selection | Stored as |
|---|---|
| A rig with its meshes (figure, clothing, hair with bones) | One collection holding the rig and everything it carries |
| A loose object (a prop with no rig) | One object |
| A DAZ scene or environment | Its whole collection, with instances and hierarchy kept (see below) |

- **Store Whole Collection** shows when the selection comes from a DAZ scene or environment file. It's on by default. Turn it off to store the selected pieces as separate assets.
- **One Asset** shows when the selection makes more than one asset. Tick it to store them together as one asset, for example an outfit sold as loose pieces with no outfit file. Its thumbnail comes from the active item.

## What's stored with it

- **The thumbnail** is the DAZ picture beside the item's file. The larger picture is used when the product has one.
- **The kind** (Wardrobe, Hair, Prop and so on) comes from the DAZ file and its content folder. It decides the label on the tile.
- **Texture sets** the item has are stored with it.
- **Your scene isn't changed.** Store has no undo step because there's nothing to undo.

## Already in the library

When the selection was stored before, the dialog is titled **Already in the Library** and says which catalog the stored copy is in.

| Choice | What it does |
|---|---|
| **Overwrite** | Replaces the stored asset. It keeps its catalog. |
| **Store as New** | Keeps the stored asset and adds this one beside it. |

If the selection is the other generation of a stored product, the dialog offers **Add Version** instead. See [G8 and G9 versions](g8-and-g9.md).

## Kinds of library items

Every item in the library has a kind. The Library tab's Type menu filters by it, and the tile's label shows it.

| Kind | What it is | How it gets in |
|---|---|---|
| **Figure** | A DAZ figure or character | Store Selected |
| **Wardrobe** | Clothing, shoes, accessories, whole outfits | Store Selected, Send to DAM Library |
| **Hair** | Hair | Store Selected, Send to DAM Library |
| **Prop** | A single prop | Store Selected, Send to DAM Library |
| **Environment** | A DAZ scene or set, often with its props as parts | Store Selected, Send to DAM Library |
| **Asset** | Anything else you store | Store Selected |
| **Pose** | A pose or expression preset | [Import DAZ Poses](poses.md), Send to DAM Library |
| **Material** | A material preset | [Store Material Presets](presets-shells-skies.md), Send to DAM Library |
| **Shell** | A shell product with its presets | [Store Shells](presets-shells-skies.md), Send to DAM Library |
| **World** | A sky from DAZ render presets | [Store Sky Presets](presets-shells-skies.md), Send to DAM Library |
| **Morphs** | A morph set | See [Figures and morphs](../figures/index.md) |

!!! note
    Store Selected stores an outfit or an environment as it is in your scene. To store a whole product as one item with its pieces as parts, send it from DAZ instead. See [Outfits and environments](outfits-and-environments.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Choose an asset folder in the add-on preferences" | Set the asset folder in DAM's preferences. |
| "Set up the asset library before storing" | The asset folder doesn't exist. Check the path in DAM's preferences. |
| "Select objects to store" | Nothing is selected in Blender. |
| A prop from a set was stored with the whole room | Turn off **Store Whole Collection**. |
| The thumbnail is wrong or missing | Use **Replace Thumbnail…** (see [Thumbnails and housekeeping](thumbnails-and-housekeeping.md)). |
