# Restore DAZ Materials and slots

Tools for getting a mesh's materials and slots back to the way the DAZ product shipped them.

## Restore DAZ Materials

**Restore DAZ Materials** rebuilds a prop's materials from the DAZ file its vendor shipped. Use it when a prop came in without DAM (an older DAZ Importer scene, say) or when its materials were replaced by hand.

1. Select the prop or props in Blender, in Object Mode.
2. In the Asset Library window's **Materials** tab, click **Restore** on the **Texture Sets** title line.

The button shows for any mesh that came from DAZ, except figures. It acts on every selected prop and the active one.

What it does:

- **Finds the product's own file.** DAM looks for the item's file in your DAZ content library. If the product isn't installed, it falls back to the DAZ scene the prop came from and says so.
- **Builds new DAM materials,** one per vendor surface, as an import would. The old material isn't changed; other objects that use it keep it.
- **Shares materials between copies.** Ten copies of a bench get one set of materials. Restoring again rebuilds those same materials.
- **Puts back the UVs** when they were changed for another material. The status bar says "UVs put back on N meshes".
- **Matches reshaped props.** A prop that was moved, turned, renumbered or partly remodelled is matched to the DAZ file by shape. Faces that were remodelled take the nearest surface and its UVs.
- **Makes texture sets loadable.** Afterwards the prop knows its DAZ file, so [Load Texture Sets](materials-tab.md#texture-sets) works on it.

!!! warning
    UVs are changed in place on the mesh. Other objects sharing that mesh get them too.

| Message | Meaning |
|---|---|
| "Restored … from …" | Done, with the DAZ file it used. |
| "No vendor file found: … took the DAZ scene's materials" | The product isn't in your DAZ library. The scene's materials were used. |
| "Approximate shader on …" | A surface had no shader DAM could read and was built as Iray Uber. Check its look. |
| "N texture files not found" | The product's maps are missing from your DAZ library. |
| "… has no material for its surfaces" | The DAZ file found doesn't describe this mesh. |

## Rebuild Original Slots

**Rebuild Original Slots** gives each original DAZ surface its own material slot again. It's in Material Properties > **DAM**.

- Each slot gets the material its faces use now. It never copies or renames materials. A hand-made "Eyes" material ends up in the Pupils, Irises and Sclera slots.
- On a collapsed skin, each skin surface gets its own slot, all holding the one Skin material.
- A surface with no faces left gets the material named after it, or an empty slot.
- It acts on the active mesh only, so a figure's eyes, mouth and lashes stay as they are.

Use it before [Collapse Skin to UDIM](skin-udim.md) when skin surfaces share a material across tiles.

## Prune Identical Slots

**Prune Identical Slots** merges slots whose materials have the same shader and values. It's in Material Properties > **DAM**, and runs at the end of Collapse Skin to UDIM when that option is on.

- It acts on the active mesh only.
- On a collapsed skin it can fold every skin slot into one **Skin** slot. The surfaces still keep their own settings, since those follow the faces, not the slots.
- **Rebuild Original Slots** splits them again.

Both slot tools ask before they change anything and need Object Mode.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| No **Restore** button | Select a prop's mesh that came from DAZ. Figures don't get it. |
| Rebuild Original Slots is greyed out: "The active mesh has no DAZ surface record" | The mesh didn't come from DAZ, or lost its record. For a prop, **Restore DAZ Materials** writes it again. |
| "… surfaces were not found in the DAZ file" | The DAZ file isn't in your library. |
| "… must be a mesh in Object Mode" | Leave Edit Mode and try again. |
