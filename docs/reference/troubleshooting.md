# Troubleshooting and FAQ

Common messages and what to do about them. Each chapter also has its own "If something goes wrong" table.

!!! tip
    The Asset Library window's footer shows the short message. The **☰** button beside it lists recent messages, with **Copy** to pass them on. The full error, when there is one, is in Blender's System Console (**Window > Toggle System Console**).

## Setting up

| Message or problem | What to do |
|---|---|
| "Set an asset folder in Preferences", "Choose an asset folder in DAM's preferences" | Set **Asset Folder** in DAM's add-on preferences. See [Installing](../getting-started/installing.md). |
| "Asset folder is missing" | The folder was moved or its drive isn't connected. Reconnect it, or click **Set Up Asset Library** to create it again. |
| "This library is still one blend" | The library is in the older single-file format. Click **Convert Library** in the DAM tab's **Assets** panel. |
| Import DUF and Import DBZ are missing, or "Enable DAZ Importer" | Enable the DAZ Importer add-on. |
| "No DAZ content folder is set in DAZ Importer" | Add your DAZ library folders to **DAZ Content Directories** in DAZ Importer's Global Settings (**Importer Settings** in the DAM tab). |

## The Asset Library window

| Message or problem | What to do |
|---|---|
| No window appears | DAM copied the window's link to the clipboard. Paste it into Chrome or Edge. To pick the browser, set **Open Editors In** in DAM's preferences. |
| "... isn't answering (DAM reloading, or Blender closed). Reconnecting…" | Wait a moment. The window links again by itself when Blender is back. |
| "... is gone. Waiting for a Blender with DAM…" | The Blender it worked with was closed. Start Blender; the window links to it. |
| The window acts on the wrong Blender | Click **Linked:** in the footer and pick the right one. |
| "Blender is busy" | Blender didn't answer in time because it was busy with something else. Let it finish and try again. |
| "Nothing to undo in Blender right now" | Blender has no undo step left. Library edits (rename, catalog, tags, delete) are never undone by ++ctrl+z++. |
| Thumbnails or new assets don't show | Click **⟳** to read the library again. |

## Sending from DAZ

| Message or problem | What to do |
|---|---|
| "No Blender with DAM is running" | Start Blender with DAM enabled, then send again. |
| "Select assets in Smart Content or the Content Library pane first" | Select the items in one of those panes, then send. |
| "Not taken: ... not taken from DAZ" | Figures, character presets and scripts aren't stored this way. Import a figure with **Import DUF** instead. |
| "Couldn't read: ..." | DAM couldn't read or import the file it names. If the message lists files that weren't found, the product needs content that isn't installed. |

## Fitting and storing

| Message or problem | What to do |
|---|---|
| "Make a Genesis 8 or 9 figure the active object" | Make the figure's armature or body the active object, then click the button again. |
| "Select one or more asset meshes to auto-fit" | Select the garment meshes as well as the figure. |
| "The target ... isn't in this scene. Pick another target" | The figure pinned in the Library tab's **Target** menu was renamed, deleted or is in another scene. Pick it again, or choose **Follow Active**. |
| "... has a zero scale" | Fix the object's scale (an axis is 0), then fit again. |
| "Select objects in Blender to store" | Select what to store in the viewport or Outliner first. |
| "The open file is this asset's library blend" | You opened the asset's own blend from the library folder. Store from another file. |
| "MHX Runtime isn't enabled in Blender" | Enable the MHX Runtime System add-on for the Figure tab's snap and switch tools. |

## FAQ

**Does ++ctrl+z++ in the window undo my last append?**
Yes. It runs Blender's own Undo, so it takes back whatever Blender did last, as ++ctrl+z++ in Blender would. It doesn't undo library edits.

**Can I get a deleted asset back?**
No. **Delete** removes the asset's files from the library folder, and the confirmation says so. Undo doesn't bring it back.

**Can I use Blender's Asset Browser instead of the window?**
The library shows there as **DAZ Assets**, but DAM's actions are only in the Asset Library window. Blender's own **Apply Pose** and **Blend Pose** apply a DAZ pose's raw action, without DAM's conversion or morph sliders. Use the window for poses.

**Where is the JCMs On slider on my Genesis 8 figure?**
DAM builds it in as on and removes the slider, so the base joint correctives always work. To turn JCMs off, remove them with **Remove Morphs** in the **Figure** panel.

**Why can't I find my character's dial on the Multipliers list?**
A character's own correctives only fade with its dial. DAM fixes that dial at the value the character was made with and removes the slider, because the correctives and their HD detail are only right at that value.

**What are the strength sliders under DAZ Runtime > Multipliers on Genesis 9?**
**FACS Detail Strength**, **Flexion Automatic Strength** and **Base Joint Correctives**, each from 0 to 1. DAM starts the first two at 1, so FACS detail and automatic flexing work from the start (DAZ starts them at 0).

**Do I need to keep the window open?**
No. Close it any time; the library stays in the folder. Sending from DAZ needs only a Blender with DAM running. Dropping files needs the window, since you drop them on it.

**Two people, one library?**
Two Blenders can use one asset folder. Edits aren't locked, so if both change the same asset at once, the last one wins.
