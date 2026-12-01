# Geograft presets

A product like Golden Palace ships hundreds of vendor sliders. A geograft preset records which of them to keep and how to group them, once per product. Merge Geograft then uses it, so every figure gets the same tidy set of sliders.

## Making a preset

1. On a scratch figure, run [Merge Geograft](geografts.md#merge-geograft) with every vendor slider ticked.
2. In the **Geograft Controls** panel (Properties editor, armature **Data** tab), turn on **Dev Mode**. The **Preset Editor** panel appears under it.
3. Click **Start Preset**. The editor fills with every visible vendor slider, in the vendor's groups, without their numbering.
4. Tick the sliders to keep, rename and regroup them (below).
5. Type a **Name** and click **Save Preset**.

Presets are saved in a **Geograft Presets** folder in your asset folder. **Load Preset** opens a saved one again for changes. Sliders the product has that the preset doesn't name are added unticked under **New In Product**.

## Editing in the panel

Each row is a group or a slider, with a keep tick. Slider rows show the slider itself, so you can try it on the figure.

- Click a row's name to select it. ++ctrl++-click adds or removes a row, ++shift++-click selects a range.
- Ticking a group ticks everything in it. A group shows ticked while everything inside is.
- Rename the active row in the **Name** field of the box below the list.

The buttons beside the list work on the selected rows:

| Button | What it does |
|---|---|
| New Group | Makes a group holding the selected rows, where the first of them was. |
| Remove Group | Removes the group; what was in it moves up a level. |
| Move Up / Move Down | Moves the active row. |
| Move to Group | Moves the selected rows into a group you pick from a search list. |
| Keep Selected / Untick Selected | Ticks or unticks the selected rows. |
| Open / Close All | Opens or closes every group. |

The box under the list explains the active slider:

- **Needs:** the morphs it loads with it.
- **Built on by:** kept sliders that use it. An unticked slider they use still loads, without a slider of its own.
- What keeping or dropping it changes: morphs, shapes and geograft bones.

The summary line counts the kept sliders, what they load, and the geograft bones no kept slider poses, which the merge removes.

While Dev Mode is on, the Geograft Controls panel shows the preset's layout with only the kept sliders, so you can see the result before saving.

## The editor window

**Open Editor Window** at the top of the Preset Editor opens the same preset in its own window, which is easier for long lists. Both stay in step: a change in one shows in the other.

| Control | What it does |
|---|---|
| **Preview** | Shows the Geograft Controls panel in Blender laid out the way this preset keeps it. |
| **Start Over…** | Fills the editor with every vendor slider, in the vendor's groups. |
| **Load…** / **Save Preset** | Opens or saves a preset for this geograft. |
| **New Group** / **Remove Group** | As in the panel. |
| **Keep** / **Drop** | Ticks or unticks the selected rows. |
| **Kept Only** | Shows only kept sliders. |
| **Reset Sliders** | Sets every slider back to its default value. |

- Drag rows to move them before, after or into a group.
- Double-click a name, or press ++f2++, to rename it.
- The bar at the bottom shows the totals and what dropping the active slider would unload. Click it to open the details.
- The window has its own undo: ++ctrl+z++ and ++ctrl+shift+z++.

Keys:

| Key | Does |
|---|---|
| ++ctrl+g++ | New group |
| ++delete++ | Remove the selected groups |
| ++k++ / ++d++ | Keep / drop the selected rows |
| ++alt+up++ / ++alt+down++ | Move the active row |
| ++ctrl+f++ | Find sliders |
| ++backspace++ or ++ctrl+r++ over a slider | Back to its default |

## Using a preset

Select the geograft, make the figure active and click **Merge Geograft**. Pick the preset from the **Preset** menu at the top of the dialog. The menu lists the presets made for that geograft.

The merge keeps the preset's sliders, laid out in its groups in the Geograft Controls panel and the Figure tab.

!!! tip
    Merge the scratch figure with everything ticked only once per product. After that, every merge with the preset loads just the sliders you kept, which is quicker.
