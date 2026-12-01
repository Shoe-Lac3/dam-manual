# Performance tips

How to keep playback and posing quick on DAZ figures, especially with several figures, HD detail and hair in one scene.

## Animate on the unsubdivided mesh

The biggest win. Turn on **Simplify** in Scene Properties and set its viewport **Max Subdivision** to 0 while you animate. Setting a figure's Subdivision Surface **Levels Viewport** to 0 works too, for that figure alone.

With no subdivision in the viewport, DAM's HD modifiers skip their work:

- **HD Detail** and **HD Correctives** pass the mesh through unchanged.
- **HD Frame** does nothing in the viewport while no HD layer needs it.
- Renders use the render subdivision level, so they keep the HD detail.

Turn Simplify off, or raise the level, to see the HD detail again.

### Off Without Subdivision

Each HD layer modifier (**HD Detail**, **HD Correctives**) has an **Off Without Subdivision** input, on by default. That's what makes the layer skip itself on an unsubdivided mesh.

Untick it only when you need the HD shape on the unsubdivided mesh, for example when a cloth simulation collides with the body. That layer then costs time on every frame.

### Hiding the HD modifiers

The HD modifiers' viewport icons are yours. Hiding **HD Frame**, **HD Detail** and **HD Correctives** in the viewport is the fastest playback of all, and DAM leaves them as you set them.

## What you don't need to do

- **Don't remove morph sets for speed.** Standard morphs, JCMs, flexions and FACS cost almost nothing per frame, even all loaded at once. Removing or muting them won't make playback noticeably faster.
- **Don't remove HD correctives that aren't firing.** An HD map whose morph is at 0 is skipped.

## Posing

Particle hair is most of what makes a figure slow to update while you pose.

- DAM already turns off the figure's hair, Subdivision and Multires in the viewport while it applies a pose or loads morphs, and puts them back afterwards. You don't need to do it yourself for those.
- When you pose by hand on a heavy figure, hide its hair systems in the viewport (modifier or particle system viewport toggle) until you're done.

### MHX FK/IK snapping

Use the snap buttons in the Asset Library window's **Figure** tab (Rig view) rather than MHX's own panel.

- MHX's own snap hides and re-shows everything else in the scene for each limb, which is slow in a big scene. DAM's buttons leave the rest of the scene alone and give the same result.
- MHX's animation dialogs (frame ranges) still open in Blender and run MHX's way.

## Materials

- Keep **Material Swatch Icons** on in DAM's preferences. Blender otherwise re-renders material preview balls after every preset you apply.

See also [Troubleshooting and FAQ](troubleshooting.md).
