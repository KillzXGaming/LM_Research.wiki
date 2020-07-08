The .mdl format is generally used for actor objects like ghosts or furniture.

## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32 | Identifier (0x04B40000) |
| -0x04 | 2 | UInt16 | Face Count|
| -0x06 | 2 | UInt16  | Padding |
| -0x08 | 2 | UInt16  | Scene Graph Node Count |
| -0x0A | 2 | UInt16  | Packet Count|
| -0x0C | 2 | UInt16  | Weight Count|
| -0x0E | 2 | UInt16  | Joint Count|
| -0x10 | 2 | UInt16  | Position Count|
| -0x12 | 2 | UInt16  | Normal Count|
| -0x14 | 2 | UInt16  | Color Count|
| -0x16 | 2 | UInt16  | TexCoord Count|
| -0x18 | 8 | Byte[8] | Padding|
| -0x20 | 2 | UInt16  | Texture Count|
| -0x22 | 2 | UInt16  | Padding |
| -0x24 | 2 | UInt16  | Sampler Count |
| -0x26 | 2 | UInt16  | Draw Element Count |
| -0x28 | 2 | UInt16  | Material Count |
| -0x2A | 2 | UInt16  | Shape Count |
| -0x2C | 4 | Byte[4] | Padding |
| -0x30 | 4 | UInt32  | [Scene Graph Nodes](https://github.com/KillzXGaming/LM_Research/wiki/MDL#scene-graph-node) Offset|
| -0x34 | 4 | UInt32  | [Packets](https://github.com/KillzXGaming/LM_Research/wiki/MDL#packet) Offset|
| -0x38 | 4 | UInt32  | [Inverse Matrices](https://github.com/KillzXGaming/LM_Research/wiki/MDL#matrix-data) Offset|
| -0x3C | 4 | UInt32  | [Weights](https://github.com/KillzXGaming/LM_Research/wiki/MDL#weight-values) Offset|
| -0x40 | 4 | UInt32  | [Joint Indices](https://github.com/KillzXGaming/LM_Research/wiki/MDL#joint-indices) Offset|
| -0x44 | 4 | UInt32  | [Weight Count Table](https://github.com/KillzXGaming/LM_Research/wiki/MDL#weight-table-count) Offset|
| -0x48 | 4 | UInt32  | [Positions](https://github.com/KillzXGaming/LM_Research/wiki/MDL#positions) Offset|
| -0x4C | 4 | UInt32  | [Normals Offset](https://github.com/KillzXGaming/LM_Research/wiki/MDL#normals)|
| -0x50 | 4 | UInt32  | [Colors Offset](https://github.com/KillzXGaming/LM_Research/wiki/MDL#colors)|
| -0x54 | 4 | UInt32  | [TexCoords Offset](https://github.com/KillzXGaming/LM_Research/wiki/MDL#texcoords)|
| -0x58 | 4 | Byte[8] | Padding |
| -0x60 | 4 | UInt32 | [Offset to texture offset array.](https://github.com/KillzXGaming/LM_Research/wiki/MDL#texture-offset)|
| -0x64 | 4 |  Byte[4]| Padding |
| -0x68 | 4 |  UInt32 | [Material](https://github.com/KillzXGaming/LM_Research/wiki/MDL#material) Offset|
| -0x6C | 4 |  UInt32 | [Sampler](https://github.com/KillzXGaming/LM_Research/wiki/MDL#sampler) Offset|
| -0x70 | 4 |  UInt32 | [Shape](https://github.com/KillzXGaming/LM_Research/wiki/MDL#shape) Offset|
| -0x74 | 4 |  UInt32 | [Draw Elements](https://github.com/KillzXGaming/LM_Research/wiki/MDL#draw-element) Offset|
| -0x78 | 4 | Byte[8] | Padding |

**Note shapes may have additional packet data twice the header count. These are used for shadow meshes which have their own vertex data layout.**

## Positions

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 12 * Count | [Vector3[Count ]](https://github.com/KillzXGaming/LM_Research/wiki/MDL#vector3) | Vertex Positions. 

## Normals

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 12 * Count | [Vector3[Count ]](https://github.com/KillzXGaming/LM_Research/wiki/MDL#vector3) | Vertex Normals. |

## Colors

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4* Count | [Color8[Count ]](https://github.com/KillzXGaming/LM_Research/wiki/MDL#color8) | Vertex Colors. |

## TexCoords

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 8* Count | [Vector2[Count]](https://github.com/KillzXGaming/LM_Research/wiki/MDL#vector2) | Vertex Normals. |

## Scene Graph Node

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2| UInt16 | Inverse Matrix Index |
| -0x02 | 2| UInt16 | Child Index Shift |
| -0x04 | 2| UInt16 | Sibling Index Shift |
| -0x06 | 2| UInt16 | Padding |
| -0x08 | 2| UInt16 | Draw Element Count |
| -0x0A | 2| UInt16 | Draw Element Begin Index |
| -0x0C | 4| UInt32 | Padding |

**Index shift values start at the current node index then move to the next one based on the value.**

## Draw Element

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2| UInt16 | Material Index |
| -0x02 | 2| UInt16 | Shape Index|

## Shape

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 1| Byte| Normals Flags. 0 = no normals (used for ghost eyes to look bright). 1 = normals. 3 = NBT data. |
| -0x01 | 1| Byte| Unknown. |
| -0x02 | 1| Byte| Surface Flags. Textureless objects use 0x6.|
| -0x03 | 1| Byte| Unknown. 0 or 1. |
| -0x04 | 2| UInt16 | Packet Count. |
| -0x06 | 2| UInt16 | Packet Begin Index. |

## Packet

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| UInt32| DataOffset. |
| -0x04 | 4| UInt32| DataSize. |
| -0x08 | 2| UInt16 | Unknown. |
| -0x0A | 2| UInt16 | MatrixCount. |
| -0x0C | 20| UInt16[10]| MatrixIndices. |

**Note if matrix index is 0xFF and in range of the matrix count, that means it uses the previous packet in the current index it is at.**

## Material

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| [Color8](https://github.com/KillzXGaming/LM_Research/wiki/MDL#color8)| Diffuse Color|
| -0x04 | 2| UInt16 | Unknown |
| -0x06 | 1| Byte|Alpha Flags|
| -0x07 | 1| Byte|Tev Stage Count|
| -0x08 | 1| Byte|Unknown. |
| -0x20 | 32 * Count| TevStage[Count]| Tev  Stages. |

## Tev Stage

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 0| UInt16 | Unknown |
| -0x02 | 2| UInt16 | Sampler Index|
| -0x04 | 28| Float[7]| Unknown. |

## Sampler

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2| UInt16 | Texture Index|
| -0x02 | 2| UInt16 | Unknown Index. (Palette Index unused?) |
| -0x04 | 1| Byte|WrapModeU|
| -0x05 | 1| Byte|WrapModeV|
| -0x06 | 1| Byte|Unknown. |
| -0x07 | 1| Byte|Unknown. |

## Texture Offsets

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 * | UInt32[Count] | [Texture](https://github.com/KillzXGaming/LM_Research/wiki/MDL#texture) Offsets|

## Texture

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 1| Byte | Format |
| -0x01 | 1| Byte | Padding|
| -0x02 | 2| UInt16| Width|
| -0x04 | 2| UInt16| Height|
| -0x06 | 26| Byte[26]| Padding|

After is image data which the size is calculated based on width, height and format used.

## Matrix Data

Stores a 3x4 inverted matrix from 12 float values.
This is used for joint transformations (invert and/or transpose if necessary) and transforming rigid vertices (single weight).

## Weight Table Count

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 1 * Count| Byte[Count]| An array of counts used for skinning a vertex. |

## Weight Values

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 * Count| Float[Count]| An array of weights used. Use the weight count table to read these. |

## Joint Indices

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 * Count| UInt16[Count]| An array of joint indices used. Use the weight count table to read these. |


## Packet Data

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 1| Byte| Op Code|
| -0x01 | 2| UInt16| Vertex Count|

Note if op code is 0, skip to next one

## Vertex Data

| Size | Type | Description |
| --- | --- | --- |
| -1| Byte| Matrix Index|
| -1| Byte| Tex0 Matrix Index?|
| -1| Byte| Tex1 Matrix Index?|
| -2| UInt16| Position Index|
| -2| UInt16| Normal Index (only if header has normals)|
| -2| UInt16| Color Index  (only if header has colors)|
| -2| UInt16| TexCoord Index  (only if header has texcoords)|

## Vertex Data (Shadow Mesh)

| Size | Type | Description |
| --- | --- | --- |
| -1| Byte| Matrix Index|
| -1| UInt16| Position Index|
| -1| Byte| Normal Index (only if header has normals)|

# Common

## Color8
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 1| Byte| R|
| -0x01 | 1| Byte| G|
| -0x02 | 1| Byte| B|
| -0x03 | 1| Byte| A|

## Vector2
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| X|
| -0x04 | 4| Float| Y|

## Vector3
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| X|
| -0x04 | 4| Float| Y|
| -0x08 | 4| Float| Z|
