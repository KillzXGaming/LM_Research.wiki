Camera animations used in events.

### Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Frame Count. |
| -0x02 | 2 | UInt16| Padding. |
| -0x04 | 6 | Group| Position X. |
| -0x0A | 6 | Group| Position Y. |
| -0x10 | 6 | Group| Position Z. |
| -0x16 | 6 | Group| Target X. |
| -0x1C | 6 | Group| Target Y. |
| -0x22 | 6 | Group| Target Z. |
| -0x28 | 6 | Group| Unknown. |
| -0x2E | 6 | Group| Field Of View. |
| -0x34 | 6 | Group| Unknown. |
| -0x3A | 6 | Group| Unknown. |

### Group

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2| UInt16| Key Count. |
| -0x02 | 2| UInt16| Begin Index. |
| -0x04 | 2| UInt16| Element Count. |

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

else if element count is 4

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| Frame. |
| -0x04 | 4| Float| Value. |
| -0x08 | 4| Float| In Slope. |
| -0x0A | 4| Float| Out Slope. |