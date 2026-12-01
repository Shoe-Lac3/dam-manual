# Garment morphs and props

How a wearable's own morphs come in, and how small parts stay on a garment or a figure: buttons on a jacket, ribbons on a shoe, a dagger in the hand.

Most of this happens when DAM imports the item, both when you store a product in the library and with **Import DUF** (sidebar **DAM** tab, or File > Import > DUF File).

## Garment morphs

The **Asset Morphs** option in the **Import DUF** dialog loads the item's own shape morphs, such as length, loose or open adjusters. It is on by default, and the library store always uses it.

- Morphs that only fit the item to other figures are left out.
- Controller dials drive the shapes under them, as in DAZ Studio. For example, a single control can move a left and a right shape.
- The item's own pose correctives come in and follow its bones, such as a skirt shape that reacts to the thigh bending.
- Correctives named like the figure's own (Genesis 8 JCMs, Genesis 9 body correctives) are left out here. They come from the figure with [Transfer Shapekeys](merge-rigs-and-shape-keys.md).
- Bones that morphs move, such as hair bangs or the temples of sunglasses, stay posable by hand on top of the morph.

## Locked fix morphs

Some vendors correct a wearable's shape with a hidden, locked morph that their file sets on. DAZ Importer skips hidden morphs, so the item would come in misshapen.

DAM adds these morphs into the mesh at import, at the value the vendor set: the basis and every shape key.

Clothing loaded from a DAZ scene file (a figure with its outfit) gets the same treatment for the clothing morphs dialled in that scene.

## Multi-item wearables

Some products load several items from one file, each on its own rig: hair with clips and chopsticks, shoes with ribbons.

- The library stores them as one asset, and they append together.
- Append and Fit fits each item. A piece that hangs on another item's bone, such as a ribbon on a shoe, rides that bone and isn't fitted itself.

## Buttons and parts that ride a garment

In DAZ, a button or buckle can "rigid follow" a patch of the garment's surface. DAM rebuilds this at import so the part follows the cloth without turning or tilting oddly:

- Each part hangs on a hidden empty named after it, ending in **Follow**, parented to the garment.
- The empty follows a patch of vertices on the garment, stored as vertex groups starting with **DAM Follow**.
- Don't delete those empties or vertex groups, or the part stops following.

When you fit the garment, these parts aren't reshaped. They move with the fitted cloth.

Parts the DAZ file parents straight to a garment, with no rig of their own, are moved with the garment by Auto Fit and kept on its surface. Select the garment with them when you fit. **Smooth Fit**, **Transfer Shapekeys** and **Merge Rigs** skip these parts.

## Append and Attach for hand props

Many DAZ props hang on a figure's bone: a dagger or a cup on the hand, a ring on a finger. Their file often poses the grip too. **Append and Attach** does both.

1. Select the figure in Blender, or pin it with the **Target** menu in the Library tab.
2. Select the prop in the Library tab.
3. Press **Append and Attach** under **Add to Scene**, or double-click the thumbnail.

What it does:

- Parents the prop to the same bone as in DAZ. Bone names are matched between Genesis 8, Genesis 9 and MHX rigs, so a Genesis 9 weapon goes into a Genesis 8 Female hand.
- Moves the prop with the hand on a shaped character. DAZ places the prop for the default figure, and a character's hand can sit several centimetres away.
- Poses the grip the prop's file sets, such as finger curls. Only the body is posed.

**Append and Attach** only shows for props whose DAZ file hangs them on a bone. Props that DAZ places in the hand with a separate pose preset have no bone in their file, so they only append, at the 3D cursor.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/append_attach_dagger.mp4" controls autoplay loop muted playsinline></video>
*Append and Attach: a dagger goes into the character's hand and the fingers close around it.* -->

## If something goes wrong

| Message or problem | What to do |
|---|---|
| A hand prop shows only **Append** | The prop was stored without its bone. Store it again from DAZ. |
| "Appended ... at the 3D cursor. It doesn't hang on a figure bone" | The prop's file doesn't attach it to a bone. Parent it yourself. |
| "... has no bone for ..." | The figure has no matching bone. Parent the prop yourself. |
| "Select the wearable these props hang on too" | Select the garment together with its buttons, then fit. |
| A button no longer follows the garment | Its **Follow** empty or **DAM Follow** vertex groups were deleted. Import the garment again. |
| A wearable comes in misshapen compared with DAZ | Check that it was imported with DAM, not DAZ Importer alone, so its fix morphs are added. |
