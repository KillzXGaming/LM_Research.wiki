The .mdl format is generally used for actor objects like ghosts or furniture.

## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32 | Identifier (0x04B40000) |
| -0x04 | 2 | UInt16 | Face Count|
| -0x06 | 2 | UInt16  | Padding |
| -0x08 | 2 | UInt16  | Node Count |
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
| -0x30 | 4 | UInt32  | Nodes Offset|
| -0x34 | 4 | UInt32  | Packets Offset|
| -0x38 | 4 | UInt32  | Inverse Matrices Offset|
| -0x3C | 4 | UInt32  | Weights Offset|
| -0x40 | 4 | UInt32  | Joint Indices Offset|
| -0x44 | 4 | UInt32  | Weight Count Table Offset|
| -0x48 | 4 | UInt32  | Positions Offset|
| -0x4C | 4 | UInt32  | Normals Offset|
| -0x50 | 4 | UInt32  | Colors Offset|
| -0x54 | 4 | UInt32  | TexCoords Offset|
| -0x58 | 4 | Byte[8] | Padding |
| -0x60 | 4 | UInt32 | Offset to texture offset array.|
| -0x64 | 4 |  Byte[4]| Padding |
| -0x68 | 4 |  UInt32 | Material Offset|
| -0x6A | 4 |  UInt32 | Sampler Offset|
| -0x6E | 4 |  UInt32 | Shape Offset|
| -0x72 | 4 |  UInt32 | Draw Elements Offset|
| -0x76 | 4 | Byte[8] | Padding |


