# Poses

Store DAZ pose and expression presets in the library straight from their files. Nothing is imported into your scene. Applying them is covered in [Posing and faces](../posing/index.md).

## Import DAZ Poses

Three places open the same file browser:

- Sidebar, DAM tab, **Assets** panel: **Import Poses**.
- **File > Import > DAZ Poses as Assets (.duf)**.
- The Asset Library window's catalog tree: **Import ▾ > Import Poses…**. The file browser opens in Blender, with the catalog you're browsing already filled in.

1. Select the pose files (.duf). You can pick many at once.
2. Set **Catalog**, or leave it empty.
3. Click **Import DAZ Poses**.

The report says how many were stored, for example "Stored 189 pose assets in the library (328 mirrored copies left out, 183 with G8 and G9 versions)".

You can also send poses from DAZ or drop their files on the library window. See [Sending from DAZ](sending-from-daz.md).

### Where they're filed

| Catalog field | Poses go to |
|---|---|
| A catalog | That catalog |
| Empty | **Poses/***product* for body poses, **Expressions/***product* for expressions |

- The product name comes from DAZ's record of the product, else from its folder.
- Figure names are dropped from it ("for Genesis 8.1 Female", a trailing G9), because the tile's generation label already says that.

### Importing again

- A pose imported again **replaces** the stored one from the same file.
- With the Catalog field empty, it **stays in the catalog** you filed it in.

### What's left out or joined

- **Mirrored copies.** Many vendors ship each pose twice, once flipped. DAM leaves out the flipped copy, since any pose can be applied flipped. A copy is recognised by its numbers, not just its name.
- **Left and right poses** (L/R, Left/Right) are both kept, even when one is the mirror of the other.
- **G8 and G9 files of the same pose** become one item. On a figure, DAM uses the file made for its generation.
- A G8F and a G8M file stay two poses, since they're often the two halves of a couple pose.

!!! note
    Importing a mirrored copy on its own stores nothing, and the report says so. Mirrored copies already in your library stay until you delete them.

## Pose tags

DAM tags each pose from what it moves. The tags show under **Info** in the asset details, and the Library tab's search finds them.

| Tag | Meaning |
|---|---|
| **DAZ Pose** | Every pose DAM stores |
| *gen* **BODY** | Moves body bones or sets body sliders |
| *gen* **EXPR** | Sets expression sliders |
| *gen* **FACS** | Sets FACS sliders |
| *gen* **MORPH** | Sets a morph that has its own file. DAM loads it when you apply the pose. |

*gen* is the figure generation the pose was made for, such as G8.1 or G9.

On the tiles:

- A pose with no BODY tag but with EXPR or FACS is labelled **Expression** instead of **Pose**.
- A pose with the MORPH tag shows a **MORPH** tag in the corner of its thumbnail.

## Assign Action

DAM adds one item to Blender's own Asset Browser: **Assign Action**, on the right-click menu of an action asset from a library.

- It makes the action the active action of the selected objects. A selected figure mesh passes it to its armature.
- Blender's own Assign Action only takes actions stored in the open file. DAM's works on actions in any asset library, not only DAM's.
- If the action has nothing for an object, the report says "has no slot for this object".

!!! warning
    Blender's own **Apply Pose** and **Blend Pose** also show on DAZ poses in the Asset Browser. They apply the stored action as it is, without converting it to your figure or setting its sliders. Apply DAZ poses from the Asset Library window instead.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "No DAZ poses found" | The files aren't DAZ pose or expression presets. |
| "Skipped *file*" | That file couldn't be read. The others are still stored. |
| "Choose an asset folder in DAM's preferences" | Set the asset folder first. |
| A vendor's mirrored pose is missing | It was left out as a mirrored copy. Apply the other pose flipped. |
