# Installing off-site products

Products bought outside the DAZ store come as an archive you unpack into your content library yourself. DAM does that for you: drop the archive on the Asset Library window and the product is installed and listed in DAZ Studio's Smart Content, like a product from the DAZ store.

<!-- video to record: <video src="https://pub-f95de43742964cdeb943d2811572de16.r2.dev/drop_product_archive.mp4" controls autoplay loop muted playsinline></video>
*Dropping a product's .rar on the library window, then finding it in DAZ's Products tab.* -->

## Before you start

- **DAZ Studio open, with the DAM Link plugin installed.** DAM asks DAZ to add the product to Smart Content through the plugin. See [Sending from DAZ](sending-from-daz.md) for setting it up.
- **7-Zip installed** for .rar and .7z archives. Without it only .zip opens.
- **A content folder in DAZ Importer.** The product goes into the first folder in DAZ Importer's content folder list.

## Installing

1. Drag the product's .zip, .rar or .7z from an Explorer window onto the Asset Library window.
2. Wait for the status line: "Installed *product*: N files, M items in Smart Content."
3. In DAZ, the product is in Smart Content's Products tab straight away, with no prompt and no New badge.

- **Several archives of one product** (numbered parts, a separate Templates archive) can be dropped together. They install as one product.
- **Archives inside archives** are unpacked too.
- **The product picture** is the promo picture from the archive. UV templates are skipped.
- **The product's name** comes from the archive's file name.
- **The Smart Content categories** of its items (clothing, hair, material presets, poses) are read from the product's files. A few items, mostly accessories, may land in a general category.
- A product that brings its own Smart Content record is installed with that record.

Installing puts the product in DAZ, not in DAM's library. To store its items, send them from DAZ afterwards. See [Sending from DAZ](sending-from-daz.md).

## Files you already have

- **The same file** already in the content folder is left as it is.
- **A different file with the same name** belongs to another product, so it's kept and not overwritten. The status line says "Kept N files you already had."
- **Dropping the same product again** reinstalls it ("Reinstalled …").

!!! warning
    Windows paths are limited in length, and DAZ reads from the content folder. If any of the product's files would get too long a path there, DAM stops before copying anything.

## Limits

- Only archives install. A dropped folder isn't installed.
- Poser-format content is copied, but its items get no Smart Content categories.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "needs 7-Zip installed" | Install 7-Zip, then drop the archive again. |
| "No DAZ content folder is set in DAZ Importer" | Add your content folder in DAZ Importer's settings. |
| "has no DAZ content folders inside" | The archive doesn't hold DAZ content (data, People, Runtime and so on). Check what's inside. |
| "would be too long a path for DAZ" | Move your content library to a shorter path, or install the product by hand. |
| "DAM Link in DAZ didn't answer, so it isn't in Smart Content yet" | Check that DAZ is open and lists DAM Link in **Help > About Installed Plugins**, then drop the archive again. |
| "DAZ didn't accept its record" | The files are in your content folder, but DAZ didn't list the product in Smart Content. |
| "not found; drag it from an Explorer window" | DAM couldn't find where the archive is. Drag it from an Explorer window, or from your Desktop or Downloads folder. |
