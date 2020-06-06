These files are shape/vertex animations which store key and blend information used to blend models found in .sls files. 

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| UInt32| Padding. (always 0) |
| -0x04 | 2 | UInt16| Frame Count. |
| -0x06 | 2 | UInt16| Animation Flags. (0 or 1) |
| -0x08 | 2 | UInt16| Shape Count. |
| -0x0A | 6 | Byte|  Padding. |
| -0x10 | 4 | UInt32| [Blend Key Data Offset.](https://github.com/KillzXGaming/LM_Research/wiki/SLK#blend-index-list) |
| -0x14 | 4 | UInt32| [Blend Key Index List Offset.](https://github.com/KillzXGaming/LM_Research/wiki/SLK#shape-index-list) |
| -0x18 | 4 | UInt32| [Blend Key Count Index List Offset.](https://github.com/KillzXGaming/LM_Research/wiki/SLK#blend-count-list) |
| -0x1C | 4 | UInt32| [Shape Index List Offset.](https://github.com/KillzXGaming/LM_Research/wiki/SLK#shape-index-list) (Determines which blend indices/counts to use per shape)) |

## Blend Index List

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Begin Index. |

## Blend Count List

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Key Count. |

## Shape Index List

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Index (start index to blend indices and blend counter lists). |

## Key Blend Data

if frame amount is 1

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | Float| Value. |

else

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| Float| Frame. |
| -0x04 | 4| Float| Value. |
| -0x08 | 4| Float| Slope. |