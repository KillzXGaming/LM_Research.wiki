Path animation files.

## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Frame Count. |
| -0x02 | 4 | UInt32| Unknown, usually 1. |
| -0x06 | 4 | UInt32| Unknown 2. (A count for unknown offset section?) |
| -0x08 | 6 | Track | Position X |
| -0x0A | 6 | Track | Position Y |
| -0x0C | 6 | Track | Position Z |
| -0x1C | 6 | Track | Unknown track. (Maybe control point or slope) |
| -0x22 | 6 | Track | Unknown track. (Maybe control point or slope) |
| -0x28 | 4 | UInt32| KeyDataOffset |
| -0x2C | 4 | UInt32| UnknownOffset. (Some simple files have empty data inside) |

## Track

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Key Count. |
| -0x02 | 2| UInt16| Start Index. |
| -0x06 | 2 | UInt16| Element Count. 1 for constant, 3 for frame, value,slope |

## Key Data

if element count is 1

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| Value. |

else if element count is 3

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| Frame. |
| -0x04 | 4| Float| Value. |
| -0x08 | 4| Float| Slope. |