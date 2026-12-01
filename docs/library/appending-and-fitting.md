# Appending and fitting

Bring an asset from the library into your scene. Clothing and hair can be fitted to a figure as they come in, much like loading a wearable onto a selected figure in DAZ Studio.

<video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/appen_fit_1.mp4" controls autoplay loop muted playsinline></video>
*Append and Fit: a shirt fitted to the figure.*

## Before you start

Pick the figure that assets should go to. There are two ways:

- **Select it in Blender.** Select the figure's armature or its body (or anything parented to it).
- **Pin it with the Target menu** in the Library tab's top bar. While a figure is pinned, everything goes to it, whatever is selected in Blender. Choose **Follow Active** to go back to using the selection.

!!! tip
    Pinning saves you from reselecting the figure every time you try on another asset.

## The three ways to add an asset

Select an asset in the Library tab. Its buttons are under **Add to Scene** in the asset details, on the right.

| Button | What it does | Shown for |
|---|---|---|
| **Append** | Adds the asset at the 3D cursor, unchanged. | Every asset |
| **Append and Fit** | Adds the asset and fits it to the figure. | Wardrobe, Hair and untyped assets |
| **Append and Attach** | Puts a prop in the figure's hand (or on another bone) and poses the grip. | Props that DAZ hangs on a bone, such as weapons and cups |

- **Double-click** a thumbnail to run its main button.
- **Right-click** a thumbnail for the same choices in a menu.
- If no figure is selected or pinned, Append and Fit and Append and Attach are greyed out.

Figures, props and environments only append, so they never get reshaped by mistake.

## Fit Options

The Fit Options sit under the buttons. They apply to Append and Fit and to the **Auto Fit** button in the sidebar.

| Option | Default | What it does |
|---|---|---|
| **Smooth Fit** | On | Evens out the fit away from the skin, so soles, heels and collars don't pick up the figure's fine detail. |
| **Transfer Shapekeys** | Off | Copies the figure's body and custom shape keys onto the fitted mesh, so it follows morphs you dial later. |
| **Deform Bones** | Off | Rebuilds the asset's armature from the figure's bones. Always on when fitting across generations. |
| **Surface Deform** | Off | Binds the fitted mesh to the body with a Surface Deform modifier. |
| **Shrinkwrap** | Off | Adds a Shrinkwrap modifier that pushes the mesh out of the body. |

- **Hair has its own set** of Fit Options. You can keep Smooth Fit off for hair and on for clothing without switching each time. When you select hair and clothing together, both sets are shown.
- **Your choices are remembered** in every blend and after a restart.
- **Ctrl+Z doesn't change them back.** Undo takes back the append, not the option.

!!! warning
    Leave **Shrinkwrap** off for shoes. It crumples the toes.

## What Append and Fit does

1. Fits the asset's shape to the figure, including the figure's current character shape.
2. Adds a **Subdivision Surface** modifier (level 1) if the asset doesn't have one.
3. Turns the figure's feet for heeled shoes, as DAZ does when it loads them.

Smooth Fit puts its smoothing on its own shape key, **Smooth Fit**. You can lower that key or paint a vertex group to limit where it applies.

**Across generations:** Genesis 8 Female garments fit onto Genesis 9 figures, and Genesis 9 garments fit onto Genesis 8 and 8.1 Female. Genesis 8 Male doesn't fit across generations yet.

**Figures it fits to:** Genesis 9, Genesis 8 and 8.1 Female, and Genesis 8 and 8.1 Male, including characters made from them and MHX rigs.

## Outfits

An outfit product is one library item, with each garment listed as a part.

- **Append and Fit** on the outfit fits the whole outfit.
- **Double-click a part** to fit just that garment.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/outfit_parts.mp4" controls autoplay loop muted playsinline></video>
*Fitting one garment from an outfit.* -->

## Geografts

A geograft is appended but not fitted. Select it, make the figure active and use **Merge Geograft**. See [Geografts](../figures/index.md).

## After fitting

The **Auto Fit** panel in the DAM sidebar tab has tools for meshes that are already fitted:

- **Smooth Fit** with **Strength** smooths a piece that still shows the body's detail. Raise Strength a little at a time. At 1 the mesh keeps its own shape almost fully but may sink a little into the skin, which a quick push sculpt fixes. Keep Strength at 0 for bodysuits and tights.
- **Transfer Shapekeys** copies the body's shape keys if you didn't turn it on before fitting.
- **Merge Rigs** moves the garment's bones into the figure's armature.

More in [Fitting clothing](../fitting/index.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| Append and Fit is greyed out | Select the figure, or pin it with the Target menu. |
| The Target button shows in the warning colour | The pinned figure isn't in this view layer or was renamed. Pick it again in the Target menu. |
| "Failed to auto-fit any assets" | The asset and figure may be a pair DAM can't fit yet, such as a Genesis 9 garment on Genesis 8 Male. The console says why. |
| Shoe toes look crumpled | Turn Shrinkwrap off and fit again. |
