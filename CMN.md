Camera animations used in events.

### Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Frame Count. |
| -0x02 | 2 | UInt16| Padding. |
| -0x04 | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Position X. |
| -0x0A | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Position Y. |
| -0x10 | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Position Z. |
| -0x16 | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Target X. |
| -0x1C | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Target Y. |
| -0x22 | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Target Z. |
| -0x28 | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Unknown. |
| -0x2E | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Field Of View. |
| -0x34 | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Z Near. |
| -0x3A | 6 | [Group](https://github.com/KillzXGaming/LM_Research/wiki/CMN#group)| Z Far. |
| -0x40 | 4 | Float | Unknown. (1.18) |

### Group

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2| UInt16| Key Count. |
| -0x02 | 2| UInt16| Begin Index. |
| -0x04 | 2| UInt16| Element Count. |

## Key Data

**Starts after 68 bytes in the file.**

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