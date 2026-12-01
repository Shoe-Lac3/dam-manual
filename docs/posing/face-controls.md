# Face controls

DAM adds face controls that drive a figure's FACS morphs, and applies DAZ expressions whether the figure uses FACS, Genesis 8 face units or the controls.

## Add FACS Controls

In the sidebar's DAM tab, **Figure** panel. The button shows once FACS is loaded on the figure (**Load Standard Morphs** > FACS).

1. Select the figure's armature or body.
2. Set **Compact** if you want smaller widgets, with circles for the eyes, jaw, tongue and mouth corners. It is on by default.
3. Click **Add FACS Controls**. The controls are placed on the face and wired to the FACS morphs in one go.

- **Genesis 8.1 and Genesis 9**, plain DAZ rigs and MHX rigs.
- **The controls fit the figure as it looks now**, including its character shape.
- **Click again** to restyle the widgets after changing Compact. Bone positions and drivers stay.
- **Other ways to get them:** **Add Figure** with its Load Standard Morphs toggle on adds them, and **Import DBZ** has a **FACS Controls** option.

!!! note
    On Genesis 9, some FACS sliders have no control, such as Cheek Inflate, Jaw Clench, Mouth Sticky and Pupils Dilate. Sliders that Genesis 9 splits per side or per lip are reached only through the combined control. Dial those on the sliders.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/add_facs_controls.mp4" controls autoplay loop muted playsinline></video>
*Add FACS Controls, then moving the jaw and brow controls.* -->

## Expressions on a figure with controls

- **Eyes:** where a pose turns the eyes, the turn goes onto the **Eyes** control, so the controls keep working. When the two eyes look different ways, the difference goes on **l_Eye** and **r_Eye**. Eye-look sliders a preset sets go the same way.
- **Use Face Controls** (a pose option in the asset details, off by default): on Genesis 8.1, the expression goes on the controls instead of the FACS sliders, so you can adjust it by moving controls.
    - Sliders that pull one control opposite ways cancel out. A little Smile with more Frown becomes less Frown, so such expressions change slightly.
    - With **Clear Old Expression** off, the moves add to where the controls already are.
    - Genesis 9 expressions stay on the sliders.

## Genesis 8 face units and visemes

Genesis 8 expressions are made of face units (the Base Pose Head sliders) and visemes. Most of them only turn and move face bones.

- **Figure without Face Units loaded:** DAM poses the face bones directly. You don't need the Face Units or Visemes sets for expressions.
- **The few unit shapes** (lip and cheek correctives, cheek creases, dimples) load as morphs when the expression needs them, with **Load Missing Morphs** on.
- **Unique Shapes Only** in **Load Standard Morphs** (under Face Units) loads just those shapes ahead of time, without the Face Units and Visemes sliders. The dialog then shows Face Units as "(unique shapes loaded)".
- **Figure with Face Units loaded:** the expression dials the sliders, as in DAZ.

Limits: the scaling part of the F, S, T, TH and W visemes and of the tongue's In-Out and Narrow-Wide isn't carried over.

### Face Units to FACS

A pose option in the asset details, off by default. It puts a Genesis 8 face-unit expression onto FACS sliders where it can, so the expression stays adjustable with FACS dials or face controls.

- Needs FACS on the figure, and applies only to expressions DAM posed with face bones (Face Units not loaded).
- What FACS can't reach stays on the face bones. The tongue keeps the face units' pose.
- The message says how much FACS carries, for example "FACS carries 40% (20 sliders), face bones the rest".
- Greyed out for an expression already made of FACS sliders.

## Clear Old Expression

On by default. Before an expression goes on, the face sliders are set to 0, so the new one doesn't mix with the last.

- Body poses leave the face as it is.
- Strength settings such as Genesis 9's FACS Detail Strength are kept, since clearing them would switch their morphs off.

## Base Pose sliders

DAZ's Base Pose controls (Heeled Shoe, Tip Toes, Hand Fist, Knees Up, Neck Head Bend, Legs Spread and the rest) aren't loaded as sliders. When a pose sets them, DAM turns the bones as DAZ would and adds that to the pose. This also works for a Genesis 8 pose applied to Genesis 9.

The breast sliders reach shapes; they load like any other morph a pose needs.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| No Add FACS Controls button | Load FACS on the figure first (Load Standard Morphs). |
| "Load FACS shape keys on the body first" | The body has no FACS shape keys. Load FACS. |
| "… FACS morphs not found on this figure" | Some controls have nothing to drive. Load the full FACS set. |
| An expression doesn't move the jaw or eyelids | Those bones are held by FACS drivers. Load morphs with Make Bones Posable on. |
| Use Face Controls is greyed out | The pose has no expression. |
