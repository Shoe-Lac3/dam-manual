# JCMs On and Multipliers

Some DAZ morphs are switches or fading dials that other morphs multiply by. DAZ Importer lists them under **Multipliers** in its DAZ Runtime panel, and often sets them to 0, which leaves correctives switched off. DAM fixes these for you, so the figure's correctives fire as they do in DAZ.

You don't need to press anything. DAM does this after a DAM import, after **Load Standard Morphs** and after every morph load. A figure imported without DAM gets it the next time you load morphs onto it with DAM.

## JCMs On (Genesis 8 and 8.1)

DAZ's **JCMs On** switch (Base Joint Correctives) is on in DAZ, but DAZ Importer creates it at 0. That turns off the shoulder, collar and other base JCMs it multiplies.

- DAM builds JCMs On into those correctives at 1 and removes the slider.
- To turn the JCMs off, remove them with **Remove Morphs**. See [Loading morphs](loading-morphs.md#remove-morphs).

## Genesis 9 strength settings

On Genesis 9, three strength settings sit together under **Multipliers**:

| Slider | DAZ's default | DAM's default |
|---|---|---|
| **FACS Detail Strength** | 0 | 1 |
| **Flexion Automatic Strength** | 0 | 1 |
| **Base Joint Correctives** | 1 | 1 |

- Each runs from 0 to 1, and the value the morphs read is held to that range, even when a key or script sets it outside.
- A value you set to 0 yourself is kept.
- With **Flexion Automatic Strength** at 1, the flexion morphs follow the arm's pose by themselves, as in DAZ with automatic flexion on.

## Characters baked into the figure

When a figure is exported from DAZ with a character dialed in, that character's correctives multiply by the character's own body or head dial. DAZ Importer puts those dials on the Multipliers list at 0, so the correctives never fire.

- DAM builds each dial into its correctives at the value it had in DAZ, and removes the slider.
- These dials aren't offered as sliders on purpose: the correctives and their HD detail are only right at the value the figure was baked with.
- When you load more correctives later, DAZ Importer makes the slider again at 0. DAM folds it back after every load.

## Other fixes DAM makes

- **Renamed FACS morphs:** on Genesis 8.1 with FACS, some brow correctives multiply by an older morph name. DAM points them at the new name and removes the stray slider and its dead row in Active Morphs.
- **Hidden automatic controls:** Genesis 9's Flexions list a dozen hidden automatic controls, in square brackets. DAM removes those rows from the lists. The morphs and their drivers stay.
- **Bend and twist correctives:** shoulder and thigh correctives read the bend bones as DAZ does, and the Genesis 8 and 8.1 biceps flex follows the arm's twist as in DAZ.
- **Bend products and body shapes:** sliders of [Zev0 Bend Control, K.H. Ultimate Natural Bend](loading-morphs.md#bend-products) and [Body Shapes](loading-morphs.md#body-shapes-genesis-8-and-81) stay in their own category instead of moving to Multipliers.

## HD sliders on the Multipliers list

The HD detail sliders, named **HD:** followed by the morph's name, are listed under Multipliers, with any master slider that feeds them. See [HD detail](hd-detail.md).

DAZ Importer's **Clear Morphs**, **Pin** and **Multiply Morphs** leave every Multipliers slider alone, so clearing a figure's morphs doesn't switch off its HD detail or strength settings.

## Removing morphs

After **Remove Morphs**, Multipliers sliders that no remaining morph reads are removed too.

## If something goes wrong

| Problem | What to do |
|---|---|
| A character's correctives don't fire on an older import | Load any morph set with **Load Standard Morphs** (or Load Custom Morphs). DAM fixes the multipliers after the load. |
| A JCMs On slider is still on the Multipliers list | Same as above: the fix runs when morphs load, not when a file opens. |
| Clear Morphs left HD detail on | That's intended. Set the **HD:** sliders, or use **Remove HD Detail**. |
