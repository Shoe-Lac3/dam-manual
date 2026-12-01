# Skies

DAZ sky presets (HDRI render presets) are stored in the library as skies. Pick one in World Properties or the Asset Library window, and it shows in the scene's DAM world with its own controls for brightness, colour and rotation, and an optional ground that takes shadows.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/sky_picker.mp4" controls autoplay loop muted playsinline></video>
*Picking skies from the DAM Sky panel, then turning one with Rotation.* -->

## Storing sky presets

- In the Library tab, open **Import ▾** in the catalog list and choose **Store Sky Presets…**. The sidebar's DAM tab, Assets panel, has **Store Sky Presets** too.
- Pick DAZ render preset `.duf` files, or their thumbnail pictures. Only the sky map and its intensity are kept. DAZ's tone mapping and dome modes are left out.
- **Several sizes of one sky** (names ending in 2k, 4k, 8k, picked together) become one sky with a resolution menu.
- **Catalog:** the dialog's **Catalog** field. Left empty, skies go to **Worlds/<the presets' folder>**.
- **Maps stay where DAZ installed them.** The library item points to them, so the DAZ content library must be reachable.
- Storing a preset again keeps the settings saved into it and its catalog.

## The DAM Sky panel

In **World Properties**, at the top of the **DAM Sky** panel:

- **Catalog menu** (**All Skies** or one catalog): which skies the picture's grid shows.
- **Resolution menu**: shown when the sky has several sizes. Each entry gives the file size, or "not found".
- **The picture**: click it for a grid of skies, click one to show it. With no DAM world in the scene, this makes one.
- Under the picture: the sky's name, **Textures Only** (picture icon) and **Save to Library** (disk icon).

| Control | What it does |
|---|---|
| **Textures Only** | Swaps only the sky map when you pick another sky, keeping every other setting. Off, the new sky brings the settings saved into it, or starts from defaults at its DAZ brightness. |
| **Save to Library** | Saves this world's settings, ground and resolution into the sky it came from, so applying it brings them back. |
| **Sky Resolution** (menu) | Shows another size of the sky. Settings stay. |

- Picking another sky keeps the resolution you're on when the new sky has it, otherwise its smallest.
- The map you swap out is removed from memory when nothing else uses it.

!!! tip
    Work at a small resolution, then switch to 8K for the final render. Nothing else changes.

### Sky and Color

| Control | What it does |
|---|---|
| **Strength** | Brightness of the sky and the light it casts. |
| **Exposure** | Brightness in stops, on top of Strength. |
| **Rotation** | Turns the sky. A higher value moves the sky right in the view. |
| **Horizon** | Raises or lowers the horizon. |
| **Blur Camera** / **Blur Lighting** | Softens the sky as the camera sees it, or the light it casts, separately. |
| **Temperature** | White balance in Kelvin. 6500 is neutral. |
| **Tint** | Shifts between green and magenta. |
| **Color** | A colour filter over the sky. |
| **Hue**, **Saturation**, **Value** | As in Blender's Hue/Saturation node. |
| **Clamp** | Caps the brightest parts, such as the sun. 0 is off. |

**Light Path Visibility** (closed by default) sets which rays see the sky, for Cycles.

DAM worlds use World > Settings > Sampling **Manual** at Map Resolution 1024, so turning the sky in the rendered viewport stays quick.

## Ground

The **Ground** subpanel adds a ground that shows the sky map and takes shadows, so a figure stands on the HDRI's floor.

| Button | Ground |
|---|---|
| **Disc** | A flat ground that fades out towards its rim. |
| **Dome** | A floor that takes shadows, under a dome that shows the far ground and sky. |
| **X** | Removes the ground. |

Switching between Disc and Dome keeps the settings.

| Setting | What it does |
|---|---|
| **Camera Height** | The height the sky map is projected onto the ground from, like the height the photo was taken at. |
| **Size** | Radius of the ground (and of its dome). |
| **Edge Fade** / **Floor Fade** | Where the Disc starts fading out, or where the Dome's floor meets the wall. |
| **Brightness**, **Reflection**, **Roughness** | The ground's own surface. |

The ground turns with the sky's **Rotation**.

## Skies in the Asset Library window

Select a sky in the Library tab. The **Sky** box has **Apply to Scene**, the **Textures Only** option, and:

- **Render Thumbnail** (or **Render N Thumbnails** with several selected): renders a chrome ball on the sky's own ground as its thumbnail, in the background.
- **Edit Thumbnail Scene…**: opens the scene thumbnails render from in a new Blender. Save it there and later thumbnails use it.

## Add Sky Controls

A world that isn't a DAM world but shows an environment map (from another add-on or made by hand) gets **Add Sky Controls** in the DAM Sky panel. It makes a new DAM world with the same map and light path visibility. The old world is kept.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "No skies in the library yet" | Store some sky presets first. |
| "…: map not found" | The map isn't in the DAZ content library any more. Reinstall the product. |
| A size shows "not found" | That file is missing. Pick another size. |
| "This world didn't come from the library" | Save to Library works only on a sky picked from the library. |
| "…: no preset .duf beside it" | You picked a picture with no preset file next to it. |
| "Pick a sky first" (Ground) | Show a sky before adding a ground. |
