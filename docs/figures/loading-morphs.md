# Loading morphs

Load DAZ's standard morph sets, vendor bend products and your own morph files onto a figure, and take them off again. The buttons are in the **Figure** panel of the DAM sidebar tab. Select the figure (its armature or its body) first.

## Load Standard Morphs

**Load Standard Morphs** opens a list of DAZ's standard sets for the figure's generation. Tick what you want and click OK.

| Set | Genesis 8 | Genesis 8.1 | Genesis 9 |
|---|---|---|---|
| **Face Units**, **Expressions**, **Visemes** | Yes | Yes | |
| **FACS**, **FACS Expressions** | | Yes | Yes |
| **PowerPose**, **Anime**, **Body**, **Masculine**, **Feminine** | | | Yes |
| **Body Shapes** | Yes | Yes | |
| **Joint Correctives**, **Flexions** | Yes | Yes | Yes |

- **FACS** and **Joint Correctives** are ticked by default.
- Sets already on the figure are greyed out and marked **(loaded)**. Run the dialog again later to add more.
- **Make Bones Posable** (on by default) keeps bones that morphs move posable.

Some sets have options under them:

| Option | Under | What it does |
|---|---|---|
| **Unique Shapes Only** | Face Units | Loads only the few face unit shapes. Expressions then pose the face bones directly, without Face Unit and Viseme sliders. |
| **FACS HD Detail** | FACS | Adds the HD detail of the FACS morphs. Off by default. On Genesis 9 it loads DAZ's FACS Details set too, so that set has no row of its own. See [HD detail](hd-detail.md). |
| **Finger and Toe JCMs** | Joint Correctives | Also loads the joint correctives for fingers and toes. On by default. Tick it later to add them to JCMs loaded without them. |
| **Character Correctives** | Joint Correctives | Also loads the correctives of the characters dialed into this figure. |
| **HD Correctives** | Character Correctives | Includes the character correctives that have HD detail. |
| **Zev0 Bend Control**, **K.H. Ultimate Natural Bend** | Joint Correctives | Genesis 8 and 8.1 only. See [Bend products](#bend-products). |

## Body Shapes (Genesis 8 and 8.1)

**Body Shapes** loads DAZ's standard body shapes, such as Height, Heavy and Breasts Size, into a **Body Shapes** category. The bone scale dials, such as Arms Length, are left out.

- The row shows **(N left)** when some are already on the figure, and **(loaded)** when all are.
- Height, Torso Length and Legs Length move the hip too, so the feet stay on the floor, as in DAZ.

On Genesis 9, use DAZ's **Body** set instead.

## Character Correctives

A character from DAZ often ships its own correctives that refine the standard JCMs, FACS or expressions. **Character Correctives** finds them for the characters dialed into the figure when it was imported, or baked with [Bake Character](character-preview.md#bake-character).

- The row shows how many files are left to load. With none, it's greyed out.
- It loads a character's JCM correctives only when Joint Correctives are on the figure or ticked. FACS and expression correctives follow their own sets the same way.
- A corrective that needs a morph the figure doesn't have yet is skipped. Load that morph's set, then run the dialog again to pick it up.
- Untick **HD Correctives** to leave out the ones with HD detail. A later run with it ticked adds just those.

## Bend products

On Genesis 8 and 8.1, the dialog offers **Zev0 Bend Control** and **K.H. Ultimate Natural Bend** under Joint Correctives, when they're installed in your DAZ library.

- They need the JCMs, so they're greyed out until Joint Correctives are on the figure or ticked.
- Each loads into a category named after the product, with its master sliders at the top.
- The masters start at 1, which switches the product on: **Bend Controller**, **Hip Bend Controller**, **U.N.B.Ms G8F** and **UNBM G8M**. Setting Zev0's **Bend Controller** to 0 switches its knee and thigh correctives off.
- A row reads **(not installed)** when the product isn't in your library.

## Load Custom Morphs

**Load Custom Morphs** loads any DAZ morph files (`.dsf`) onto the figure, with their HD detail. The file browser opens in the figure's Morphs folder. Pick one or more files.

| Option | Default | What it does |
|---|---|---|
| **Category** | Custom | The morph category the sliders are listed under. |
| **Include Driven Morphs** | On | Also loads the morphs the picked ones drive, such as left and right halves. |
| **Always Expose Child Sliders** | Off | Gives left and right halves their own sliders even when you picked only the master. |
| **HD Detail** | On | Adds the HD detail of HD morphs. See [HD detail](hd-detail.md). |
| **Figure Scale** | From import | The DAZ figure scale, used for the HD detail. |

- Morphs made for another generation are skipped: Genesis 9 morphs never load onto a Genesis 8 figure, and the other way round. Genesis 8 morphs do load onto Genesis 8.1.
- Files that drive nothing are skipped and named in the report.

## Morph sets

A morph set saves a group of HD morphs as a library asset, so you can put the same morphs on another figure in one click.

1. Load the morphs with **Load Custom Morphs**.
2. Click the library icon beside it: **Save as Morph Sets**.
3. Each slider tree on the figure is offered as its own set, named after its top slider. Untick what you don't want, rename sets, and pick a thumbnail if you like.
4. Tick **Save as One Set** to save the ticked rows together, under one name and one thumbnail.

A set saves the morphs as they are on the figure: with or without their child sliders.

To use a set, select it in the Library tab of the Asset Library window and click **Apply to Figure** in the asset details. It loads the morphs onto the target figure and sets the set's top sliders to 1.

!!! note
    Morph sets hold HD morphs loaded with Load Custom Morphs. Save as Morph Sets is greyed out on a figure without them.

## Remove Morphs

The trash icon beside Load Standard Morphs is **Remove Morphs**. Tick the sets to remove. Each shows a count of its files.

- Custom categories are listed as **Custom:** followed by the category name.
- Parts of a set are listed under it: **Finger and Toe JCMs**, **HD Correctives** (a character's correctives with HD), and **HD Detail** (FACS's HD maps only; the FACS morphs stay).
- **Delete Shape Keys** (on) deletes the sets' shape keys too, not only their drivers.
- Properties that other morphs still read are kept. The report says how many.
- HD morphs loaded with Load Custom Morphs aren't removed here. Use **Remove HD Detail**: see [HD detail](hd-detail.md).

## If something goes wrong

| Message or problem | What to do |
|---|---|
| Load Standard Morphs is greyed out | Select a Genesis 8, 8.1 or 9 figure, and enable DAZ Importer. |
| A set's row is greyed out | It's already loaded, or it needs Joint Correctives first. |
| "Choose an asset folder in DAM's preferences first" | Set the asset folder before saving morph sets. |
| A corrective you expected didn't load | It needs a morph that isn't on the figure. Load that morph's set, then run Load Standard Morphs again. |
