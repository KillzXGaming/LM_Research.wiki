## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32 | Point Count |
| -0x04 | 4 | UInt32 | Data Value Count |
| -0x04 | 4 | UInt32 | Data Offset|
| -0x04 | 4 | UInt32 | Data Size (per point)|

Directly after header is point information.

## Point Info

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2| UInt16| Unknown (192) |
| -0x02 | 2| UInt16| Unknown |
| -0x04 | 2| UInt16| Unknown (0 or 0xFF) |
| -0x06 | 2| UInt16| Unknown (0 or 0xFF) |
| -0x08 | 2| UInt16| Unknown (increases by 4)|
| -0x0A | 2| UInt16| Unknown |

## Data

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 * Count | Float[Count]| Data |

**The count value is the header "Data Value Count"**

