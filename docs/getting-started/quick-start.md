# Quick start

From a DAZ product to a figure wearing it in Blender. This assumes DAM is [installed](installing.md), the asset folder is set, and DAZ Importer's content folders point at your DAZ library.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/quick_start.mp4" controls autoplay loop muted playsinline></video>
*From DAZ to Blender: a shirt sent from DAZ Studio, then fitted to a Genesis 9 figure.* -->

## 1. Bring in a figure

Pick one:

- **Your own character:** in the DAM sidebar tab, **Assets** panel, click **Import DUF** and pick the character's `.duf`.
- **A base figure:** in the **Figure** panel, use **Add Figure** and choose Genesis 9, Genesis 8.1 Female or Genesis 8.1 Male.

!!! tip
    Store the figure with **Store Selected** once it's set up. Next time, append it from the library instead of importing again.

## 2. Put the product in the library

Pick one:

| Route | How |
|---|---|
| **From DAZ Studio** | Select the product's items in Smart Content or the Content Library and choose **Send to DAM Library**. Needs DAM Link set up in DAZ once, see [Building the library](../library-building/index.md). |
| **Drop the files** | Drag the product's `.duf` files (or its folder) from Explorer onto the Asset Library window. |
| **Import it first** | **Import DUF** the item, select it, then **Store Selected** in the sidebar or the window. |

Sending and dropping both store in the background. Blender stays free while it works:

- The window's footer shows "Storing *file* (1 of 3)" with a progress bar.
- Each item lands in its type's catalog (Clothes, Hair, Props), or in the catalog selected in the window when it fits there.
- Figures and character presets aren't taken this way. Bring those in with Import DUF, as in step 1.

## 3. Pick the figure

Open the Asset Library window with the **Assets** button at the right of Blender's top bar. Then either:

- select the figure (its armature or its body) in Blender, or
- choose it in the **Target** menu in the Library tab's top bar.

## 4. Append and Fit

1. In the Library tab, click the garment.
2. In the asset details on the right, check the **Fit Options**. The defaults suit most clothing.
3. Click **Append and Fit**, or double-click the thumbnail.

The garment comes in fitted to the figure's current shape, with a Subdivision Surface modifier. Heeled shoes also set the figure's feet.

Took the wrong one? Press ++ctrl+z++ in the window. It runs Blender's Undo.

More on this in [Appending and fitting](../library/appending-and-fitting.md).

## Where to go next

- [A tour of DAM](tour.md): what else is in the sidebar and the window.
- [Fitting clothing](../fitting/index.md): Auto Fit and Smooth Fit for fixing a fit.
- [Figures and morphs](../figures/index.md): morph sliders, standard morphs and HD detail.
- [Materials and skin](../materials/index.md): texture sets and skin.
