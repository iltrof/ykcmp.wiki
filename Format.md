# YKCMP_V1 archive format

A YKCMP_V1 archive consists of a simple header followed by the compressed data.
Here's what the header looks like:

| Offset | Length |                                          |
|--------|--------|------------------------------------------|
| 0x0    | 8      | YKCMP_V1                                 |
| 0x8    | 4      | Some unknown value; seems to always be 4 |
| 0xC    | 4      | Size of the archive (with header)        |
| 0x10   | 4      | Size of the uncompressed data            |