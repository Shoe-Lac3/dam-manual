# Sending from DAZ

Pick assets in DAZ Studio and send them to DAM's library in one step. You don't import anything into your Blender scene: a second Blender runs in the background, imports each file and stores it.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/send_to_dam_library.mp4" controls autoplay loop muted playsinline></video>
*Send to DAM Library from Smart Content, with the progress bar in the library window.* -->

## Setting up DAZ Studio (once)

DAM's add-on folder holds what DAZ needs.

1. **Install the action.** In DAZ Studio, run `Install DAM Link.dsa` from the `daz` folder inside DAM's add-on folder. Drag it into the viewport, or open it in the Script IDE and run it. It adds **Send to DAM Library** to the top of the options menu of the Smart Content and Content Library panes.
2. **Install the right-click item (optional).** Close DAZ Studio and copy `dsp_damlink.dll` from DAM's `bin\windows-x64` folder into DAZ Studio's `plugins` folder. Windows asks for administrator rights. Start DAZ: **Help > About Installed Plugins** lists **DAM Link**, and **Send to DAM Library** now also shows when you right-click assets.

- If you move DAM's add-on folder, run `Install DAM Link.dsa` again. It updates the action instead of adding a second one.
- You can give the action a keyboard shortcut in DAZ's **Window > Workspace > Customize**.

## Sending

1. Start Blender with DAM enabled. Opening the Asset Library window helps: it shows the progress, and when several Blenders run, DAZ sends to the one with the window open.
2. In DAZ, select assets in Smart Content (Files tab, or items inside a product opened in the Products tab) or in the Content Library pane.
3. Right-click and choose **Send to DAM Library**, or pick it from the pane's options menu.

DAZ answers at once with "Importing N items in the background". While the background Blender works, the library window's footer shows the file, the step and a progress bar. When it's done, the window's status line says what was stored. Later sends wait their turn.

!!! note
    Pick the items inside a product, not the product itself. A whole product isn't sent.

## What DAM takes

| Sent | Becomes |
|---|---|
| Clothing, shoes, accessories, hair | A Wardrobe or Hair item |
| Props | A Prop item |
| An environment's scene or set file | An Environment item with its props as parts |
| A full outfit file, or two or more garments of one outfit | One Wardrobe item with the garments as parts |
| Pose, expression and animation presets | Pose items |
| Material presets (including hierarchical ones) and shader presets | Material items |
| DAZ render presets | Sky (World) items |
| A shell product's file | A Shell item with its presets |

- **Not taken:** figures, character presets and scripts. DAM names them in the reply as not taken. Store figures with [Store Selected](store-selected.md).
- **Import options:** each file is imported with Import DUF's default options.
- **The other generation** of an item already stored becomes its version. See [G8 and G9 versions](g8-and-g9.md).
- **Outfits and environments** are covered in [Outfits and environments](outfits-and-environments.md).

## Which catalog it goes to

| Case | Catalog |
|---|---|
| Sent again | Replaced in place, and stays in the catalog you filed it in |
| New, while the window shows a sub-catalog of its kind (such as Material Presets/Tattoo for a material preset) | That catalog |
| New wardrobe, hair, prop or environment | Clothes, Hair, Props or Environments |
| New poses | Poses/*product name*, or Expressions/*product name* for expressions |
| New material presets | Beside presets already stored from the same DAZ folder, else Material Presets |

A top catalog itself (Poses, Material Presets) selected in the window doesn't count, so poses still get their product's catalog.

## Dropping files on the library window

You can also drag DAZ files onto the Asset Library window. It does the same as sending them.

- **Drop anywhere** to store each file in its own catalog, as in the table above.
- **Drop on a catalog** in the catalog tree to store everything there.
- **Drop a folder** to store every DAZ file inside it.
- A preset's picture dragged along with it is ignored.
- Drop from an Explorer window when you can. From elsewhere (the desktop, another file manager) DAM has to look for the file in your DAZ content folders, and doesn't always find it.

Dropping a product's .zip, .rar or .7z installs it in DAZ instead. See [Installing off-site products](offsite-products.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "No Blender with DAM is running" | Start Blender with DAM enabled and send again. |
| "Blender didn't answer" | Check that Blender is responding, then send again. |
| "Select assets in Smart Content or the Content Library pane first" | Select the assets in one of those panes. |
| "Nothing DAM can store" | The files are kinds DAM doesn't take, such as figures or scripts. |
| A file fails with a "not found" list | Part of the product isn't installed in your DAZ content folders. Reinstall the product. |
| "already a part of …" | That prop or garment is already stored as a part of a set or outfit. |
| A dropped file isn't found | Drag it from an Explorer window. |
| No right-click item in DAZ | Check **Help > About Installed Plugins** for DAM Link. The pane's options menu works without it. |
