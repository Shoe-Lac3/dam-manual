# Object Info panel

**Object Info** shows what DAZ Importer and DAM recorded on the active object. Use it to check where an object came from, or why DAM treats it the way it does.

Find it in the 3D Viewport sidebar, **DAM** tab, **Object Info** (closed by default).

## Top part

| Row | What it shows |
|---|---|
| **Active Object** | The object's type (Mesh, Armature, Empty...) and its name. |
| **DazId**, **DazUrl** | The DAZ node and file the object was imported from. |
| **DazFigure**, **DazScene** | DAZ Importer's figure and scene records. |
| **DazRig**, **DazOriginalRig** | The rig type, and the type it was imported as. An MHX rig reads "mhx". |
| **DazMesh** | The base figure the mesh or rig belongs to. |
| **Original Fingerprint** | Meshes only: the vertex, edge and face counts at import, which tell DAZ meshes apart. |
| **DazScale** | The scale DAZ Importer used. |
| **ParVerts** | Only for objects parented to vertices: the vertex numbers. |
| **Translation**, **Rotation**, **Scale** | The object's world placement. Rotation is in degrees, in the object's own rotation order. |

The DAZ rows and DAZ Importer's **Inspect World Matrix** button show when DAZ Importer is enabled. On objects it didn't make, the rows are empty.

## Recorded fields

Below the top part, three lists show every other field that isn't at its default. An empty list isn't shown.

- **DAZ Importer: Object**: DAZ Importer's fields on the object.
- **DAZ Importer: Mesh** or **DAZ Importer: Armature**: its fields on the object's data.
- **DAM**: what DAM recorded when it imported or appended the object.

Lists of items show their count ("12 items") rather than every entry.

### DAM's fields

| Field | What it holds |
|---|---|
| **DUF File** | The DAZ file the object came from. DAM finds the library asset, texture sets and wearable poses through it. |
| **Author** | The product's author. |
| **Type** | The asset type it was imported as (Wardrobe, Hair, Prop...). Auto Fit uses it to pick the hair or clothing Fit Options. |
| **Texture Sets** | The texture set preset files found for this item. |
| **Texture Set Categories** | Your own sorting of its texture sets into categories. |
| **Figure Scale** | The DAZ figure's scale at import. HD detail bakes use it. |
| **HD Maps** | The HD detail maps on this mesh. |
| **Figure Pose** | The pose this wearable sets on its figure, such as heeled shoes turning the feet. |
| **Import** | Marks every object made by one import of one DAZ file, so Store Selected keeps them together. |

!!! warning
    The fields can be edited here, but DAM and DAZ Importer rely on them. Change them only to fix a known problem, and undo with ++ctrl+z++ if something stops working.

## What to check it for

| Question | Look at |
|---|---|
| Which DAZ file did this come from? | **DUF File**, or **DazUrl** |
| Is this rig MHX? | **DazRig** reads "mhx" |
| Why does Auto Fit use the clothing options on this hair? | **Type**. A mesh imported without DAM has none, and uses the clothing set. |
| Why doesn't Push or Pull show in the Materials tab? | **DUF File**. It must be the same DAZ file a library asset was stored from. |
