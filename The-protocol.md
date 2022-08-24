# The ImgWriter protocol

<!-- Copyright (c) 2022 Pyry Lahtinen -->

ImgWriter uses its own protocol to save data inside images.

## Data being written

The binary data being written to image consists of the following parts:

1. Protocol version. The first byte holds a positive integer indicating which version of the protocol has been used. When following this paper, the number is 1.
2. SHA256 checksum. The subsequent 32 bytes contain the digest of the payload. This can and should be used to validate the payload when reading.
3. Data type. Next 10 bytes hold a utf-8 encoded string containing the file extension (e.g. “txt” or “bin”) of the payload. A special case is ten zero bytes, which stands for unknown.
4. Payload length. Number of bytes of the payload padded into length of 8 bytes and stored in big-endian format.
5. The payload itself. This is the part from which the SHA256 digest of the section 2 has been taken and whose length is stored in the section 4.

### Limitations
The length of the payload must be able to be represented in 8 bytes. Theoretical maximum length of the payload is thus 2<sup>64</sup>-1 bytes.

The length of the whole binary data being written is p+51 bytes where p is the length of the payload. Since one byte is written in one pixel, the monther image must contain at least this many pixels.

## The writing algorithm

The binary data is written byte-by-byte, one byte per one pixel. Writing starts from the top right corner and moves from left to right and top to bottom. Each byte must be 8-bit. Writing happens by altering the R, G and B values of the pixel so that they have wanted modulo (see table and example below). If the byte is `0bAAABBBCC`, AAA will be written to R value, BBB to G value and CC to B value. If the image is in RGBA mode, the A value will be let untouched.

If the mother image is larger than it has to be to hold the binary data, the unnecessary pixels can just be left untouched. These pixels will be situated after the written binary data.

Using this algorithm means that no RGB value is modified by more than 7, and in most cases by only 3 or 4. Thanks to this feature, human eye cannot see the changes.

0 | 1 | 2 | 3 | 4 | 5 | 6 | 7
-- | -- | -- | -- | -- | -- | -- | --
0 | 1 | 2 | 3 | 4 | 5 | 6 | 7
8 | 9 | 10 | 11 | 12 | 13 | 14 | 15
16 | 17 | 18 | 19 | 20 | 21 | 22 | 23
24 | 25 | 26 | 27 | 28 | 29 | 30 | 31
⁝ | ⁝ | ⁝ | ⁝ | ⁝ | ⁝ | ⁝ | ⁝
248 | 249 | 250 | 251 | 252 | 253 | 254 | 255

**Example:** We want to write byte `0b01010111` to a pixel whose RGB color is (14, 122, 214). First, we split the byte into parts: AAA=010, BBB=101, CC=11. Then, we convert those parts into decimal: AAA=2, BBB=5, CC=3. To alternate the R value of the pixel, we look up values from the above table in column 2 (the value of AAA). The numbers from that column that are closest to the original R value are 8 and 16. To write the byte, alternate the R value to either one of these numbers (e.g. use random to choose) and repeat the process for G and B values.