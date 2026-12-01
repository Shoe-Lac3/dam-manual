# Asset details and apply options

Click an asset and its details show on the right of the Library tab: its picture, name, buttons and options. The buttons depend on the asset's type.

## What the details show

| Part | What it holds |
|---|---|
| **Name** | The asset's name. Type a new one and press ++enter++ to rename it, or ++esc++ to cancel. |
| Type and catalog | The asset's type, how many objects it holds, and its catalog (or Unassigned). |
| Buttons and options | What you can do with it. See the sections below. |
| **Info** | **Tags**, **Description**, **Author**, the **DAZ File** it came from, and its **Texture Sets** if it has any. Click **Info** to fold it. |
| **Delete from Library** | Deletes the asset, after asking. |
| The scene line | What the next action will use in Blender. See [The Target menu](target-menu.md). |

- **Tags:** type a tag and press ++enter++ or a comma to add it. Click **×** on a tag to remove it.
- Changes to the name, tags, description and author are saved to the library as soon as you leave the field.
- **Texture Sets** shows the texture sets stored with the asset, read only. You switch them from the Materials tab. See [Materials and skin](../materials/index.md).

With several assets selected, the details say how many, and show the buttons they share and **Delete *n* Assets**.

## Apply options

The toggle buttons in the details are **apply options**. A lit button is on. Hover a button for what it does.

- **They're remembered.** The same choices hold in every blend you open, and after a restart.
- **++ctrl+z++ doesn't change them.** Undo takes back what an apply did to the scene, not the option you set.
- **Only the options that matter are shown.** A material preset shows only the options that do something for that preset.
- **Greyed out** means the option doesn't apply right now. The tooltip says why, for example "Only with Keep Base Maps on".

## Wardrobe, hair, props and figures

These have the **Add to Scene** buttons: **Append**, **Append and Fit** and **Append and Attach**, with the **Fit Options** under them. See [Appending and fitting](appending-and-fitting.md).

## Material presets

**Apply** puts the preset on the active mesh or figure in Blender, or on the body of the pinned figure.

| Option | Default | What it does |
|---|---|---|
| **Keep Base Maps** | On | Puts a layered image or makeup preset over what the figure already has. The layered image's own base map is left out. |
| **Layers** | Replace | What a layered image or makeup preset does with layers earlier presets put there. Needs Keep Base Maps on. |
| **Both Channels** | Off | Puts a layered image on both Diffuse Color and Translucency Color. The channel the preset doesn't name gets only its layers, over the map already there. |
| **Textures Only** | Off | Only swaps the preset's image maps. Every other setting on the material stays as it is. |
| **Rebuild Own Materials** | Off | When the preset sets the whole surface, rebuilds a material DAM didn't make, as PBRSkin or Iray Uber. Needs Textures Only off. |

**Layers** has two choices:

- **Replace:** a preset replaces the newest layers from its own library catalog. Presets from other catalogs stack on top.
- **Stack:** every apply adds its layers on top, even the same preset again.

!!! tip
    Keep each kind of makeup in its own catalog (lipsticks in one, eye shadows in another). With **Replace**, trying another lipstick then swaps the lipstick and leaves the eye shadow on.

A preset tagged **EXTRACT** also has **Extract Makeup Layers**. It cuts the makeup painted into the preset's face map out as a layer, so **Keep Base Maps** can put it over another face. Select several presets to do them together. More in [Materials and skin](../materials/index.md).

## Shells

**Apply** puts the shell on the figure's skin, as the product sets it up. When the figure already wears it, the button becomes **Remove**. Under it, **Presets** keeps your own settings for the shell. See [Materials and skin](../materials/index.md).

## Morph sets

**Apply to Figure** loads the set's morphs onto the figure.

## Poses and expressions

| Button | What it does |
|---|---|
| **Apply** | Applies the whole pose. |
| **Body** | Applies only the body. Greyed out when the pose doesn't move the body. |
| **Expression** | Applies only the face. Greyed out when the pose has no expression. |
| **Blend** | Starts Blend Mode, to blend the pose in by any amount from the figure's current pose. |

- ++ctrl++ + click a button to apply the pose flipped.
- Drag **Apply**, **Body** or **Expression** sideways to blend the pose in by that much. Hold ++shift++ for finer steps, and press ++esc++ to put the old pose back.

More on Blend Mode in [Posing and faces](../posing/index.md).

| Option | Default | What it does |
|---|---|---|
| **Clear Old Expression** | On | Resets the face before applying an expression. |
| **Face Units to FACS** | Off | Puts Genesis 8 face-unit expressions onto FACS sliders where possible, so they stay adjustable. |
| **Use Face Controls** | Off | On Genesis 8.1 figures with face controls, puts the expression on the controls instead of the FACS sliders. Sliders that pull one control opposite ways cancel out. |
| **Load Missing Morphs** | On | Loads the morphs a pose needs that the figure doesn't have yet, such as a character's own expression shapes. |

With **Load Missing Morphs** off, those parts of the pose are left out, and the message says which. Poses that need such a morph carry the **MORPH** tag on their thumbnail.

## Skies

**Apply to Scene** shows the sky in the scene's world.

| Option | Default | What it does |
|---|---|---|
| **Textures Only** | Off | Only swaps the sky map. Every other setting on the world stays as it is. |

**Render Thumbnail** renders a chrome ball lit by the sky as its thumbnail. Select several skies to render them together. **Edit Thumbnail Scene…** opens the scene those thumbnails are rendered in, in a new Blender. See [Scenes, skies and lights](../scenes/index.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| A figure button is greyed out | Select the figure in Blender, or pin it with the Target menu. |
| An option is greyed out | Hover it: the tooltip says which other option it needs, or why it doesn't fit this asset. |
| An option you expected isn't shown | It doesn't do anything for this preset. For example, Keep Base Maps only shows for layered images and makeup. |
| An option changed back after undo | It doesn't: undo only changes the scene. Check whether you're looking at the hair or the clothing Fit Options. |
| Part of a pose didn't apply | **Load Missing Morphs** may be off. Turn it on and apply again. |
