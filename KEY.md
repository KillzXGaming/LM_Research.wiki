### Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| UInt32| Joint Count. |
| -0x04 | 2 | UInt16| Frame Count. |
| -0x06 | 2 | UInt16| Frame Speed/Delay. |
| -0x08 | 4 | UInt32| [Animation Flags (configure looping).](https://github.com/KillzXGaming/LM_Research/wiki/KEY#animation-flags) |
| -0x0A | 4 | UInt32| [Scale Key Data Offset.](https://github.com/KillzXGaming/LM_Research/wiki/KEY#key-data) |
| -0x0E | 4 | UInt32| [Rotation Key Data Offset.](https://github.com/KillzXGaming/LM_Research/wiki/KEY#key-data) |
| -0x12 | 4 | UInt32| [Translation Key Data Offset.](https://github.com/KillzXGaming/LM_Research/wiki/KEY#key-data) |
| -0x16 | 4 | UInt32| [Key Start Index List Offset. (per joint)](https://github.com/KillzXGaming/LM_Research/wiki/KEY#joint-key-begin-index-table) |
| -0x1A | 4 | UInt32| [Key Count Index List Offset. (per joint)](https://github.com/KillzXGaming/LM_Research/wiki/KEY#joint-key-counter-table) |

## Animation Flags
| Value| Description |
| --- | --- |
| 0x2 | Loop. |
| 0x3 | No Loop. |

To get the key data, you must first get the counter and index tables.
These are per joint and use the joint count in the header.

### Joint Key Begin Index Table

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Scale X Index. |
| -0x04 | 4 | UInt32| Scale Y Index. |
| -0x08 | 4 | UInt32| Scale Z Index. |
| -0x0A | 4 | UInt32| Rotation X Index|
| -0x0E | 4 | UInt32| Rotation Y Index|
| -0x12 | 4 | UInt32| Rotation Z Index|
| -0x16 | 4 | UInt32| Scale X Index|
| -0x1A | 4 | UInt32| Scale Y Index |
| -0x1E | 4 | UInt32| Scale Z Index|


### Joint Key Counter Table

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | KeyFlags| Scale X Flags. |
| -0x02 | 2 | KeyFlags| Scale Y Flags. |
| -0x04 | 2 | KeyFlags| Scale Z Flags. |
| -0x06 | 2 | KeyFlags| Rotation X Flags|
| -0x08 | 2 | KeyFlags| Rotation Y Flags|
| -0x0A | 2 | KeyFlags| Rotation Z Flags|
| -0x0C | 2 | KeyFlags| Scale X Flags|
| -0x0E | 2 | KeyFlags| Scale Y Flags|
| -0x10 | 2 | KeyFlags| Scale Z Flags|


## KeyFlags
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 1| byte| Slope flags. If 0x80, read outslope. |
| -0x00 | 1| byte| Key Count. |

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
| -0x04 | 2 | UInt16| In Slope. |
if joint slope flags = 0x80
| -0x06 | 2 | UInt16| Out Slope. |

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
if joint slope flags = 0x80
| -0x0A | 4 | Float| Out Slope. |
