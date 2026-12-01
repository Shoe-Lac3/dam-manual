# Convert to PBRSkin

Many characters ship only an Iray Uber skin. **Convert to PBRSkin** replaces a collapsed Iray Uber skin with DAZ's PBRSkin shader, with the same maps and per-surface settings.

## Before you start

- [Collapse the skin](skin-udim.md) first. Only collapsed Iray Uber skins get the button; clothing and uncollapsed figures don't.
- DAZ's PBRSkin shader must be installed in your DAZ content library. DAM builds PBRSkin from it.
- If the skin's shader label shows **update available**, press **Update Shaders** first.

## Convert

1. Select the figure's body and open Material Properties > **DAM**, with the Skin material active.
2. Turn on the **Vendor Style** toggle beside the button if you want the vendor retune (see below).
3. Click **Convert to PBRSkin**.

The shader is replaced in place. ++ctrl+z++ brings the Iray Uber skin back.

## Same Look or Vendor Style

| Style | Toggle | What you get |
|---|---|---|
| **Same Look** | **Vendor Style** off (default) | A faithful translation. Renders almost exactly like the Iray Uber skin. |
| **Vendor Style** | **Vendor Style** on | The retune vendors make when they ship a PBRSkin version of an Uber skin: softer highlights and gentler bump. |

Vendor Style changes only highlights and bump. Skin colour, translucency and SSS stay as on the Uber skin. Compared with the Uber skin:

| Setting | Change |
|---|---|
| Bump Strength | Halved |
| Diffuse Roughness | 0 |
| Dual Lobe Specular Reflectivity | 0.3 |
| Dual Lobe Specular Ratio | 0.15 |
| Specular Lobe 2 Roughness Mult | 0.55 |
| Specular Lobe 1 Roughness | Slightly lower |

A specular map on Reflectivity moves to Dual Lobe Specular Weight, as vendors do.

!!! tip
    Vendors' own PBRSkin versions often add roughness and ambient occlusion maps that can't be made from the Uber maps. If the character ships a PBRSkin preset, applying it gives the vendor's real look.

## What carries over

- Every surface's own settings. Each surface is translated on its own and keeps only the PBRSkin settings that come out different from Skin.
- Translucency, SSS and transmission, bump and normal maps, the dual lobe specular and Top Coat.
- A plain Glossy layer (as on the Genesis 8 and 8.1 base skins) moves to PBRSkin's dual lobe when it can.
- [Surface SSS](converting-materials.md#surface-sss) settings.
- Metallic Flakes, at the same size on the skin.
- Emission, with its Luminance map. PBRSkin has no emission of its own, so DAM adds an **Emission** panel to it. The glow shows in Blender only.
- Shells over the skin stay as they are.

## What doesn't

The status bar lists what wasn't carried over, after "Not carried over:". These have no PBRSkin channel:

- Glossy, when it can't become the dual lobe or sits beside one
- Backscattering, Diffuse Overlay, Refraction, Thin Film, and Thin Film on Metallic Flakes
- Cutout Opacity
- Weighted Base Mixing, Weighted Top Coat
- An SSS Amount map, Specular Lobe 2 and Dual Lobe Specular Ratio maps, and some Specular Lobe 1 maps

Look at the face in Rendered view after converting, especially if the list names Glossy.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| No **Convert to PBRSkin** button | The material isn't a collapsed Iray Uber skin. Collapse it first, or it's already PBRSkin. |
| "PBRSkin shader file not found in the DAZ libraries" | Install DAZ's PBRSkin shader in your DAZ content library. |
| "This skin's shader is out of date: press Update Shaders first" | Press **Update Shaders**, then convert. |
| The skin looks too dull | Undo and convert again with **Vendor Style** off. |
