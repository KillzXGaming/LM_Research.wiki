This format controls timing animations

## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Sequence Count. |
| -0x02 | 2 | UInt16| Frame Count. |
| -0x04 | 4 | UInt32| Sequence Offset. |

After is key data in floats. To obtain these, you go through all sequences, seek here and multiple the begin index * 4. 

## Sequence

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 28| String| Name. |
| -0x1C | 4| UInt32| Key Count. |
| -0x1E | 2| UInt16| Begin Index. |
| -0x20 | 2| UInt16| Element Count. |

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

### Used Resources
https://github.com/opeyx/Dolhouse/blob/master/Dolhouse/Dolhouse/Engine/TMB.cs