# The Target menu

The **Target** menu picks the figure that the Library tab's actions go to. Pin one figure and keep trying assets on it, whatever is selected in Blender.

It sits in the Library tab's top bar, beside the **Type** menu. The button shows the current choice: **Target: Active** or **Target: *figure name***.

## Follow Active or a pinned figure

Click the button to open the menu. It lists:

- **Follow Active**: use the figure selected or active in Blender. This is the default.
- **The figures in the scene**, by their armature's name. Click one to pin it.

A tick marks the current choice. Click the button again to close the menu.

| Target | Where assets go |
|---|---|
| **Follow Active** | The figure you selected in Blender: its armature, its body, or anything parented to it. |
| A pinned figure | Always that figure. Selecting other things in Blender doesn't change it. |

!!! tip
    Pin the figure while you try on clothes, hair or poses. You can then click around the scene in Blender without losing your target.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/target_pin.mp4" controls autoplay loop muted playsinline></video>
*Pinning a figure, then fitting two garments while other objects are selected in Blender.* -->

## What uses the target

| Action | Uses the target |
|---|---|
| **Append and Fit**, **Append and Attach**, outfit parts | Yes |
| Poses: **Apply**, **Body**, **Expression**, **Blend** | Yes |
| Morph sets: **Apply to Figure** | Yes |
| Shells: **Apply** and **Remove** | Yes |
| Material presets: **Apply** | Yes. With a figure pinned, the preset goes on the figure's body. With **Follow Active**, it goes on the active mesh or figure. |
| **Append** | No. It adds the asset at the 3D cursor. |
| Skies: **Apply to Scene** | No |
| **Store Selected…** | No. It stores what's selected in Blender. |

While an action runs on a pinned figure, DAM selects the figure for it. Your selection in Blender comes back afterwards, unless the action selected something new, such as an appended garment.

## Which figure the details say

The line at the bottom of the asset details shows what the next action will use:

- With **Follow Active**: **Active:** the active object, **Figure:** the figure found from your selection, and how many objects are selected.
- With a pinned figure: **Target:** the pinned figure instead of Figure.

## Each blend keeps its own target

The pin belongs to the blend file you're working in.

- Linking the window to another Blender brings back the pin you chose for that Blender's file, or **Follow Active** if you never pinned one there.
- Saving the file for the first time, or with **Save As**, keeps the pin.
- The pin is only in this window. The **Figure** tab has its own figure picker, which doesn't change with it.

## When the pinned figure is missing

If the pinned figure was renamed, deleted, or isn't in the current scene or view layer:

- The **Target** button shows in the warning colour.
- Buttons that need a figure are greyed out. Their tooltip says the figure isn't in this scene.
- An action that still reaches Blender stops with "The target *name* isn't in this scene. Pick another target". Nothing goes to another figure by mistake.

Open the menu and pick the figure again, or choose **Follow Active**.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| The menu says "No figures in this scene" | Import a DAZ figure first, or switch to the scene that has it. |
| The Target button shows in the warning colour | The pinned figure was renamed or isn't in this view layer. Pick it again. |
| Append and Fit is greyed out with **Follow Active** | Select the figure in Blender, or pin it. |
| A material preset went on the wrong mesh | With **Follow Active** it goes on the active object. Pin the figure to send presets to its body. |
