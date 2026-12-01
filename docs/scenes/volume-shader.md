# DAM Volume shader

VDB smoke, fog and clouds from DAZ come in as Blender Volume objects on the **DAM Volume** shader. It gives you a simple colour, a density, a glow, and a fade that thins the volume from one end, such as where a smoke plume leaves the mouth.

See [Importing a DAZ scene](importing-scenes.md) for how volumes come in.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/volume_fade.mp4" controls autoplay loop muted playsinline></video>
*Add Fade Arrow on a smoke plume, then shaping the Fade Curve in the Materials tab.* -->

## Settings

Select the volume (or its Fade Arrow). Its settings are in the Asset Library window's Materials tab, **Material Settings**, and on the DAM Volume node in the Shader Editor.

| Setting | What it does |
|---|---|
| **Color** | Colour the volume takes on in light. The volume stays as thick. |
| **Density** | Multiplies how thick the volume is. 1 is DAZ's look. The slider goes to 2; type a value for more. |
| **Scattering** | How much light the volume scatters, per colour. |
| **Absorption** | How much light the volume absorbs, per colour. |
| **Anisotropy** | Direction light scatters in: above 0 onward, below 0 back toward the light. |
| **Emission Color** | Glow colour, brightest where the volume is thickest. Black for none. |
| **Emission Strength** | Brightness of the glow. |
| **Fade** | How strongly the Fade Curve thins the volume. Needs a Fade Arrow. |
| **Scattering Offset**, **Absorption Offset** (closed) | Even scattering or absorption through the whole volume box. |

- **Density, Scattering and Absorption** start from DAZ's values, already converted. You don't need to copy DAZ's Density Multiplier.
- **Glow** uses the density grid. A VDB's own flames or temperature grids aren't used, so set Emission Color for fire.

## Fade Arrow

In the Materials tab, the **Volume Fade** card.

1. Click **Add Fade Arrow**. An arrow named after the volume with "Fade" is added, parented to the volume, and **Fade** goes to 1.
2. The arrow is laid along the smoke, its base at the narrow end, where smoke starts. Without a readable grid, it lies along the volume's longest side.
3. Move, turn or scale the arrow to place the fade. Scaling stretches the fade along it.
4. **Flip** turns the arrow end for end.

Once the volume has an arrow, the button reads **Select Fade Arrow**.

### Fade Curve

The graph under the buttons is the density kept along the arrow: base on the left, tip on the right. It starts as a ramp from 0 at the base to full at the tip.

- **Drag** a point to move it.
- **Click** empty space to add a point.
- **Double-click** a point to remove it.
- **Right-click** a point to switch it between smooth and sharp.

Past either end of the arrow, the curve's end value holds. **Fade** below 1 takes away only part of what the curve removes. The fade thins the glow too.

The curve is a Float Curve node in the volume's own material, labelled **Fade Curve**, so each volume has its own.

## Solid view

Solid view shows the volume about as thick as a render, set once at import (Volume data > Viewport Display > Density).

- It doesn't follow later changes to Density or the colours.
- Fade and glow don't show in Solid view. Check them in the rendered viewport.

## If something goes wrong

| Problem | What to do |
|---|---|
| Fade does nothing | Check **Fade** is above 0 and the curve isn't flat at the top. |
| The fade runs the wrong way | Click **Flip**. |
| Solid view looks thicker or thinner than the render | Solid view keeps its import thickness. Judge changes in the rendered viewport. |
| A volume prop is missing from the render | Its `.vdb` wasn't found, so DAM left it out of renders. Check the DAZ content library. |
