# Compressing into YKCMPs
We have two options for compressing a file into YKCMP format. One of them is proper, the other one is just an easy way out.

## The easy way out
If we just want to make a valid YKCMP archive, but don't want to concern ourselves with the compression itself, YKCMP has us covered. We can use the fact that during decompression YKCMP allows us to copy up to 0x7F bytes from the compressed input into the decompressed output.

Basically we need to split our uncompressed file into chunks of size 0x7F and then "compress" them like this:

Uncompressed: `[chunk0] [chunk1] [chunk2] ...`

Compressed: `7F [chunk0] 7F [chunk1] 7F [chunk2] ...`

Done :ok_hand:

## Proper compression
While tricky to implement, the idea behind the algorithm isn't very complicated.

We start scanning the uncompressed data, and at each point we calculate how many bytes we can copy from before. With YKCMP we have the following restrictions: we can go at most 0x1000 bytes backwards and copy at most 0x202 bytes. Though it seems that if we restrict ourselves so that we can only go 0x202 bytes backwards, the compression is still good enough (and is several times faster).

Having figured out the greatest number of bytes we can copy from the previous 0x1000 bytes, we just encode that number (and also the number of bytes we have to go back). If we cannot copy anything from the previous 0x1000 bytes, we just store the new bytes unencoded.

## Example of proper compression
Input: `she sells sea shells by the sea shore`.

1. Our output is empty at the moment, so we can't copy anything from it. The first four characters (`she `) are unique, so we have to simply copy them. `she ` in hex is `73 68 65 20`. \
Output = `04 73 68 65 20`

2. Next we encounter an `s`. We could encode it as "go back 4, copy 1", but that doesn't save us any bytes. The situation is similar for the next 4 characters (`ells`), so we stick to unencoded copying for now. `sells` in hex is `73 65 6C 6C 73`. \
Output = `09 73 68 65 20 73 65 6C 6C 73`

3. At this point we recognize that ` se` from ` sea` is the same as ` se` from ` sells`. We can therefore encode this ` se` as "go back 6, copy 3", which corresponds to `A5`. \
Output += `A5`

4. We cannot copy the next `a` (0x61) from existing output, so we store it in unencoded form. \
Output += `01 61`

5. We can take the following ` s` from ` sells`, i.e. we encode it as "go back 10, copy 2". This corresponds to `99`. \
Output += `99`

6. Next is `he`, which we can copy from `she`. That is, "go back 14, copy 2", which corresponds to `9D`. \
Output += `9D`

7. We can copy `lls ` from `sells `. "go back 11, copy 4", or `BA`. \
Output += `BA`

8. The following `by t` (hex: `62 79 20 74`) has unique characters, so we store them in uncompressed form. \
Output += `04 62 79 20 74`

9. Next we have `he se`, which we can copy from `she sells`. That is, "go back 24, copy 5", or `C3 17`. \
Output += `C3 17`

10. `a sh` can be copied from `sea shells`, so "go back 18, copy 4", or `C2 11`. \
Output += `C2 11`

11. `ore` (`6F 72 65`) has unique characters (and `e` is not worth copying), so we store them unencoded. \
Output += `03 6F 72 65`

Final output:
```
09 73 68 65 20 73 65 6C 6C 73
A5 01 61 99 9D BA
04 62 79 20 74
C3 17 C2 11
03 6F 72 65
```