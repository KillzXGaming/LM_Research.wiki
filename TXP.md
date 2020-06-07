These control texture pattern animations by switching texture indices in materials found in .mdl files.

## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16 | Unknown. (Always 1?) |
| -0x02 | 2 | UInt16 | Unknown. (Always 0?) |
| -0x04 | 2 | UInt16 | Material Animation Group Count.|
| -0x06 | 2 | UInt16 | Frame Count.|
| -0x08 | 4 | UInt32 | Key Data Offset.|

After the header is the material animation groups.

## Material Animation Group

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16 | Key Buffer Size. |
| -0x02 | 2 | UInt16 | Material Index |
| -0x04 | 2 | UInt32 | Padding.|
| -0x06 | 2 | UInt16 | Key Count.|
| -0x08 | 4 | UInt32 | Key Data Offset.|

## Key Data

Key data is used to index different textures.
These are simply a list of UInt16s. Use the key data offsets per group and loop by key count.

### Used resources
https://github.com/opeyx/Dolhouse/blob/master/Dolhouse/Dolhouse/Engine/TXP.cs