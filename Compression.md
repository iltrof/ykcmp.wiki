# Compressing into YKCMPs
We have two options for compressing a file into YKCMP format. One of them is proper, the other one is just an easy way out.

## The easy way out
If we just want to make a valid YKCMP archive, but don't want to concern ourselves with the compression itself, YKCMP has us covered. We can use the fact that during decompression YKCMP allows us to copy up to 0x7F bytes from the compressed input into the decompressed output.

Basically we need to split our uncompressed file into chunks of size 0x7F and then "compress" them like this:

Uncompressed: `[chunk0] [chunk1] [chunk2] ...`

Compressed: `7F [chunk0] 7F [chunk1] 7F [chunk2] ...`

Done :ok_hand:

## Proper compression
While tricky to implement, the proper compression algorithm isn't very complicated.

We start scanning the uncompressed data, and at each point we calculate how many bytes we can copy from the data we have already read. With YKCMP we have the following restrictions: we can go at most 0x1000 bytes backwards and copy at most 0x202 bytes. Though it seems that if we restrict ourselves so that we can only go 0x202 bytes backwards, the compression is still good enough (and is several times faster).

Having figured out the greatest number of bytes we can copy from the previous 0x1000 bytes, we just encode that number (and also the number of bytes we have to go back). If we cannot copy anything from the previous 0x1000 bytes, we just store the new bytes uncompressed.