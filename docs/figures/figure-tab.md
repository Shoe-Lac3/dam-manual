# The Figure tab

The **Figure** tab of the Asset Library window shows one figure's morph sliders and, on MHX rigs, its rig controls. It works alongside DAZ Importer's DAZ Runtime panels and MHX's panels, which stay where they are.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/figure_tab_sliders.mp4" controls autoplay loop muted playsinline></video>
*Dialing and keying morphs in the Figure tab.* -->

## Picking the figure

The **Figure** button at the top left picks which rig the tab shows.

- **Follow Active** (the default) shows the rig of the object active in Blender: the armature itself, or the armature a selected mesh is parented to.
- Pick a figure from the list to keep the tab on it, whatever is selected in Blender.
- Figures are listed first, with the rigs hanging on them (such as a garment's own rig) indented under each. Other rigs with morphs follow.
- Selecting a hair or garment with its own rig shows that rig's morphs.

When a rig has more than one view, a switch in the top bar changes between them:

| View | Shown for | What it holds |
|---|---|---|
| **Morphs** | Rigs with morph sliders | Every morph section, as cards |
| **Rig** | MHX rigs | FK/IK, snapping, bone collections and MHX's animation tools |
| **Shaping** | Genesis figures not yet converted to MHX | [Character Preview](character-preview.md) |

## Morphs view

Each section is a card: DAZ Importer's sets in the DAZ Runtime order (Face Units, Expressions, FACS and its groups, JCMs, Flexions, Multipliers and so on), then your custom categories, then the [Geograft Controls](geografts.md#geograft-controls) of a merged geograft. Click a card's header to open or close it.

The top bar:

| Control | What it does |
|---|---|
| **Find sliders** | Shows sliders whose name or section matches the words you type. |
| **Active Only** | Shows only sliders set away from their default, or driven to a value, in every section. |
| **Open All** / **Close All** | Opens or closes every card. |
| **Reset All** | Sets every morph slider of the figure back to its default. |

The tree on the left lists the sections with how many sliders each has and how many are in use. It hides in a narrow window.

Each card header has four small buttons:

| Button | What it does |
|---|---|
| **●** | Shows only this section's sliders that are set or driven. |
| **⟲** | Resets this section's sliders to their defaults. |
| **◆** | Keys this section's sliders on the current frame. |
| **◇** | Removes this frame's keys from this section's sliders. |

A section with a strength setting (DAZ Importer's **Adjust** sliders, such as Adjust FACS) shows it as **Strength** at the top of the card.

## Using the sliders

The sliders work like Blender's number fields:

- Drag to change. Hold ++shift++ for finer control, ++ctrl++ to snap to steps.
- Click without dragging to type a value.
- With the pointer over a slider: ++backspace++ or ++ctrl+r++ sets it back to its default, ++i++ keys it, ++alt+i++ removes its key.
- Colours follow Blender: green when animated, yellow when keyed on this frame, purple when driven.
- When something else pushes into a slider, its final value shows to the right.

Letting go of a slider makes one undo step, so ++ctrl+z++ in Blender takes the whole drag back. If Blender's **Auto Keying** is on, the release also keys the slider, as Blender would. Resetting a section keys it the same way.

!!! note
    Shape key categories that DAZ Importer lists under Mesh Shape Keys aren't shown here. Use DAZ Importer's panel for those.

## Rig view (MHX)

The Rig view gives an MHX rig's controls as cards. **MHX Runtime** must be enabled for the snap and switch buttons.

| Card | What's in it |
|---|---|
| **Arms**, **Legs** | Per side: an **FK** / **IK** switch, **IK** influence, **Snap FK** and **Snap IK**, **Hinge** and **Unhinge**, **Stretch**. Arms add **FK follows hand** and **IK follows hand**; legs add **Ankle IK** and **Small toes on tarsal**. |
| **Fingers** | FK/IK and IK influence per side, and **Snap**. |
| **Spine, Neck And Gaze** | Spine and neck FK/IK, **Snap FK** / **Snap IK** for the spine, **Snap Spine**, neck and gaze follow switches. |
| **Tongue**, **Shaft** | Shown when the rig has them: FK/IK and a snap button. |
| **Whole Rig** | **Set FK All**, **Set IK All**, **Snap FK All**, **Snap IK All**, **Switch Collections**, **Snap Rotation**, **Limits**, **Enforce Limits**, and **Clear** buttons for IK twist, fingers, feet, tongue and face. |
| **Bone Collections** | **Show All**, **Hide All**, and a button per collection, in MHX's left/right pairs. |
| **Animation** | MHX's animation tools. Each opens its options in Blender. |

A rig made by an older MHX shows **Update Needed** with **Update MHX** buttons. Update it before using the controls.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Make a figure (its armature or a mesh on it) active in Blender, or pick one above" | Select the figure in Blender, or pick it with the **Figure** button. |
| "Morph drivers are off on this figure" | DAZ Importer's Disable Drivers is on. Click **Enable Drivers** in the warning bar. |
| "Enable MHX Runtime in Blender for the snap and switch tools" | Enable the MHX Runtime add-on. |
| The Figure button shows in the warning colour | The pinned figure was renamed or isn't in the scene. Pick it again, or choose Follow Active. |
| "This rig has no morph sliders" | Load some with [Load Standard Morphs](loading-morphs.md). |
