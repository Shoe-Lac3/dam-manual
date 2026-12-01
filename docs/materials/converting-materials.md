# Converting DAZ materials

When DAM imports a DAZ asset, it builds its own Cycles materials from the DAZ surfaces instead of keeping DAZ Importer's. The settings keep their DAZ names and values, so a material reads like the Surfaces pane in DAZ Studio.

## At import

The import option **DAM Materials** is on by default. Turn it off to keep DAZ Importer's materials.

| Option | Default | What it does |
|---|---|---|
| **DAM Materials** | On | Builds DAM's shaders in place of DAZ Importer's. |
| **Eye Refraction** | On | On Iray Uber eyes, turns Thin Walled off and Eye Refraction on, so the eye moisture wraps around the eye. |

What DAM builds for each kind of DAZ shader:

| DAZ shader | What you get in Blender |
|---|---|
| **Iray Uber** | A **DAZ Iray Uber** node group with DAZ's channels as inputs. |
| **PBRSkin** | A **DAZ PBRSkin** node group, built from the shader's own Shader Mixer graph. |
| **Other Shader Mixer shaders** (nylon, metal, car paint and so on) | A node group named after the shader, built from its bricks. |

- Image maps stay in the material, in front of the group, as Image Texture nodes. Each map has its own input on the group.
- Emission follows DAZ's **Luminance**, its units and **Emission Temperature**, so a glowing surface is as bright next to the dome as it is in Iray. A map on Luminance, layered image included, limits where it glows.
- When a skin needs Iray's volume, the import raises **Volume Bounces** in Render Properties and says so in the status bar.

## Shaders DAM can't fully translate

DAM builds every Shader Mixer surface, so texture sets, presets and the Material Settings grid all work on it. Where it meets a brick it has no translation for, it puts in a neutral stand-in and marks the material as approximate.

- The system console lists "Approximate shader on …" after import, with the bricks it stood in for.
- A texture set applied to it says "… is approximate: no translation yet for …".
- The window's **Material Settings** grid shows the material as **≈ name** in amber. Hover over it for the reasons.

A surface whose graph DAM can't read at all keeps DAZ Importer's nodes. Texture sets can only swap its images.

## The DAM panel in Material Properties

Material Properties has a **DAM** panel. For a material with DAM shaders it shows:

- Each shader in the material with its version, such as **Iray Uber** or **DAZ PBRSkin**.
- The label turns red with **update available** when a newer build of that shader exists.
- **Simplify to Principled**, **Convert to PBRSkin** (collapsed Uber skins only), **Update Shaders** and **Surface SSS**.

The slot tools at the top of the panel are on [Restore DAZ Materials and slots](restore-and-slots.md).

## Update Shaders

**Update Shaders** brings every out-of-date DAM shader group in the file to the current build. Values and texture links stay.

- It also joins numbered copies of the same shader (**DAZ Iray Uber.001** and so on) into one.
- Collapsed skins get any new inputs, set to the shader's defaults.
- Appending an older asset from the library updates its shaders by itself.

| Message | Meaning |
|---|---|
| "Shaders are up to date" | Nothing to do. |
| "Reimport X to update it" | That group can't be rebuilt. Import the asset again. |
| "Shader groups are linked from another file" | Update them in the file they come from. |

## Surface SSS

Skins on **Iray Uber** and **PBRSkin** render their subsurface scattering with Cycles' own subsurface shading instead of Iray's volume. It looks nearly the same and renders much faster. It's on by default.

The **Surface SSS** button in the DAM panel switches it. It's pressed while on. It acts on the active material and on the DAM skins of every selected object. Use the button, not the checkbox on the node, because the button also connects or disconnects the volume as the skin needs.

The shader's **Surface SSS** panel has the controls. They all multiply what DAM works out from the DAZ settings, so the defaults keep the DAZ look.

| Input | What it does |
|---|---|
| **SSS Method** | **Random Walk (Skin)** (default) or **Random Walk**. Random Walk (Skin) can't carry light straight through thin parts. Random Walk can darken the skin beside nostrils and ears at large radii. |
| **Subsurface Weight** | Multiplies Translucency Weight, the share of light that goes under the skin. Capped at 1. |
| **Subsurface Radius** | Multiplies the scattering distance per channel (red, green, blue). |
| **Subsurface Scale** | Multiplies the scattering distance. |
| **Subsurface Tint** | Tints the light from under the skin. White keeps it. |
| **Subsurface IOR** | Index of refraction where light enters the skin. |
| **Subsurface Roughness** | Random Walk only. 1 spreads the light most. |
| **Subsurface Anisotropy** | Added to SSS Direction: below 0 scatters back toward the surface, above 0 deeper in. |

Surfaces with no volume, and Thin Walled Uber surfaces, don't use it.

!!! note
    A collapsed skin's surfaces can have their own translucency and SSS settings only while Surface SSS is on. Turning it off warns you which surfaces lose them.

## Simplify to Principled

**Simplify to Principled** replaces the material's Iray Uber or PBRSkin group with a plain **Principled BSDF**. Textures stay connected where Principled has a matching input. The status bar says how many were wired and how many were left unconnected.

- It works on one material at a time and isn't offered on a collapsed skin.
- ++ctrl+z++ brings the DAM shader back.

## Material icons

DAM's shaders render as black balls in Blender's material previews. With **Material Swatch Icons** on (DAM's add-on preferences, on by default), every material in the file shows a flat colour swatch instead, taken from its Viewport Display colour. Material Preview shading and the Preview panel still render as usual.

!!! warning
    Turning **Material Swatch Icons** off clears the custom icon of every material in the file, including icons another add-on set.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| A material shows **≈** in the window | Some bricks have stand-ins. Check the look by eye, and adjust it in the Material Settings grid. |
| A shader label is red with **update available** | Press **Update Shaders**. |
| Simplify to Principled is missing | The material has no Iray Uber or PBRSkin, or it's a collapsed skin. |
| Skin looks different with Surface SSS off | Expected: it goes back to Iray's volume, which is slower and slightly different. |
