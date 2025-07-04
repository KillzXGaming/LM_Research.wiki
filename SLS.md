These files are shape/vertex morph data which store vertex data used to be blended with SLK animations.

It starts with a header

## Header

| Offset | Size | Type    | Description                               |
|--------|------|---------|-------------------------------------------|
| 0x00   | 4    | UInt32  | Padding (always 0)                        |
| 0x04   | 4    | UInt32  | Padding (always 0)                        |
| 0x08   | 2    | UInt16  | Shape Count                              |
| 0x0A   | 2    | UInt16  | Morph Target Count                       |
| 0x0C   | 4    | UInt32  | Hash (unknown purpose)                   |
| 0x10   | 4    | UInt32  | [Shape Offset](https://github.com/KillzXGaming/LM_Research/wiki/SLS#shape-header)                             |
| 0x14   | 4    | UInt32  | [Morph Target Offset](https://github.com/KillzXGaming/LM_Research/wiki/SLS#morph-target)                     |
| 0x18   | 4    | UInt32  | [Vertex Positions Offset](https://github.com/KillzXGaming/LM_Research/wiki/SLS#mdl-vertex-indices)                  |
| 0x1C   | 4    | UInt32  | [Vertex Normals Offset](https://github.com/KillzXGaming/LM_Research/wiki/SLS#vertex-normals)                    |
| 0x20   | 4    | UInt32  | [Vertex Indices Offset](https://github.com/KillzXGaming/LM_Research/wiki/SLS#vertex-indices) |
| 0x24   | 4    | UInt32  | Unknown Offset (not used)                |
| 0x28   | 4    | UInt32  | [Morph Target Indices Offset](https://github.com/KillzXGaming/LM_Research/wiki/SLS#morph-target-indices)              |
| 0x2C   | 4    | UInt32  | [Mdl Vertex Indices Offset](https://github.com/KillzXGaming/LM_Research/wiki/SLS#mdl-vertex-indices)                |

## Shape Header
This groups morph targets for blending. This section is an array with Shape Count as the amount.

| Offset | Size | Type    | Description                  |
|--------|------|---------|------------------------------|
| 0x00   | 2    | UInt16  | Index                        |
| 0x02   | 4    | UInt32  | Morph Target End Index (the last index of the morph target to use)|
| 0x06   | 4    | UInt32  | Unknown (0)                  |
| 0x0A   | 4    | UInt32  | Unknown (0)                  |
| 0x0E   | 4    | UInt32  | Morph Target Count           |
| 0x12   | 2    | UInt16  | Vertex Count (the amount of vertices to replace in mdl)                  |

To get the start index, subtract morph target end index by the morph target count. 

## Morph Target 
This section gets a list of morph positions and possibly normals to deform the mesh.
This section is an array with Morph Target Count as the amount in the file header.

| Offset | Size | Type    | Description                  |
|--------|------|---------|------------------------------|
| 0x00   | 2    | UInt16  | Position Count (should match the shape Vertex Count) |
| 0x02   | 2    | UInt16  | Position Index |
| 0x04   | 2    | UInt16  | Normal Count (not sure) |
| 0x06   | 2    | UInt16  | Normal Index (not sure) |

## Vertex Indices
This section is a ushort[]. You use the Position Index * 2 in a Morph Target relative to the start of this section to read indices. The value is a flag.

A = unknown purpose.
B = the index of the position
AAAA BBBB BBBB BBBB 

With position index, you can then read the [vertex positions](https://github.com/KillzXGaming/LM_Research/wiki/SLS#vertex-positions).

## Mdl Vertex Indices
This section is a ushort[]. 
These are read per shape using the shape VertexCount. Then they determine what vertex position index to swap with the morph targets that are being blended.

You can read these like

```
for (int i = 0; i < shapeCount; i++)
{
    # Indices in the mdl
    indices = readUint16s(shapeHeaders[i].VertexCount)
}
```

The amount should match the position count used in the morph targets for that shape.
The morph targets get their own positions and replace vertices at these indices.

## Vertex positions
This section is a float[3]. These values are not negative. To find the correct placement, compute by.

```
if (originalPosition.x < 0) morphPosition.x = -morphPosition.x;
if (originalPosition.y < 0) morphPosition.y = -morphPosition.y;
if (originalPosition.z < 0) morphPosition.z = -morphPosition.z;
```

This example we get the original vertex position that is being swapped over, and see if its negative. This will determine what axis needs to be negative. The game does this as an optimization so the vertices can be mirrored.

You get the originalPosition to replace by getting the [mdl indices](https://github.com/KillzXGaming/LM_Research/wiki/SLS#mdl-vertex-indices) from the shape used.

## Vertex normals
This section is a float[3]. These values are not negative. To find the correct placement, compute by.

```
if (originalNormal.x < 0) morphNormal.x = -morphNormal.x;
if (originalNormal.y < 0) morphNormal.y = -morphNormal.y;
if (originalNormal.z < 0) morphNormal.z = -morphNormal.z;

It is not known how these are suppose to be read currently to use with morph targets.

```

## Morph Target Indices
This section is a ushort[]. 

These determine the index values for morph targets from [SLK](https://github.com/KillzXGaming/LM_Research/wiki/SLK#shape-index-list)

The shape index list in SLK determines the starting index and the counter section in SLK for amount of morphs to use.
Then the morph targets are used for blending in SLK.