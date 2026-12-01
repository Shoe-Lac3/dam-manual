# The Asset Library window

The Asset Library window is where you browse the library and bring assets into Blender. It opens beside Blender, so it can sit on a second monitor while you work in the viewport.

## Opening it

In the 3D Viewport sidebar, open the **DAM** tab and click **Asset Library Window** in the **Assets** panel.

- The window opens as its own app window in Chrome (or Edge). No browser setup is needed.
- It reopens where you left it, at the same size.
- There is only ever one window. Clicking **Asset Library Window** again brings it to the front instead of opening another.
- The window's link is copied to the clipboard. If no window shows, paste the link into a browser.

If Blender reports "Choose an asset folder in DAM's preferences", set the asset folder first. See [Getting started](../getting-started/index.md).

The browser it opens in is set in DAM's preferences, under **Editor Windows**:

| Setting | What it does |
|---|---|
| **Open Editors In** | **Automatic** (Chrome, else Edge, else your default browser), **Chrome**, **Edge** or **Default Browser**. |
| **Keep Editors on Top** | Keeps DAM's windows above Blender's. On by default. |

!!! note
    With **Default Browser**, DAM can't find a window it opened before, so each click on **Asset Library Window** opens a new tab.

## What's in the window

The tabs along the top are **Library**, **Figure**, **Materials** and **Settings**. This chapter covers the Library tab.

The Library tab has three panes:

- **Catalogs** on the left.
- **The grid** of thumbnails in the middle.
- **Asset details** on the right, for the asset you clicked.

Drag the line between two panes to resize them. Double-click it to go back to the default width. The **◧** and **◨** buttons in the top bar hide or show the catalogs and the details.

The other top-bar buttons:

| Button | What it does |
|---|---|
| **Size** | Thumbnail size. |
| **⟳** | Reads the library again. |
| **◐** | Rest mode settings (see below). |
| Pin | Keeps this window on top of Blender, or lets it go behind. |

On a narrow window, the details open under the grid while an asset is selected, and Size, ⟳, ◨, ◐ and the pin move into the **⋯** menu.

## Messages

Messages show in the footer at the bottom left.

- Information clears itself after a few seconds.
- Warnings and errors stay until you click them or a new message replaces them.
- **☰** at the left of the footer opens **Recent messages**, the last 100 with their times. **Copy** puts them all on the clipboard. The list empties when the window reloads.

## Undo

++ctrl+z++ in the window runs Blender's own Undo, and ++ctrl+shift+z++ or ++ctrl+y++ runs Redo. You can take back an append or a preset without going to Blender.

- It undoes whatever was done last in Blender, as ++ctrl+z++ in Blender would.
- Inside a text field, ++ctrl+z++ undoes your typing instead.
- Library changes (renaming, deleting, moving assets between catalogs) aren't Blender steps, so undo doesn't bring them back.

## Reloading

Press ++f5++ to reload the window. ++ctrl+r++ does nothing in DAM's windows, so a habit from Blender can't reload it by accident.

## Several Blenders

Every Blender with DAM can drive the window, but it works with one at a time.

- The footer, on the right, says which: **Linked: *file name***.
- Click it to see every Blender with DAM, with the time each was started. The linked one has a filled dot. Click another to link to it.
- Clicking **Asset Library Window** in a Blender links the window to that Blender.
- Linking to another Blender keeps the grid, the selection and the scroll position as they were.
- If the other Blender uses a different asset folder, the grid shows that library.

When the linked Blender closes, a strip at the top of the window says so:

- With one other Blender running, the window links to it by itself.
- With several, the strip offers them. Click one.
- With none, the window waits for a Blender with DAM to start.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/link_two_blenders.mp4" controls autoplay loop muted playsinline></video>
*Switching the window between two Blenders from the footer.* -->

## Rest mode

Rest mode dims the window while you aren't using it, against burn-in on OLED monitors. Moving the mouse over the window wakes it. Click **◐** to set it up:

| Setting | Default | What it does |
|---|---|---|
| **Rest when idle** | On | Turns rest mode on or off. |
| **Dim to** | 30% | How bright the window stays while dimmed. |
| **Dim after** | 30 s | Time without mouse or keys before it dims. |
| **Go black after** | 10 min | Time before it goes fully black. **Never** keeps it dimmed. |
| **Soften pictures** | On | Darkens thumbnails a little, except the one under the mouse and the selected ones. |

**Rest Now** dims the window straight away. It stays dimmed until the mouse leaves the window and comes back, or until you click.

While resting, the window also shifts a pixel or two every few minutes.

## Hover Focus

**Hover Focus**, in the same **◐** menu under **Focus**, sends your keyboard shortcuts to the Blender or DAM window under the mouse, without clicking it first. It works only between Blender windows and DAM's windows, never other programs.

- It never switches while a mouse button is held, during a move or drag in Blender, or while you're typing in a DAM text field.
- If you come to the DAM window from another program, hovering doesn't hand the focus back to Blender until you click in Blender once.

!!! warning
    If you're typing in a Blender text field and the mouse drifts onto a DAM window, the rest of your typing goes to the DAM window.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Choose an asset folder in DAM's preferences" | Set the asset folder in DAM's preferences. |
| No window appears | Paste the copied link into Chrome or Edge, or pick another browser in **Open Editors In**. |
| "*file* isn't answering. Reconnecting…" | Blender is busy, or DAM is reloading. Wait a moment. |
| The window works with the wrong Blender | Click **Linked:** in the footer and pick the right one, or click **Asset Library Window** in that Blender. |
| The window hides behind Blender | Turn on the pin in the top bar. |
