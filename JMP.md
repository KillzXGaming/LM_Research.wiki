## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32 | Entry Count. |
| -0x04 | 4 | UInt32 | Field Count. |
| -0x04 | 4 | UInt32 | Entry Offset.|
| -0x04 | 4 | UInt32 | Entry Size. |

## Field

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| UInt32| Hash |
| -0x04 | 4| UInt32| Bitmask|
| -0x08 | 2| UInt16| Offset|
| -0x0A | 1| Byte| Shift|
| -0x0B | 1| Byte| Type|

## Type

| Value | Description |
|  --- | --- |
| 0x00 | Int32 |
| 0x01 | String|
| 0x02 | Float|

Read through the fields, entry and field offsets and types to read the data.

### Resources from
https://github.com/opeyx/Dolhouse/blob/master/Dolhouse/Dolhouse/Engine/JMP.cs