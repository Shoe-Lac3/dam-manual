# Makeup

DAZ makeup comes in three forms. DAM can put the first two over a figure's own face as layers, so you can try a vendor's blush or eyeliner on any character.

| Form | Example | How DAM layers it |
|---|---|---|
| A layered image | Liners and blushers made with DAZ's layered image editor | Keep Base Maps. See [Presets and layers](presets-and-layers.md). |
| Makeup channels only | A PBRSkin blush that sets Makeup Weight, a mask and Makeup Base Color | Makeup layers (below) |
| Makeup painted into a face map | A lipstick that swaps the whole Face or Lips map | **Extract Makeup Layers** first (below) |

Anything else (gloss, bump, on/off switches) is applied as DAZ does. **Remove Preset** in Applied Presets takes it back.

## Makeup layers

A preset that only sets PBRSkin's **Makeup** or **Metallic Flakes** sections gets the **LAYER** tag, with **Keep Base Maps** and **Layers** in its options.

With Keep Base Maps on, the preset stacks over the makeup the surface already wears instead of replacing it:

- Two blushes look as if painted one over the other, each through its own mask and at its own weight.
- The figure's own makeup stays at the bottom and is never replaced.
- **Layers** works as for layered images: **Replace** swaps the newest blush from the same catalog, **Stack** adds on top.
- A preset that switches the section off, or sets its weight to 0, isn't stacked.

In **Applied Presets** such a preset shows as one channel named after its section, for example **Makeup**. Its picture is the paint colour through its mask, over the surface's colour map. **Opacity**, **Tint** and **Remove Preset** work as for any layered preset. There is no mix mode menu.

With Keep Base Maps off, the preset replaces the surface's makeup settings, as in DAZ.

## Extract Makeup Layers

Many vendors paint makeup straight into a copy of the character's face map. Applied as it is, such a preset puts the vendor's whole face on your figure. **Extract Makeup Layers** cuts the makeup out of that map as a layer, once, in the library.

1. In the Library tab, select one or more presets tagged **EXTRACT**. Selecting a catalog's presets together is fine.
2. Click **Extract Makeup Layers** in the asset details. With several selected the button shows their count.
3. The work runs in a background Blender. Notices give progress and a summary when it ends. Blender stays free to use.
4. Presets that got a layer change their tag to **LAYER**. Apply them with **Keep Base Maps** on.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/extract_makeup_layers.mp4" controls autoplay loop muted playsinline></video>
*Extract Makeup Layers on a vendor's eyeshadow presets, then one applied to another character.* -->

### How it finds the makeup

- DAM compares each map with the product's plain face: the map of its no-makeup preset, or else the least made-up face among the product's presets and unused maps.
- It compares only inside the surfaces the preset paints, so eye makeup in a lips map doesn't come along.
- The product must be installed in your DAZ content library, since DAM reads its other presets and maps.
- The layers are saved as pictures in a **Makeup Layers** folder inside your asset folder, and the stored preset is updated.

### What you get when applying

| Keep Base Maps | Result |
|---|---|
| On | The makeup goes over your figure's own face map. Your figure keeps its own colour and face settings where the vendor's matched the plain face. |
| Off | The vendor's whole map, as DAZ does. |

When a preset changes only Diffuse Color or only Translucency Color, **Both Channels** is offered. It puts the diffuse layer on translucency too, so the makeup doesn't fade on skin with strong translucency.

### Maps it leaves as they are

The summary says how many layers it made and lists the rest. These are applied as DAZ does:

| Summary says | Meaning |
|---|---|
| already the plain face | The preset is the no-makeup face itself. It gets no tag. |
| remove makeup | The preset is lighter than the plain face: it takes makeup off. |
| change the whole face | Most of the map differs, so it is a different face, not makeup. |
| no plain face to compare with | The product has no matching face map of the same size. |
| a map is missing | A map couldn't be found in the content library. |

!!! note
    When the product's plain face already wears makeup, a preset that swaps that makeup carries only the change, which can read faint on another character.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| No Extract Makeup Layers button | The preset isn't tagged EXTRACT: it is already a layer, a layered image or a whole skin. |
| "Makeup layers are already being extracted" | Wait for the running job's summary. |
| The makeup replaced the figure's face | Turn **Keep Base Maps** on and apply again. |
| The makeup barely shows | Turn on **Both Channels**, or raise the preset's **Opacity** in Applied Presets. |
