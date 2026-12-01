# Merge Rigs and Transfer Shapekeys

Two buttons in the **Auto Fit** panel (3D Viewport sidebar, **DAM** tab) for garments that are already fitted. Both work the same way as Auto Fit: select the garments, select the figure last so it is active, and press the button. You must be in Object Mode.

## Transfer Shapekeys

Copies the figure's body shape keys onto the selected meshes, so they follow the morphs you dial on the figure afterwards: body shapes, character morphs and pose correctives (JCMs).

- Face shape keys are left out.
- The copies are driven by the same dials as the figure's own, as DAZ Importer's Transfer Shapekeys does.
- A shape key of the same name already on the garment is replaced.
- The garment's own version of a morph wins where its DAZ file says so. When the vendor turned **Auto Follow** off for a morph, DAM doesn't copy the figure's one over it, as in DAZ Studio. A copy left from an earlier transfer is removed.
- The status line says how many meshes were done.

It needs DAZ Importer enabled.

### Button or Fit Option

| Use | When |
|---|---|
| **Transfer Shapekeys** Fit Option | You know before fitting that the garment should follow body morphs. It runs as part of Append and Fit or Auto Fit. |
| **Transfer Shapekeys** button | You fitted without it, dialled a new body morph since, or the garment was fitted by DAZ. |

The button also works on figures that aren't Genesis 8 or 9. Make any mesh with shape keys active, or a rig: DAM copies from the rig's Genesis body, or else from its mesh with the most shape keys.

## Merge Rigs

A fitted garment keeps a rig of its own, parented to the figure's rig and following its bones. **Merge Rigs** moves the garment onto the figure's rig instead, leaving one armature for the figure and its clothes.

- Every mesh on that garment rig moves, even ones you didn't select.
- Bones the figure doesn't have, such as skirt or coat-tail bones, are copied into the figure's rig.
- The garment's morph dials that the figure also has are dropped, so the garment's morphs follow the figure's dials.
- The garment's rig is deleted.
- Works on plain DAZ figures and on MHX rigs.
- A mesh already on the figure's rig is skipped with "already on" and the figure's name.

It needs DAZ Importer enabled.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/merge_rigs.mp4" controls autoplay loop muted playsinline></video>
*Merge Rigs on a skirt: its bones move into the figure's armature in the Outliner.* -->

## If something goes wrong

| Message or problem | What to do |
|---|---|
| The buttons are greyed out | Hover over them for the reason. Select the garments, then the figure last, in Object Mode. |
| "DAZ Importer is not enabled" | Enable DAZ Importer in Blender's Preferences. |
| "... has no armature" from Merge Rigs | The active figure has no rig to merge into. |
| The garment doesn't follow a body morph you dialled | Press **Transfer Shapekeys** again; the morph wasn't on the figure when you last transferred. |
| A morph you expected wasn't copied | The garment's own file has Auto Follow off for it, so the garment keeps the vendor's version. |
