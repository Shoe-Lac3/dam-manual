# Layered images

A DAZ layered image (LIE) stacks several pictures on one channel: a face map with eyeshadow, liner and blush on top, or a body map with a tattoo. DAZ flattens the stack into one picture. DAM keeps every layer live in the material, so you can change or remove one later.

## What DAM builds

Each stack becomes a node group named after where it is used, for example **LIE Face Diffuse** or **LIE Face Translucency**.

- **The base map stays outside the group**, as an ordinary Image Texture node on the group's **Base** input. Collapse Skin to UDIM can then put it into the skin's UDIM set like any other map.
- **Every layer has an opacity input** on the group, set to the layer's DAZ opacity. Layers that are off in DAZ start at 0.
- **Colour stacks have a Tint input per layer.** White leaves the layer as painted.
- **Layers mix in linear colour**, the usual Blender way, the same as Mix nodes set up by hand. DAZ's own editor mixes slightly differently, so half-transparent layers can look a touch different.
- Layers named "New Layer" or not named at all are named after their picture.

Layered images arrive with figures you import, with character and makeup presets from the library, and with clothing texture sets. On the Library tab, DAZ layered image presets carry the **Layered** label.

## Editing a stack

In the Materials tab, click a map square that holds a layered image. The map panel shows **Layered image ·** *group name* and one row per layer:

| Control | What it does |
|---|---|
| Picture | Click a layer to see it alone. Click it again to see the whole stack. |
| Name | The layer, and the preset it came from. |
| Mix mode menu | **Layer Blend Mode**: how the layer mixes with the layers below it. |
| Opacity | 0 to 1. Type a value up to 10 to strengthen faint paint; the slider widens to fit. |
| **×** | **Remove Layer**. |

The base map's row says **base map** and has no controls.

Blend modes: **Mix**, **Multiply**, **Add**, **Subtract**, **Screen**, **Overlay**, **Soft Light**, **Hard Light**, **Darken**, **Lighten**, **Color Burn**, **Color Dodge**, **Difference**, **Exclusion**.

!!! note
    Several materials can share one stack. Changing a layer's blend mode or removing a layer gives the edited material its own copy of the stack; the others keep theirs.

- Removing the last layer above the base map removes the stack. The base map stays on the channel.
- A stack whose bottom layer isn't a plain full-size map has no separate base map. Removing its last layer leaves the channel without a map.
- To change or remove everything one preset added, use **Applied Presets**. See [Presets and layers](presets-and-layers.md).

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/layered_image_edit.mp4" controls autoplay loop muted playsinline></video>
*Changing a liner layer's blend mode and opacity in the map panel.* -->

## Layered presets on another figure

With **Keep Base Maps** on, a layered preset's own bottom layer (the vendor's base map) is left out and its layers go over the map your figure already has. Layer positions and sizes are scaled to that map.

- If the channel has no map yet, the preset's own base map is used, and the message says so.
- Genesis 8 presets on Genesis 8.1 read the Genesis 8 UV map, layer by layer.

## Tattoos and body layers

DAZ layered image presets, such as body tattoos, act like makeup, never like a whole skin: with Keep Base Maps on they go over your figure's skin, and **Replace** and **Stack** apply.

On a collapsed skin:

- Layers on Torso, Body, Head, Arms and Legs go into one **LIE Skin Diffuse** or **LIE Skin Translucency** stack on Skin. Each layer shows only on its own surface's tile.
- A tattoo crossing a seam, such as from Torso onto Arms, is still one apply.
- Face and the other surfaces keep a stack of their own.
- With Keep Base Maps off, the preset's base map goes on that surface's tile too, and earlier layers on that tile are dropped.

## Translucency stacks on a collapsed skin

A surface can keep its own translucency stack only while the skin renders with Surface SSS and no volume. On a volume skin, the surface uses Skin's Translucency Color, and the message says so. See [Collapse Skin to UDIM](skin-udim.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "That layered image is gone" | The stack was rebuilt or removed meanwhile. Click the map square again. |
| A layer's paint is too faint | Type an opacity above 1, or turn on **Both Channels** for makeup that names only Diffuse. |
| The edit changed only one material | The stack was shared. Each material keeps its own copy after an edit. |
| A makeup layer disappeared from the face after Collapse | The skin renders with a volume. Use Surface SSS to keep per-surface translucency stacks. |
| "... no map to keep, so the preset's own base map is used" | The channel had no map. Apply a skin first, or leave it as it is. |
