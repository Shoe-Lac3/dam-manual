# Applying poses

DAZ pose and expression presets are stored in the library and applied from the Asset Library window. A pose made for one generation works on the other, and on MHX rigs.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/pose_drag_blend.mp4" controls autoplay loop muted playsinline></video>
*Dragging sideways on Apply to blend a pose in.* -->

## Storing poses

- In the Library tab, open **Import ▾** in the catalog list and choose **Import Poses…**. The sidebar's DAM tab (Assets panel) has **Import Poses** too, and File > Import has **DAZ Poses as Assets (.duf)**.
- Pick one or more pose or expression preset `.duf` files. Each becomes a library item with the preset's own thumbnail.
- **Catalog:** the dialog's **Catalog** field, or the catalog selected in the window when it sits under Poses or Expressions. Left empty, body poses go to **Poses/<product>** and expressions to **Expressions/<product>**. The product name leaves out the figure ("for Genesis 8.1 Female").
- **Importing a preset again** replaces the item stored from that file and keeps its catalog.

What the import sorts out for you:

| Case | What DAM does |
|---|---|
| A vendor's mirrored copy of a pose | Left out, since any pose can be applied flipped. The message says how many. DAM compares the poses themselves, so it finds copies whatever they're called. |
| Left and right versions (L/R, Left/Right) | Both kept as poses of their own. |
| The same pose for Genesis 8 and Genesis 9 | Stored as one item. Its tile shows **G8 + G9**, and the figure gets the version made for it. |
| Hierarchical pose presets (figure plus props) | The figure's pose is stored. |

A tile tagged **Morph** is a pose that sets a sculpted morph of its own, such as a character's expression shapes.

## Applying a pose

Pick the figure first: select it in Blender, or pin it with the Target menu (see [Appending and fitting](../library/appending-and-fitting.md)). With several figures selected, each one gets the pose.

Select the pose in the Library tab. The **Pose** box in the asset details has:

| Button | What it does |
|---|---|
| **Apply** | Applies the whole pose: body and expression. Double-clicking the tile does the same. |
| **Body** | Applies only the body pose. Greyed out for an expression. |
| **Expression** | Applies only the face. Greyed out for a pose without one. |
| **Blend** | Starts Blend Mode (below). |

- **++ctrl++-click** any of them to apply the pose flipped left to right.
- **Keys:** Apply sets keys when Blender's Auto Keying is on, as posing by hand would.
- **MHX rigs:** limbs in IK stay in IK. DAM poses them in FK, then snaps IK to match.
- **Genesis 8 on Genesis 9** and the other way round: the pose is converted, so limbs point the same way although the rest poses differ. An item with both versions uses the matching one instead.
- **Props in a hierarchical pose** (a sword, a cigar) aren't moved. Only the figure is posed.
- **Base Pose controls** a pose uses (Heeled Shoe, Hand Fist, Knees Up and the others) turn the bones, as in DAZ. DAM doesn't load them as sliders.

## Pose options

Under the buttons. They are remembered in every blend and after a restart. ++ctrl+z++ doesn't change them back.

| Option | Default | What it does |
|---|---|---|
| **Clear Old Expression** | On | Resets the face before an expression goes on. A body pose leaves the face alone either way. |
| **Load Missing Morphs** | On | Loads the morphs a pose needs that the figure lacks, into the **Expression Morphs** category. Off, those parts of the pose are left out and the message lists them. |
| **Face Units to FACS** | Off | See [Face controls](face-controls.md). |
| **Use Face Controls** | Off | See [Face controls](face-controls.md). |

Options that can't do anything for the selected pose are greyed out, and their tooltip says why.

## Dragging to blend

Drag sideways on **Apply**, **Body** or **Expression** to blend the pose in from the figure's current pose.

- Right adds the pose, up to 100%. Left pushes away from it, down to −100%.
- Hold ++shift++ while dragging for finer steps.
- Hold ++ctrl++ when you press to blend it flipped.
- The amount fills the button (red when pushing away) and shows in the status line.
- Release to keep it. Press ++esc++ before releasing to put the figure back.

## Blend Mode

For trying an amount with more care, or comparing poses from the same start.

1. Click **Blend** (++ctrl++-click for flipped). The pose goes on at 100%.
2. A thin yellow frame goes round the 3D Viewport, and a **Blend Mode** panel appears at the top of the sidebar's DAM tab. The window shows the same controls at the top of the asset details.
3. Set **Amount**, the part (**Whole**, **Body** or **Expression**) and **Flipped**.
4. Click another pose tile to blend toward it instead, from the same starting pose. The amount, part and flip stay.
5. **Done** keeps the result (keyed when Auto Keying is on). **Cancel** or ++esc++ puts the figure back as it was.

- Double-click the window's slider to go back to 100%.
- Hair and Subdivision are off on the figure while the mode is on, and come back when it ends.

Blend Mode also ends by itself:

| When | The blend is |
|---|---|
| You change frame | Kept, and keyed on the frame it was made on |
| You apply a pose to the same figure, or start blending another figure | Kept, and keyed when Auto Keying is on |
| Another figure becomes active (not its clothing or hair), you pose the figure another way, undo, or open a file | Left as it is, with no keys |

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Select a DAZ or MHX figure to pose" | Select the figure, or pin it with the Target menu. |
| "Enable DAZ Importer to apply poses" | Turn on the DAZ Importer add-on. |
| "This figure is from an older DAZ Importer" | Update DAZ Importer, then apply again. |
| "didn't load … (Load Missing Morphs is off)" | Turn Load Missing Morphs on and apply again. |
| "could not load …, missing from the DAZ library or made for another figure" | Install the product the morph comes from, or use a pose made for this figure. |
| "skipped N missing morphs" | The figure lacks those sliders. Their names are in Blender's system console. |
| "face bones are held by morph drivers" | Load the figure's morphs with Make Bones Posable on, so the expression can move them. |
| "1 mirrored copy left out" and nothing stored | That file is a mirror of a pose already in the library. Apply the other one flipped. |
