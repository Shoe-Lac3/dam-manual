# What DAM does

DAM (DAZ Asset Management) keeps your DAZ products in a library folder and lets you use them from any Blender file. It works on top of DAZ Importer: DAZ Importer reads the DAZ files, and DAM stores, fits, poses and shades what comes in.

## What you can do with it

| Area | What DAM adds |
|---|---|
| Library | Store figures, clothing, hair, props, environments, poses, material presets, morph sets and skies, each with a picture, catalog and tags. Browse them in the Asset Library window. |
| Sending from DAZ | Send assets from DAZ Studio's Smart Content or Content Library straight into the library, or drop `.duf` files on the window. |
| Fitting | Append clothing and hair already fitted to a figure, including across Genesis 8 and Genesis 9. |
| Figures | Morph sliders, standard morph sets, HD detail, geografts, character shaping. |
| Posing | DAZ poses and expressions applied to plain and MHX rigs, FACS face controls. |
| Materials | DAZ's Iray Uber and PBRSkin shaders, skin on UDIM tiles, texture sets, layered images and makeup. |
| Scenes | Whole DAZ scenes with cameras, lights and skies. |

## How it fits with DAZ Importer

DAZ Importer (the Diffeomorphic add-on) does the reading of DAZ files. DAM needs it for anything that reads a DAZ file:

- **Import DUF** and **Import DBZ** in DAM's sidebar use DAZ Importer's import, with the same options.
- Storing products sent from DAZ, loading morphs and applying presets all go through it.
- DAZ Importer's own panels keep working beside DAM's.

Where DAZ Importer is off, those buttons are missing from the DAM tab or say **Enable DAZ Importer**.

!!! note
    DAZ Importer finds your DAZ content through its **DAZ Content Directories**. Set them in its Global Settings (the **Importer Settings** button in DAM's sidebar) before you import or store anything.

## How it fits with MHX

MHX is the animation rig DAZ Importer can build from a DAZ figure. DAM works on both plain DAZ rigs and MHX rigs:

- **Convert to MHX** in the DAM tab's **Figure** panel converts the active figure and applies your chosen MHX preset.
- Fitting, poses and morphs work on MHX rigs the same way as on plain rigs.
- The Asset Library window's **Figure** tab shows the MHX rig controls (FK/IK, snapping, bone collections). The snap and switch tools need the **MHX Runtime System** add-on enabled.

## Where things are

- **3D Viewport sidebar > DAM tab**: importing, storing, figure tools and Auto Fit.
- **Asset Library window**: the library, the figure's morph sliders, materials and settings. Open it with the **Assets** button at the right of Blender's top bar.
- **Material Properties > DAM**: material slot and shader tools.

The [tour](tour.md) goes through each of them.
