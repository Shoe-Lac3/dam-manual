# Installing and setting up the library

DAM is a Blender extension. Install it, point it at a library folder, and it adds that folder to Blender's Asset Browser too.

## What you need

| Requirement | Why |
|---|---|
| Blender 5.2 or newer | DAM won't install on older versions. |
| **DAZ Importer** add-on, enabled | Reads every DAZ file DAM imports or stores. |
| DAZ content folders set in DAZ Importer | So DAZ Importer finds the morphs, textures and geometry a product uses. |
| **MHX Runtime System** add-on (optional) | Only for the MHX rig controls in the Asset Library window. |
| Google Chrome or Microsoft Edge (recommended) | Shows the Asset Library window as its own app window. Without them it opens as a tab in your default browser. |

## Install

1. In Blender, open **Edit > Preferences > Get Extensions**.
2. In the drop-down at the top right, choose **Install from Disk** and pick the DAM `.zip`.
3. Make sure **DAZ Asset Management** is ticked in **Add-ons**.

A **DAM** tab appears in the 3D Viewport sidebar (++n++), and an **Assets** button at the right of Blender's top bar.

## Set the asset folder

The asset folder holds the whole library. It's DAM's only folder setting: everything else DAM saves goes in fixed folders inside it.

1. Open DAM's add-on preferences (**Edit > Preferences > Add-ons > DAZ Asset Management**).
2. Set **Asset Folder**. Pick an empty folder for a new library, or the folder of an existing one.
3. Click **Set Up Asset Library**.

**Set Up Asset Library** creates the folder if it doesn't exist and adds it to Blender's Asset Browser as a library named **DAZ Assets**. The preferences then show "Registered in the Asset Browser as "DAZ Assets"".

- DAM remembers the folder after a restart, even if you don't save Blender's Preferences.
- Changing **Asset Folder** to another existing folder registers that one instead. For a folder that doesn't exist yet, click **Set Up Asset Library**.

## What's inside the asset folder

DAM creates these when it first needs them. Leave them where they are.

| Folder | Holds |
|---|---|
| `assets` | One `.blend`, info file and picture per library asset, in a folder per type (Wardrobe, Hair, Pose, Material and so on). |
| `UDIM Tiles` | Skin textures written by Collapse Skin to UDIM. |
| `MHX Presets` | Your saved MHX presets. |
| `HD Morph Cache` | Baked HD detail maps, reused by later figures. |
| `Geograft Presets` | Geograft slider presets. |
| `Shader Cache` | DAM's built shader groups. |
| `Makeup Layers` | Makeup cut out of face maps by Extract Makeup Layers. |

The catalog file sits at the root of the folder, so Blender's own Asset Browser shows the same catalogs as the Asset Library window.

!!! warning
    Two Blenders can use the same library, but edits aren't locked against each other. If two people rename or store the same asset at the same moment, the last one wins.

## If the sidebar shows a warning

The **Assets** panel in the DAM tab checks the folder:

| Message | What to do |
|---|---|
| Set an asset folder in Preferences | No folder is set yet. Follow the steps above. |
| Asset folder is missing | The folder was moved, renamed or is on a drive that isn't connected. Reconnect it, or click **Set Up Asset Library** to create it again (empty). |
| The library is still one blend | The library is in an older single-file format. Click **Convert Library** below it. |

## Next

Take the [tour](tour.md), or go straight to the [quick start](quick-start.md).
