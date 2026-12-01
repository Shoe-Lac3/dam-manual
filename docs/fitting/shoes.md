# Shoes

Shoes fit like any other wearable, with **Append and Fit** or **Auto Fit**. DAM does a few extra things for them: it poses the feet for heels, keeps soles and heels rigid when a shoe comes from the other generation, and drives the shoe's own foot shapes.

DAM treats an item as footwear when it is weighted to the feet and toes and to nothing above the thighs. Boots count, thigh-high ones included.

## Heeled shoe poses

In DAZ Studio, loading heels turns the figure's feet onto tiptoe. **Append and Fit** does the same after fitting.

- The pose comes from the shoe's own file: the **Heeled Shoe** control, foot and toe angles, tiptoe and toe spread, whatever the vendor set.
- Some products ship the heel pose as a separate pose preset next to a shoe that sets none. DAM finds that preset in the product and uses it. If the product has several foot presets and DAM can't tell which belongs to the shoe, it uses none.
- Only the body is posed. The face is left as it is.
- Keys are added only when Blender's Auto Keying is on.
- On an MHX rig, legs that were in IK stay in IK, matched to the new feet.
- The status line says how many bones were posed, for example "Appended and fitted Abby Heels, posed 6 bones for it".

!!! note
    The sidebar **Auto Fit** button doesn't pose the feet. Use **Append and Fit**, or pose the feet yourself.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/heeled_shoe_pose.mp4" controls autoplay loop muted playsinline></video>
*Append and Fit on high heels: the shoes fit and the feet go onto tiptoe.* -->

## Shoes from the other generation

A Genesis 9 shoe fits a Genesis 8 Female figure, and a Genesis 8 Female shoe fits Genesis 9. Vendors resize and turn the whole shoe between generations rather than reshape it, so DAM does the same where it matters:

- **Soles and heels stay rigid.** Each shoe of the pair turns, scales and moves as one piece where the vendor's rigidity map marks it rigid (usually sole and heel). Without a map, the parts away from the skin stay rigid. Straps and uppers that touch the skin still follow the foot.
- **The shoe keeps its own weights.** Genesis 8 and Genesis 9 use different foot bones for the heel and the ball of the foot. DAM renames the shoe's weights by part of the foot, so the heel stays straight in the heel pose.
- **Smoothing stays off the rigid parts.** The **Smooth Fit** shape key smooths only the parts that follow the skin.

## Shoe correctives

Many shoes carry shapes that react to the foot bending, such as a flat-foot or foot-bend shape. DAZ Importer leaves some of them without a driver. Auto Fit drives them from the figure's foot bones, on every shoe it fits.

Across generations, a shoe also carries copies of its own figure's foot and toe correctives. DAM drives those from the new figure's feet too.

When you use **Transfer Shapekeys** on such a shoe (the Fit Option or the button), the new figure's own foot correctives also come in. They answer the same bend as the shoe's copies, and with both on, straps can sink into the instep. So DAM loads the figure's ones muted.

!!! tip
    Which of the pair looks better depends on the shoe. Pose the foot, then in the shoe's **Shape Keys** list try muting the shoe's copy and unmuting the figure's corrective. Keep whichever creases less.

## Tips

- Leave **Shrinkwrap** off in the Fit Options for shoes. It crumples the toes.
- Keep **Strength** at 0 when you press **Smooth Fit** on a shoe you want to hug the foot. See [Auto Fit](auto-fit.md#smooth-fit-button-and-strength).

## If something goes wrong

| Problem | What to do |
|---|---|
| Shoes fitted but the feet stayed flat | The shoe was fitted with the sidebar **Auto Fit**. Use **Append and Fit**, or pose the feet with the figure's Heeled Shoe control. |
| The feet stayed flat after Append and Fit | The shoe's file and its product set no heel pose. Pose the feet yourself. |
| Toes look crumpled | Turn **Shrinkwrap** off and fit again. |
| A strap sinks into the instep or the toe box creases when posed | Swap which corrective is muted, as in the tip above. |
| A Genesis 9 shoe won't fit Genesis 8 Male | That pairing isn't supported. |
