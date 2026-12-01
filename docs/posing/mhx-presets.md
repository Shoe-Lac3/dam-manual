# MHX presets

An MHX preset holds the look of a customised MHX rig: its bone widgets, colours and bone collections. Save it once from a rig you've set up, then put it on any MHX rig, or have **Convert to MHX** apply it every time.

All controls are in the sidebar's DAM tab, **Figure** panel, under **Convert to MHX**:

- the preset menu, with a check-mark button that runs **Apply MHX Preset**
- **Save MHX Preset**

Presets are kept in the **MHX Presets** folder inside DAM's asset folder, so everyone using that folder has them.

## Save MHX Preset

A preset is saved by comparing your customised rig with a plain one.

1. Convert a figure to MHX without a preset (pick **None** in the preset menu). This is the plain rig.
2. Select the plain rig, then ++shift++-click your customised MHX rig so it is active.
3. Click **Save MHX Preset**. The dialog shows which rig is **Customized** and which is **Vanilla**.
4. Name the preset and click OK. A name already in use shows "Replaces the existing preset".

| Option | Default | What it does |
|---|---|---|
| **Aim Finger, Toe and Limb Shapes** | On | Points finger, toe and limb widgets at the next joint, so they fit any figure's proportions. |
| **Draw Spine and Neck Along Chain** | On | Draws the back and neck controls along the spine instead of sticking out. |

What goes in the preset:

- **Every bone with a widget:** its widget shape, both colours and its bone collections, whole. The widgets' shapes are stored in the preset, so it works in any blend.
- **Size, offset and rotation of widgets, and channel locks:** only where they differ from the plain rig. MHX sizes widgets to each figure, so only your changes are carried.
- **Bone collections** you added, removed, moved or hid.

## Apply MHX Preset

1. Make the MHX rig active.
2. Pick the preset in the menu and click the check-mark button.

- The message says how many bones changed, and how many in the preset the rig doesn't have.
- Which bone collections are shown or soloed stays as it was.
- ++ctrl+z++ undoes it.

**With Convert to MHX:** the preset picked in the menu goes on right after conversion. The Convert to MHX dialog has an **Apply MHX Preset** option (on by default); turn it off to leave the preset out. Pick **None** to keep rigs as MHX builds them.

## What a preset can't change

- **Bones the rig doesn't have** are skipped. For example, `foot.2` and `toe.2` exist only when the rig was converted with MHX's Ankle IK option on. Without it, other bones do that job.
- **Where the FACS face controls sit.** That is set when the controls are added, not by the preset.
- **Helper bones an older conversion lacks.**

For any of these, convert the figure to MHX again.

The orange of the FACS controls comes from the conversion. A preset saved from a rig that has it carries the colour to rigs that don't.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| Save MHX Preset is greyed out | Make an MHX rig active, with exactly one other armature selected. |
| "Set the Asset Folder in DAM's preferences first" | Choose an asset folder in DAM's preferences. |
| "The two rigs match, nothing to save" | The rigs you selected look the same. Check which one is active. |
| "skipped N bones the vanilla rig lacks" | Those bones aren't in the plain rig, so they weren't saved. Convert the plain rig with the same MHX options. |
| Apply MHX Preset is greyed out | Make an MHX rig active and pick a preset other than None. |
