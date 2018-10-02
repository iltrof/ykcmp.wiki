# Decompressing YKCMPs

The compressed data is a stream of operators, each one consisting of one, two or three bytes. The operators tell us to copy chunks of data either from the input to the output, or from the output to the output.

## The algorithm

Given YKCMP-compressed data as an input, we read one byte of the input and decide what to do next depending on that byte. Let's name that byte N.

* If N < 0x80, then we have to copy the next N bytes from the input to the output. E.g. `03 AB CD EF` in the input translates into `AB CD EF` in the output.

* Otherwise, if N < 0xC0, we will have to go backwards in the output and copy some data from there into the output. The value of N tells us how many bytes to go back, and how many bytes to copy. If N has the hexadecimal form `XY`, then we need to go back `Y + 1` bytes and copy `X - 0x8 + 1` bytes. E.g. `B7` in the input translates into "Go 8 bytes back and copy 4 bytes from the output into the output" (`7 + 1 = 8`; `0xB - 0x8 + 1 = 4`).

* Otherwise, if N < 0xE0, we need to read the next byte. N together with that next byte will have the form `XX YY`. We then need to go back `YY + 1` bytes and copy `XX - 0xC0 + 2` bytes. E.g. `D0 20` in the input translates into "Go 0x21 bytes back and copy 0x12 bytes from the output into the output" (`0x20 + 1 = 0x21`; `0xD0 - 0xC0 + 2 = 0x12`).

* Otherwise we need to read the next two bytes. Together with N they will have the form `XX XY YY`. Again, we need to go back `YYY + 1` bytes and copy `XXX - 0xE00 + 3` bytes. E.g. `F0 01 FF` in the input translates into "Go 0x200 bytes back and copy 0x103 bytes from the output into the output" (`0x1FF + 1 = 0x200`; `0xF00 - 0xE00 + 3 = 0x103`).

Afterwards we can continue reading the next byte until nothing is left.

## Example
Input:
```
09 73 68 65 20 73 65 6C    .she sel
6C 73 A5 02 61 20 AD BA    ls..a ..
04 62 79 20 74 C3 17 C2    .by t...
11 03 6F 72 65             ..ore
```

1. `09 73 68 65 20 73 65 6C 6C 73` = "append 73 68 .. 6C 73 (`she sells`)". \
Output: `she sells`

2. `A5` = "go back 6, copy 3". \
Output: `she sells se`

3. `02 61 20` = "append 61 20 (`a `)". \
Output: `she sells sea `

4. `AD` = "go back 14, copy 3". \
Output: `she sells sea she`

5. `BA` = "go back 11, copy 4". \
Output: `she sells sea shells `

6. `04 62 79 20 74` = "append 62 79 20 74 (`by t`)". \
Output: `she sells sea shells by t`

7. `C3 17` = "go back 0x18 = 24, copy 5". \
Output: `she sells sea shells by the se`

8. `C2 11` = "go back 0x12 = 18, copy 4". \
Output: `she sells sea shells by the sea sh`

9. `03 6F 72 65` = "append 6F 72 65 (`ore`)". \
Output: `she sells sea shells by the sea shore`