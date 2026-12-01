# HD detail

DAZ's HD morphs carry fine sculpted detail (wrinkles, pores, nipples, navels) on top of their base shape. DAM bakes that detail from DAZ's HD files into displacement maps and puts them on the figure, so it shows on a subdivided mesh in Blender.

The buttons are in the **Figure** panel of the DAM sidebar tab. Select the figure first.

!!! note
    Baking HD detail works on Windows only. On other systems Add Baked HD Detail is greyed out.

## Add Baked HD Detail

**Add Baked HD Detail** adds the HD detail of the morphs that were dialed in when the figure was exported from DAZ, or baked with [Bake Character](character-preview.md#bake-character).

The dialog lists the HD morphs it found, each with its value and HD level, for example *Victoria 9 HD Details (1, HD4)*.

| Option | Default | What it does |
|---|---|---|
| **Figure Scale** | Recorded on import | The DAZ figure scale. If it wasn't recorded, a warning shows: enter the scale the figure had in DAZ. |
| **Bake Into One Map** | Off | One map per mesh instead of one per morph, with no slider per morph. |

- Each morph gets a slider named **HD:** followed by its name, under Multipliers. It starts at the morph's value. Lower it to fade that morph's detail.
- Hidden HD morphs that a character turns on through its formulas, such as a character's HD navel, are found too.
- Values are limited as DAZ limits them, so a morph dialed and also pushed by its character isn't doubled.
- Each run replaces the earlier baked maps.
- Body and mouth share one slider per morph.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/add_baked_hd_detail.mp4" controls autoplay loop muted playsinline></video>
*Add Baked HD Detail on an imported character, then fading one HD slider.* -->

## Other ways HD detail comes in

| Where | What it adds |
|---|---|
| [Load Custom Morphs](loading-morphs.md#load-custom-morphs) with **HD Detail** on | A map per HD morph, named after the morph. Its strength follows the morph's slider, which is listed under Multipliers. |
| [Load Standard Morphs](loading-morphs.md#load-standard-morphs) > **FACS HD Detail** | A map per FACS morph that has HD. On Genesis 9 this is DAZ's FACS Details set, faded by **FACS Detail Strength**. |
| Load Standard Morphs > **HD Correctives** | The HD detail of a character's correctives, in the HD Correctives layer. |
| A [morph set](loading-morphs.md#morph-sets) | The same as Load Custom Morphs. |

Morphs made for another generation are skipped and named in the report.

## On the mesh

Each figure mesh with HD detail gets these modifiers:

| Modifier | Where | What it does |
|---|---|---|
| **HD Frame** | Before Subdivision Surface | Lets the detail follow the figure's shape and pose. |
| **HD Detail** | After Subdivision Surface | The detail of baked and custom HD morphs, one strength input per map. |
| **HD Correctives** | After HD Detail | The detail of FACS and character correctives. |

The HD Detail and HD Correctives modifiers have these inputs:

- **Vertex Group** limits the detail to a painted vertex group. **Invert Vertex Group** puts it where the group isn't painted.
- **Off Without Subdivision** (on) skips the layer while the mesh isn't subdivided, for example with Simplify or Subdivision at 0, so posing stays fast.
- The strength inputs are driven by the sliders. Change the slider, not the input.

On a body with a [merged geograft](geografts.md), the body's detail fades out towards the seam, so there's no hard edge where the detail stops.

## The HD cache

Bakes are kept in an **HD Morph Cache** folder in your asset folder. They're made from DAZ's base figure, not your character, so every character on the same base figure reuses them. Genesis 8 and 8.1 share them too. A morph is baked once; after that its maps are reused.

!!! warning
    Don't use Blender's **Find Missing Files** on HD maps. Every map's tiles have the same file names, so it picks tiles from other maps. DAM repairs the maps the next time you use Add Baked HD Detail, Load Custom Morphs, Remove HD Detail or Merge Geograft.

## Remove HD Detail

The trash icon beside Add Baked HD Detail is **Remove HD Detail**. Tick the maps to remove; each is listed with its mesh.

- **Remove Their Morphs** (on) also removes the morphs behind the maps: their sliders and shape keys, and any left and right halves their master drives.
- The HD Correctives layer isn't listed. Its maps go with their correctives through **Remove Morphs**.
- FACS's HD detail can also go on its own: Remove Morphs > FACS > **HD Detail**.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| Add Baked HD Detail is greyed out | Select a figure. Baking needs Windows. |
| "No baked HD morphs on this figure" | The figure was exported with no HD morphs dialed in. Use Load Custom Morphs for HD morphs. |
| "Figure scale wasn't recorded on import" | Enter the figure's DAZ scale in **Figure Scale**. |
| "Skipped, no mesh of the figure they're made for" | Those morphs are for another generation of figure. |
| The detail doesn't show | Check the Subdivision Surface modifier is on and above level 0, and the **HD:** slider isn't at 0. |
| Detail appears on the wrong places after Find Missing Files | Run Add Baked HD Detail again to repair the maps. |
