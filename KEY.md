### Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| UInt32| Joint Count. |
| -0x04 | 2 | UInt16| FrameCount. |
| -0x06 | 2 | UInt16| Unknown. |
| -0x08 | 4 | UInt32| Animation flags which configure looping. |
| -0x0A | 4 | UInt32| Scale Key Data Offset. |
| -0x0E | 4 | UInt32| Rotation Key Data Offset. |
| -0x12 | 4 | UInt32| Translation Key Data Offset. |
| -0x16 | 4 | UInt32| Key Start Index List Offset. (9 indices per joint) |
| -0x1A | 4 | UInt32| Key Count Index List Offset. (9 indices per joint) |

To get the key data, you must first get the counter and index tables.
These are per joint and use the joint count in the header.

### Joint Key Begin Index Table

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Scale X Index. |
| -0x02 | 2 | UInt16| Scale Y Index. |
| -0x04 | 2 | UInt16| Scale Z Index. |
| -0x06 | 2 | UInt16| Rotation X Index|
| -0x08 | 2 | UInt16| Rotation Y Index|
| -0x0A | 2 | UInt16| Rotation Z Index|
| -0x0C | 2 | UInt16| Scale X Index|
| -0x0E | 2 | UInt16| Scale Y Index |
| -0x10 | 2 | UInt16| Scale Z Index|

### Joint Key Counter Table

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Scale X Count. |
| -0x04 | 4 | UInt32| Scale Y Count. |
| -0x08 | 4 | UInt32| Scale Z Count. |
| -0x0A | 4 | UInt32| Rotation X Count |
| -0x0E | 4 | UInt32| Rotation Y Count |
| -0x12 | 4 | UInt32| Rotation Z Count |
| -0x16 | 4 | UInt32| Scale X Count |
| -0x1A | 4 | UInt32| Scale Y Count |
| -0x1E | 4 | UInt32| Scale Z Count |

### Key Data

Data types vary depending on what is being read. 
To find the data, you seek the proper type offset,
then you add the begin index times the data size (2 for rotation, 4 for the other types)

## Rotation

if frame amount is 1

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Value. |

else

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Frame. |
| -0x02 | 2 | UInt16| Value. |
| -0x04 | 2 | UInt16| Slope. |

To get the value and slope as floats, multiply by 0.001533981f.

## Translation & Scale

if frame amount is 1

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| Value. |

else

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| Frame. |
| -0x04 | 4| Float| Value. |
| -0x08 | 4| Float| Slope. |

