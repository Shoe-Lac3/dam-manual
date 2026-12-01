# A tour of DAM

DAM lives in three places: the **DAM** tab in the 3D Viewport sidebar, the **Asset Library window**, and a **DAM** panel in Material Properties. This page shows what's where. Each chapter of the manual covers the tools in detail.

## The DAM sidebar tab

Press ++n++ in the 3D Viewport and pick the **DAM** tab. Its panels, top to bottom:

### Assets

Getting DAZ content in and out.

| Button | What it does |
|---|---|
| **Import DUF** | Imports a `.duf` or `.dsf` file with DAZ Importer's options. |
| **Import DBZ** | Imports a `.dbz` figure export and fits its meshes from it. |
| **Import Camera** | Adds the cameras from a DAZ scene file. |
| **Import Poses** | Stores DAZ pose and expression presets as library poses. |
| **Importer Settings** | Opens DAZ Importer's Global Settings, where the content folders are set. |
| **Asset Library Window** | Opens the [Asset Library window](#the-asset-library-window). |
| **Store Selected** | Saves the selected objects to the library. |
| **Store Material Presets** | Saves DAZ material presets (skins, makeup, layered images) to the library. |
| **Store Sky Presets** | Saves DAZ render presets as library skies. |

### Figure

Tools for the selected Genesis 8, 8.1 or 9 figure. The panel names the figure it found, with "(MHX)" for an MHX rig.

- **Add Figure** adds a base Genesis 9, Genesis 8.1 Female or Genesis 8.1 Male. The morph icon beside it also loads the standard morphs and FACS controls.
- **Load Standard Morphs**, **Load Custom Morphs** and **Add Baked HD Detail**, each with a button to remove them again.
- **Convert to MHX**, the MHX preset menu and **Save MHX Preset**.
- **Add FACS Controls**, shown when the figure has FACS morphs.

See [Figures and morphs](../figures/index.md) and [Posing and faces](../posing/index.md).

### Auto Fit

Closed by default. Tools for clothing already in the scene: **Auto Fit**, **Smooth Fit** with its **Strength**, **Transfer Shapekeys**, **Merge Rigs**, **Merge Geograft** and **Load Geograft Morphs**. See [Fitting clothing](../fitting/index.md).

### Object Info

Closed by default. Shows what DAZ Importer and DAM recorded on the active object. See [Object Info panel](../reference/object-info.md).

!!! note
    A **Blend Mode** panel shows at the top of the tab only while you're blending a pose in.

## The Asset Library window

Most library work happens here. Open it with the **Assets** button at the right of Blender's top bar, or **Asset Library Window** in the sidebar.

It opens as its own window (in Chrome or Edge), kept above Blender by default, where you last left it. Clicking the button again brings the same window forward rather than opening another.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/open_library_window.mp4" controls autoplay loop muted playsinline></video>
*Opening the Asset Library window and switching between its tabs.* -->

| Tab | What's in it |
|---|---|
| **Library** | The catalogs, the asset grid and the selected asset's details: append, fit, apply presets, store, rename, tag and delete. See [Library tab](../library/index.md). |
| **Figure** | The figure's morph sliders by category, and for MHX rigs the rig controls (FK/IK, snapping, bone collections). |
| **Materials** | The active object's texture sets, Push and Pull to the library, layered images and the skin grid. See [Materials and skin](../materials/index.md). |
| **Settings** | The look of the thumbnail labels. See [Settings and preferences](../reference/settings.md). |

Around the tabs:

- **Footer**: messages from Blender. Info messages clear after a few seconds; warnings and errors stay until you click them. The **☰** button lists recent messages.
- **Linked: *file name*** (bottom right): the Blender this window works with. Click it to pick another when several Blenders are open.
- **◐** sets rest mode, which dims the window while you're not using it. The pin button keeps the window above Blender.
- ++ctrl+z++ and ++ctrl+shift+z++ in the window run Blender's Undo and Redo, so you can take back an apply without going to Blender.

## Material Properties

With a DAZ object selected, the **Material Properties** tab has a **DAM** panel. What it shows depends on the object and material:

| Control | Shown for |
|---|---|
| **Rebuild Original Slots** | Meshes imported from a DAZ file |
| **Prune Identical Slots** | The active mesh |
| **Collapse Skin to UDIM** | Meshes imported from a DAZ file |
| **Repair Geograft UVs** | Meshes with merged geografts |
| **Simplify to Principled** | Materials with DAM's Iray Uber or PBR Skin shader |
| **Convert to PBRSkin** with **Vendor Style** | A collapsed Iray Uber skin |
| **Update Shaders** and the shader's version | Materials with DAM's shaders. "update available" means the shader is older than this DAM. |
| **Surface SSS** | Materials whose shader has the Surface SSS switch |

See [Materials and skin](../materials/index.md).

## Elsewhere in Blender

- **World Properties > DAM Sky**: pick a library sky and adjust it. See [Scenes, skies and lights](../scenes/index.md).
- **Object Data Properties > Geograft Controls**: a merged geograft's vendor sliders.
- **File > Import**: **DUF File**, **DBZ File**, **Camera** and **DAZ Poses as Assets**, the same as the sidebar buttons.
- **Asset Browser**: right-click an action from a library file for **Assign Action**. Everything else is in the Asset Library window.
