# Auto Fit

Fit clothing, shoes or hair that is already in your scene, without going through the library window. Use it for items you imported yourself, or to fit the same garment again after changing the figure's shape.

The **Auto Fit** panel is in the 3D Viewport sidebar, **DAM** tab. It starts collapsed.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/auto_fit_sidebar.mp4" controls autoplay loop muted playsinline></video>
*Selecting a shirt, then the figure, and pressing Auto Fit.* -->

## Selecting what to fit

Auto Fit works like Blender's "selected to active":

1. Select the meshes to fit (clothing, shoes, hair). You can select several.
2. Select the figure last, so it is the active object. Its body mesh or its armature both work, or anything on its rig.
3. Press **Auto Fit** in the panel.

- The button names what it will fit: **Auto Fit: Shirt**, or **Auto Fit 3 Assets**.
- With more than one mesh, the panel lists the first few names below the buttons.
- With only the figure selected, the panel says **Also select the asset mesh(es) to fit**.
- While a batch runs, a **Batch Progress** box shows which mesh it is on.
- You must be in Object Mode.

Auto Fit uses the [Fit Options](../library/appending-and-fitting.md#fit-options) from the Asset Library window. Hair uses the hair set, everything else the clothing set.

## Supported figures

| Figure | Fits |
|---|---|
| Genesis 9 | Genesis 9 and Genesis 8 Female items |
| Genesis 8 and 8.1 Female | Genesis 8 Female and Genesis 9 items |
| Genesis 8 and 8.1 Male | Genesis 8 Male items |

- Characters made from these figures work, and so do MHX rigs.
- A body with a merged geograft still fits the same as before the merge.
- DAM reads the base figures from your DAZ content library. If a base figure or DAZ's clone morph for the other generation is missing, Auto Fit stops with "Couldn't read ... from your DAZ content folders".

## What Auto Fit does

- Fits the mesh's shape to the figure's current shape, keeping the mesh's own shape keys.
- Fits the item's own rig to the figure's bones and parents it to the figure's rig. Bones nothing uses are removed.
- Across generations, rebuilds the rig from the figure's bones (as **Deform Bones** does) and renames the item's weights to the figure's bones.
- With **Smooth Fit** on, puts the smoothing on a **Smooth Fit** shape key (see below).
- Then adds the extras ticked in the Fit Options: Shrinkwrap, Surface Deform, Transfer Shapekeys.

Two things only **Append and Fit** does: it adds a Subdivision Surface modifier, and it turns the figure's feet for heeled shoes. See [Shoes](shoes.md).

## Smooth Fit button and Strength

**Smooth Fit** in the panel smooths meshes that are already fitted. Select them, make the figure active, and press it. It works on garments DAZ fitted too, such as an outfit appended from an older scene.

The **Strength** slider beside it sets how far the smoothing reaches:

| Strength | Result |
|---|---|
| 0 (default) | The same smoothing as the Fit Option. The mesh still follows the skin closely. |
| Raised a little | Toe valleys, tendons and other fine body detail fade from the mesh. |
| 1 | The mesh keeps its own shape almost fully, but may sink a little into the skin. |

- Raise Strength a little at a time and press **Smooth Fit** again. Each press starts from the fit, not from the last smoothing.
- Fix a small spot under the skin with a push sculpt.
- Keep Strength at 0 for bodysuits, tights and stockings, which should follow the body.
- Strength is a DAM preference, so it is the same in every blend.
- Strength affects only the button. Auto Fit and Append and Fit always smooth at 0.

!!! note
    The button needs the mesh's DAZ file in your content library, and the mesh must have the same vertices as when it was imported. A mesh you added to or deleted from is skipped with a message.

## The Smooth Fit shape key

Both the Fit Option and the button put their smoothing on a shape key named **Smooth Fit**, set to 1. The basis keeps the plain fit.

- Lower the key's value to blend back toward the plain fit.
- Give the key a vertex group to limit where the smoothing applies.
- Pressing the button again replaces the key.

Parts the vendor marked as rigid in DAZ (rigidity groups, such as buckles, rivets and heel blocks) move as one piece and keep their shape.

## Other buttons in the panel

- **Transfer Shapekeys** and **Merge Rigs**: see [Merge Rigs and Transfer Shapekeys](merge-rigs-and-shape-keys.md).
- **Merge Geograft** and **Load Geograft Morphs**: see [Figures and morphs](../figures/index.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| The buttons are greyed out | Hover over them for the reason. Select the meshes to fit, then a Genesis 8 or 9 figure last, in Object Mode. |
| "Select the wearable these props hang on too" | You selected only buttons or other props that ride a garment. Select the garment too. See [Garment morphs and props](garment-morphs-and-props.md). |
| "Failed to auto-fit any assets" with a Genesis 9 item on Genesis 8 Male | That pairing isn't supported. |
| "changed since import" from Smooth Fit | The mesh was edited, so Smooth Fit can't compare it with its DAZ file. |
| "its DAZ geometry file wasn't found" | The item's product isn't in your DAZ content library. |
| A garment still shows the body's detail | Raise **Strength** a little and press **Smooth Fit**. |
