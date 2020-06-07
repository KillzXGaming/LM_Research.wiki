This file format (Glow Entity Beacon) controls glow sprites used by ghosts and some items. These sprites attach to mdl bones.

## Header
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Count. |
| -0x04 | 0x64 * Count | Sprite[Count] | Sprites. |


## Sprite
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | Int16| Bone index for faded sprite. |
| -0x02 | 2 | Int16| Bone index for glow sprite. |
| -0x04 | 4 | Byte[4]| RGBA Color. |
| -0x08 | 48 | [Point[4]](https://github.com/KillzXGaming/LM_Research/wiki/GEB#point)| Sprite points (controls size of sprite). |
| -0x38 | 32 | [Vector2[4]](https://github.com/KillzXGaming/LM_Research/wiki/GEB#vector2)| Texture coordinates. Scales by 2 and wrap mode mirrors. |
| -0x58 | 4 | Float| Glow sprite fade intensity. |
| -0x5C | 4 | Float| Position X (Relative to the bone connected)  |
| -0x60 | 4 | Float| Position Y (Relative to the bone connected) |

## Point
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | [Vector2](https://github.com/KillzXGaming/LM_Research/wiki/GEB#vector2)| Position. |
| -0x08 | 4 | Uint32| Padding (0 on all geb files). |

## Vector2
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | Float| X. |
| -0x04 | 4 | Float| Y. |


### Used resources
 - https://github.com/opeyx/Dolhouse/blob/master/Dolhouse/Dolhouse/Engine/GEB.cs