## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32 | Entry Count |
| -0x04 | 4 | UInt32 | Data Value Count |
| -0x04 | 4 | UInt32 | Data Offset|
| -0x04 | 4 | UInt32 | Data Size (per entry)|

Directly after header is index information.

## Index Info

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2| UInt16| Unknown (192) |
| -0x02 | 2| UInt16| Unknown |
| -0x04 | 2| UInt16| Index|
| -0x06 | 2| UInt16| Index|
| -0x08 | 2| UInt16| Unknown Index (increases by 4)|
| -0x0A | 2| UInt16| Unknown |

## Data

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 * Count | Float[Count]| Data |

**The count value is the header "Data Value Count"**

