# Character Preview

Try DAZ characters and shaping morphs on a figure and blend them, like dialing characters in DAZ Studio's Shaping pane. When you like the result, **Bake** makes it the figure's own shape.

The preview is the **Shaping** view of the [Figure tab](figure-tab.md) in the Asset Library window.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/character_preview.mp4" controls autoplay loop muted playsinline></video>
*Blending two characters in the Shaping view, then Bake.* -->

## What it works on

- Genesis 8, 8.1 and 9 figures on DAZ Importer's own rig. Create the character first, bake it, then convert to MHX.
- The figure's DAZ file must be in your content library.
- Not on a body with a merged geograft, since its mesh no longer matches its DAZ file. Shape the character before merging.
- Not on clothing or props: a garment's own rig has no Shaping button.

## Add Figure

**Add Figure** at the top of the **Figure** panel in the DAM sidebar tab adds DAZ's own base figure: **Genesis 9**, **Genesis 8.1 Female** or **Genesis 8.1 Male**.

- It comes with its anatomy, as in DAZ: eyes, mouth, eyelashes, tear and brows on Genesis 9; eyelashes and tear on Genesis 8.1.
- The morphs DAZ's base figure turns on (such as Mouth Realism) are added as Character Preview dials, so the figure equals a fresh one in DAZ.
- The shape key icon beside Add Figure is **Load Standard Morphs**. When it's on, Add Figure also loads FACS, Joint Correctives (with fingers and toes) and Flexions, and adds FACS Controls. It's off by default, since it makes adding a figure slower.
- The eye icon beside it is **Eye Refraction**. When it's on, the new figure's eyes get Thin Walled off and Eye Refraction on, so the eye moisture wraps around the eye. It's off by default, which matches DAZ.

## The Shaping view

Click **Shaping** in the Figure tab's top bar. The first time, DAM looks through your content libraries for the figure's morphs. This can take a while on a big library; later opens are quick.

The tree on the left sorts what it finds:

| Section | What's in it |
|---|---|
| **People** | Everything DAZ lists under People, split into **Characters** (whole characters), **Heads**, **Bodies** and **Details** (hands, feet, eyes and other regions). |
| **Head** | Head, Face, Eyes, Eyelashes, Nose, Mouth, Ears and Neck shapes. |
| **Body** | Full Body, Chest, Waist, Hip, Back, Arms, Hands, Legs and Feet shapes. |
| **Other** | Clothing shapes and other groups. |

- Shapes are listed under their product.
- **Find morphs** searches every section at once.
- Genesis 8.1 also lists Genesis 8 morphs of the same sex. A product that ships both copies is listed once.
- Morphs that scale bones show a **Scale** mark.

Top bar buttons:

| Button | What it does |
|---|---|
| **Libraries** | Chooses which content libraries to look in. Switch off libraries you don't use for characters. |
| **Rescan** | Looks through the libraries again for new characters, or for HD files or pictures added beside existing ones. |
| In Preview | Shows or hides the In Preview column, with the number of dials in use. |

## Dialing

- **Drag a row's slider** to put that dial in the preview. The figure changes live, with its eyes, mouth, lashes, brows, clothing and hair following.
- **Double-click a name** (or right-click > **Show Alone**) to set that dial to 100% and every other dial to 0.
- Right-click > **Show in Explorer** opens the folder of the dial's `.dsf` file.
- Dials that go both ways, such as Head Asymmetry, fill from the middle.
- When a character dial pushes its body and head morphs, as DAZ does, those rows fill green. Dragging one sets its total; the character dial gives the rest.
- Joint positions and bone scales change as in DAZ. Joints move when you let go of the slider.
- Values are limited as DAZ limits them, also when several dials push the same morph.
- Dials are never keyed. Ctrl+Z in Blender takes a change back.

If a dial's own morph is already loaded on the figure (for example with Load Standard Morphs), the dial drives that slider instead.

## HD chips

A dial with a matching HD dial in the same product shows an **HD** chip. Click it to include that HD dial at the same value. Chips start off, so a dial does what it does in DAZ on its own.

The preview shows the HD dial's shape at base resolution. The fine detail comes after baking, with **Add Baked HD Detail**: see [HD detail](hd-detail.md).

## The In Preview column

The column on the right lists the dials in use. Drag its left edge to make it wider.

| Control | What it does |
|---|---|
| **⟲** | Sets every dial back to 0. |
| **Clear** | Takes every dial out of the preview and puts the figure back as it was. |
| **✕** on a row | Takes that dial out of the preview. |
| **Bake** | Bakes the blend into the figure. See below. |

The dials in use also show as a **Character Preview** section in the Morphs view.

## Bake Character

**Bake** makes the blend the figure's own shape and skeleton.

- The shape goes into the Basis. Every other shape key keeps its own shape.
- Moved joints and bone scales stay in the rest pose.
- The figure is recorded as if it had been exported from DAZ with these characters dialed in. So **Load Standard Morphs** > **Character Correctives** finds their correctives, and **Add Baked HD Detail** finds their HD detail.
- Pose-driven correctives come with Character Correctives after the bake, not in the preview. Load Joint Correctives first, since the character's correctives build on them.

!!! warning
    A bake can only be taken back with ++ctrl+z++. Save first if you may want to keep dialing later.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| No **Shaping** button | The rig is MHX, or a garment's rig. Use the figure's plain DAZ rig. |
| "Character Preview works on figures before MHX conversion" | Shape and bake on the plain rig, then convert to MHX. |
| "The figure's mesh no longer matches its DAZ file (a merged geograft?)" | Shape the character before merging the geograft. |
| "The figure's DAZ file isn't in the content library" | Install the base figure in a content library DAZ Importer knows. |
| "Set a dial above 0 first" | Bake needs at least one dial in use. |
| A new character doesn't show | Click **Rescan**, and check the library isn't switched off under **Libraries**. |
