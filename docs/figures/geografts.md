# Geografts

A geograft (Golden Palace, the Genesis 8 Female genitals and similar) replaces part of a figure's mesh. DAM fits it, carries the figure's morphs onto it, merges its rig and merges it into the body, much as DAZ Studio joins a geograft when you load it onto a figure.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/merge_geograft.mp4" controls autoplay loop muted playsinline></video>
*Merge Geograft with a few vendor sliders picked, then dialing one in the Figure tab.* -->

## Merge Geograft

1. Bring the geograft in on its own: append it from the library (it isn't fitted on the way in), or import it with DAZ Importer.
2. Select the geograft, then make the figure active.
3. In the DAM sidebar tab, open the **Auto Fit** panel and click **Merge Geograft**.
4. If the geograft has vendor sliders, pick the ones to keep (see below) and click OK.

What it does, in order:

- Fits the geograft to the figure, including the figure's character shape, unless it's already fitted.
- Carries the figure's morphs onto it: the geograft's own versions of figure morphs, and the character's correctives, so the seam moves with the body.
- Loads the vendor sliders you picked.
- Merges the geograft's bones into the figure's armature, plain or MHX.
- Places the geograft's UVs on the UDIM tile of the body faces it replaces, so it continues the torso texture.
- Merges the geograft into the body.
- Adds a **Geograft** vertex group that ramps from the seam into the geograft. The body's [HD detail](hd-detail.md) uses it to fade out at the seam.

You can merge several geografts at once: select them all, then make the figure active.

!!! warning
    The merge changes the body's mesh for good. Use ++ctrl+z++ to take it back. Shape the character with [Character Preview](character-preview.md) before merging: it doesn't work on a merged body.

## Picking vendor sliders

When the geograft has vendor morphs, Merge Geograft first opens a picker. It lists the vendor's sliders in their DAZ groups: the figure's sliders under the product name, and the geograft's own under the geograft's name.

- Tick a group to tick everything inside it. You can then untick single sub-groups or sliders.
- Each group shows how many of its sliders are ticked.
- The last line counts what your picks will load.
- **Own Layout** tidies the groups to one level, without the vendor's numbering.
- With nothing ticked, the geograft merges with no vendor sliders.
- **Preset** picks a saved [geograft preset](geograft-presets.md) instead. The tick list is then hidden.

Only the sliders you pick, and the morphs they need, are loaded. Bone chains that only unpicked sliders pose, such as tentacles, are removed from the merged figure.

## Load Geograft Morphs

**Load Geograft Morphs** sits under Merge Geograft when one separately imported geograft with its own armature is selected, and its morphs aren't loaded yet. It loads all of the geograft's own morphs onto it.

Use it to store a geograft in the library ready to merge: load its morphs, then store it with its armature using **Store Selected**. Merge Geograft loads the morphs itself when they're missing, so this step is optional.

## Geograft Controls

After a merge with vendor sliders, the sliders appear in two places:

- In the [Figure tab](figure-tab.md) of the Asset Library window, as Geograft Controls cards.
- In the **Geograft Controls** panel: Properties editor, armature **Data** tab of the figure. If Personal Toolbox is installed, it sits under its Runtime Morphs panel.

The panel shows the sliders in collapsible sections. The header row and each section have the same tools:

| Button | What it does |
|---|---|
| Checkbox | Shows only the sliders in use (away from their default, or driven) in this section. |
| **X** | Returns the sliders to their default value. |
| Key | Keys the sliders on this frame. |
| Unkey | Removes this frame's keys from the sliders. |

- **Own Layout** switches between DAM's tidy grouping and the vendor's full group paths.
- **Dev Mode** shows the [Preset Editor](geograft-presets.md).
- When something drives a slider, its final value shows beside it.

## Repair Geograft UVs

**Repair Geograft UVs** places a merged geograft on each of the body's UV maps, where the torso texture continues onto it. Use it on a body merged earlier, or merged by DAZ Importer alone, whose geograft sits in the wrong place on a UV map.

It's in **Material Properties** > **DAM**, shown for meshes with a merged geograft. Work in Object Mode.

- Golden Palace and the Genesis 8 Female genitals are found in your DAZ library by themselves.
- For other geografts, a file browser opens: pick the geograft's `.dsf` or any file in its UV Sets folder.
- It overwrites the geograft's place on those UV maps.

Merge Geograft already does this for the figure's other base UV map, so freshly merged figures don't need it.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| Merge Geograft is greyed out: "Also select a DAZ geograft" | Select the geograft as well as the figure. |
| "Make a Genesis 8 or 9 figure the active object" | Make the figure, not the geograft, the active object. |
| "'…' is made for Genesis 9, '…' is Genesis 8" (or similar) | The geograft is for another figure. Use the version made for this figure. |
| "'…' is rigged for …" | The geograft's rig is for another generation. Use the version made for this figure. |
| Merge Geograft is greyed out: "Enable DAZ Importer" | Enable DAZ Importer. |
| Append and Fit refuses the geograft | That's intended. Append it, then use Merge Geograft. |
| The geograft shows the wrong part of the skin texture | Run **Repair Geograft UVs**. |
