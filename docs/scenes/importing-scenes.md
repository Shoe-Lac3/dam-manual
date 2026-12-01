# Importing a DAZ scene

DAM imports a whole DAZ scene through DAZ Importer and then sets up what DAZ Importer leaves out or gets wrong: the active camera, render size, exposure, the dome as a DAM sky, lamp brightness, visibility and VDB volumes.

## Importing

Use **Import DUF** or **Import DBZ** in the sidebar's DAM tab, Assets panel. They are also in File > Import as **DUF File (.duf, .dsf)** and **DBZ File (.dbz)**. DAZ Importer must be on.

The import dialog adds these options to DAZ Importer's own:

| Option | Default | What it does |
|---|---|---|
| **DAM Materials** | On | Uses DAM's materials instead of DAZ Importer's. Needed for the VDB volumes and decals below. |
| **Eye Refraction** | On | On Iray Uber eyes, turns Thin Walled off and Eye Refraction on, so the eye moisture wraps around the eye. |
| **Render Settings** | Off | Uses the camera, render size, exposure and firefly limit saved in a DAZ Scene file. |
| **World** | Off | Makes a DAM world from the dome saved in a DAZ Scene file. |

- **Render Settings and World act only on a file DAZ saved as a Scene.** A figure or prop file never changes your camera, render size or world, even with them on. That's why they're off by default: many figures are saved as Scenes.
- **DAZ Importer's own world is never built** during a DAM import, so the film and world stay as they were unless **World** is on.
- **Moving a scene:** a `.dbz` is read with the `.duf` beside it, so you can move both files to another folder together.

!!! warning
    A `.dbz` of a posed figure comes in with the pose as its rest pose. It matches DAZ's picture, but pose presets, morphs and correctives then start from the wrong rest. To keep posing a figure, import its `.duf` instead.

## What Render Settings sets

| DAZ | Blender |
|---|---|
| The scene's current camera | The scene's active camera |
| Image size | Render resolution, at 100% |
| Tone mapping (shutter, f-stop, ISO) | Color Management > Exposure. DAZ's default tone mapping is 0. |
| Firefly Filter on | Light Paths > Clamping > Indirect Light at 1 |

- Exposure changes only how the picture is shown. EXR files stay on the same scale.
- Burn Highlights, Crush Blacks and Gamma aren't carried over.

## Import Camera

**Import Camera** (sidebar, Assets panel; File > Import > **Camera (.duf, .dsf)**) adds only the cameras from a DAZ file: no figures, props or lights.

- Lens, sensor, clipping, depth of field, focus distance and aperture blades come with them.
- The file's current camera becomes the scene's active camera. A file with one camera makes that one active.

Every imported camera gets a fully dark Passepartout, so the frame is easy to see. A camera with a prop at its lens (a vignette or lens mask) gets its Clip Start lowered to 1 mm, since DAZ never cuts off a mesh in front of the lens.

## The dome (World option)

| DAZ | Blender |
|---|---|
| Environment Mode Dome and Scene, or Dome Only | A new DAM world showing the dome's map. See [Skies](skies.md). |
| Environment Intensity | **Strength**, multiplied by the Environment Map's own value |
| Environment Tint | **Color** |
| Dome Rotation | **Rotation** |
| Draw Dome off | Film > Transparent on |
| Draw Ground on | A Disc ground under the scene |

Sun-Skies and Scene Only modes make no world. Dome Orientation isn't carried over. Both are noted in Blender's system console, as is a dome map that can't be found.

## Lamps

- **Spot, point, sphere, disc and rectangle lamps** in photometric mode come in as bright as Iray renders them, coloured lamps included. A spot's beam keeps Iray's width.
- **Render Emitter** decides whether the camera sees the lamp itself.
- **Distant lamps and lamps not in photometric mode** keep DAZ Importer's brightness, which may differ from DAZ.

## Visibility

| In DAZ | In Blender |
|---|---|
| **Visible in Viewport** off | Shown, since it still renders in DAZ. Meshes draw as wireframe, so a fog box doesn't block Solid view. |
| **Visible in Render** off | Off in renders and in the rendered viewport. Still drawn in Solid view. |
| **Visible** off | Hidden and off in renders. Showing it again shows it whole. |

## Decals

DAZ decals are placed by DAZ Importer and keep their projection, order and Face Mode (Front or Back). With DAM Materials, an Iray Uber decal uses DAM's Uber shader in a node group named **DAM Decal** plus the decal's name, with an **Influence** input to fade it.

## VDB volumes

A DAZ volume prop (smoke, fog, clouds) becomes a Blender Volume object with its `.vdb` file, in the prop's place:

- It keeps the prop's name, parent (bone included) and children. DAZ's box that only carried the material is removed.
- Its material is the [DAM Volume shader](volume-shader.md), set to DAZ's density, colours and Clip To Geometry.
- The scene's Volume bounces are raised if they're too low for it.
- A volume whose `.vdb` can't be found is left out of renders, and the message names it.

With DAM Materials on, Transparent bounces are also raised to at least 64, so layered hair cards don't leave dark patches.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| No camera or render size changed | Turn **Render Settings** on, and check the file is a DAZ Scene. |
| No dome or ground | Turn **World** on. Sun-Skies scenes make no world. Check the console for a missing dome map. |
| "Nothing imported from …" | DAZ Importer stopped on an error. Its own message says why. |
| "No camera in …" (Import Camera) | The file has no camera. |
| "…: VDB volume left out" | The `.vdb` file isn't in your DAZ content library. |
| A prop at the lens is cut off | Lower the camera's Clip Start. |
