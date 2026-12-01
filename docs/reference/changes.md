# Changes

What's new in each DAM release.

## 0.2.1

**New**
- Hierarchical material presets (a character's whole skin, an outfit's materials) apply item by item, and can be sent from DAZ or dropped on the library window.
- Convert to PBRSkin: Same Look is the default; Vendor Style is a toggle beside the button. Emission carries over through a new Emission panel on PBRSkin.
- Add Figure has an Eye Refraction toggle, and eye presets no longer turn Eye Refraction off.
- Materials tab: menu settings such as SSS Method can be changed in the skin grid; Alt-click sets every column.

**Changed and fixed**
- Surface SSS defaults to Random Walk (Skin); Subsurface IOR and Anisotropy fixes.
- Collapse Skin to UDIM keeps the main surface's own layered images.
- Cleaner material names after import.
- The Delete from Library dialog describes what is removed.

Run **Update Shaders** on older scenes to pick up the shader fixes.

## 0.2.0

- The asset library stores one blend per asset. **Convert Library** (sidebar > DAM > Assets) splits a 0.1.0 library into the new layout. Back up the asset folder first.
