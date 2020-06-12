This file controls all the game code. For those interested in testing edits, I suggest dumping with Dolphin emulator and run the dol directly (use the newer Dolphin builds which support that and also make sure it is also dumped with the newer builds)

##  E-Gadd's Lab (0x2FE2A0)
* Referenced Path : /Iwamoto/map1/hakase.arc

### Scene Lights
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x2FE2D8 | 16 | LightingInfo| Controls lighting directions. |
| -0x2FE2EC | 4 | Color| Controls lighting color. |




## Lighting Info
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | LightEntry| Light0 |
| -0x04 | 4 | LightEntry| Light1 |
| -0x08 | 4 | LightEntry| Light2 |
| -0x0A | 4 | LightEntry| Light3 |


## Light Entry
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | Int16| Unknown. (0) |
| -0x02 | 1 | Byte| Orientation |
| -0x03 | 1 | Byte| Unknown |

## Color
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 1 | Byte| R |
| -0x01 | 1 | Byte| G |
| -0x02 | 1 | Byte| B |
| -0x03 | 1 | Byte| A |