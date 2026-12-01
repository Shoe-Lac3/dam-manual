# Settings and preferences

DAM's settings are in three places: the Asset Library window's **Settings** tab, the buttons at the top right of every DAM window, and DAM's add-on preferences in Blender.

All of them apply to every blend file and are remembered after a restart.

## Settings tab: Thumbnail Labels

The **Settings** tab edits the labels drawn over the library's thumbnails: the type plate at the top right, the generation chip ("G8", "G9", "G8 + G9") at the bottom left, and small tags such as MORPH.

The preview on the right shows each label on a picture from your library, exactly as the Library tab will.

| Button | What it does |
|---|---|
| **Undo** / **Redo** | Steps through your label edits. ++ctrl+z++ in this tab does the same, and doesn't touch Blender. |
| **Revert** | Goes back to the style last applied. |
| **Defaults** | Goes back to DAM's default look. Kept once you apply. |
| **Apply** | Uses the style on the library's thumbnails. |

The status beside the title says **Not applied yet**, **Default style** or **Custom style**. Edits you haven't applied survive switching tabs, but not reloading the window.

Sections (each has a **Reset** for its own settings):

| Section | Settings |
|---|---|
| **Family Colours** | One plate colour per group: Figures, Wardrobe and Hair, Environments and Props, Poses and Expressions, Materials and Morphs. |
| **Label Text** | The word on each type's plate, and which colour group it uses. |
| **Tags** | Text and colour of the small tags (MORPH, LIE, LAYER, EXTRACT), and their **Text Size**. |
| **Generation** | **Show the generation** on or off, and the chip's **Colour**. |
| **Text** | **Font**, **Text Colour**, **Text Size**, **Raise Text**. |
| **Plate** | **Plate Height**, **Fade Length**, **Padding**. |
| **Plate Shadow** | **Shadow Colour**, **Offset**, **Blur**, **Opacity**. |
| **Text Shadow** | **Offset**, **Spread**, **Blur**, **Opacity**. |

**Preview tiles** (96, 150, 256) changes only the preview's tile size, to check the labels at the size you browse at.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/thumbnail_labels.mp4" controls autoplay loop muted playsinline></video>
*Changing a family colour in the Settings tab and applying it to the library.* -->

## Window buttons

These sit at the top right of the Asset Library window. When the window is narrow they move into the **⋯** menu.

| Button | What it does |
|---|---|
| **Size** | Thumbnail size in the Library tab. |
| **⟳** | Reads the library again. Use it after changing library files outside DAM. |
| **◨** | Shows or hides the asset details. **◧**, left of the search, does the same for the catalogs. Drag a pane's edge to resize it; double-click the edge to reset it. |
| Pin | Keeps DAM's windows above Blender. Same setting as **Keep Editors on Top** in the preferences. |
| **◐** | Rest mode and focus settings, below. |

### Rest mode (◐)

The window dims and shifts a pixel or two while you're not using it, against burn-in on a second monitor. Moving the mouse over it wakes it.

| Setting | Default | What it does |
|---|---|---|
| **Rest when idle** | On | Turns rest mode on or off. |
| **Dim to** | 30% | How bright the resting window is. |
| **Dim after** | 30 s | Idle time before it dims. |
| **Go black after** | 10 min | Idle time before it goes fully black. **Never** keeps it dimmed. |
| **Soften pictures** | On | Darkens library pictures a little, except the one under the mouse and the selected ones. |
| **Rest Now** | | Dims the window at once. It wakes when the mouse comes back after leaving it. |

These settings are shared by every DAM window.

### Hover Focus (◐ > Focus)

**Hover Focus** (on by default) sends shortcuts to the Blender or DAM window under the mouse, without clicking it first. With several Blenders open, the library window links to the Blender you used last.

- It never switches while a mouse button is held, while you're moving or dragging something in Blender, or while you type in a DAM text field.
- It doesn't protect typing in a Blender text field: if the mouse drifts onto a DAM window, the keys go there.
- After you reach a DAM window from another program, hovering doesn't move the focus back to Blender until you click in Blender once.

## Keyboard in DAM windows

| Key | What it does |
|---|---|
| ++ctrl+z++ / ++ctrl+shift+z++ | Blender's Undo / Redo, outside text fields. In the Settings tab they undo label edits instead. |
| ++f5++ | Reloads the window. ++ctrl+r++ doesn't, so it's safe to use as Blender's reset over a slider. |

In the Library tab:

| Key | What it does |
|---|---|
| ++ctrl+f++ | Jumps to the search. |
| ++enter++ | Runs the selected asset's main button. |
| ++f2++ | Renames the selected asset. |
| ++ctrl+a++ / ++esc++ | Selects all visible assets / none. |
| ++delete++ | Deletes the selected assets from the library, after asking. |

## Add-on preferences

In **Edit > Preferences > Add-ons > DAZ Asset Management**:

| Setting | Default | What it does |
|---|---|---|
| **Asset Folder** | | The library folder. DAM keeps all its other folders inside it. See [Installing](../getting-started/installing.md). |
| **Set Up Asset Library** | | Creates the folder and adds it to Blender's Asset Browser as **DAZ Assets**. |
| **Material Swatch Icons** | On | Shows a flat colour swatch as each material's icon instead of Blender's preview render. |
| **Open Editors In** | Automatic | Which browser shows DAM's windows: **Automatic** (Chrome, else Edge, else the default browser), **Chrome**, **Edge** or **Default Browser** (a tab). |
| **Keep Editors on Top** | On | Keeps DAM's windows above Blender's. |

!!! tip
    Leave **Material Swatch Icons** on in big scenes. Blender's preview renders run after every material change and come out black on DAM's shaders.

## Apply options

The toggles in the Library tab's asset details (Fit Options, Keep Base Maps, Textures Only and the pose options) are also DAM preferences:

- They're the same in every blend and are remembered after a restart.
- ++ctrl+z++ doesn't change them back. Undo takes back the append or apply, not the option.

See [Appending and fitting](../library/appending-and-fitting.md) and the [Library tab](../library/index.md).
