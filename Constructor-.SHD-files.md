## Description

SHD files are image archives very similar to [SPR files](Constructor-.SPR-files). They contain shadow images for game objects (trees, houses, characters). Shadows are 1-bit monochrome bitmaps.

## Format

The header is the same as in [SPR files](Constructor-.SPR-files) with offsets to every sprite in the file.

    0x00 uint32        num       number of sprites in the
    0x04 uint32[num]   offsets   offset to sprite data or 0 if there is no sprite

Offsets can be 0. In this case no sprite data is present and the entry should be skipped. The order of sprites is the same as in the corresponding SPR: Object[n] has Shadow[n]. If an object has no shadow, the SHD entry is 0.

Each sprite has an 8 byte header as in [SPR files](Constructor-.SPR-files)

    0x00 uint16        unk1      Unknown
    0x02 uint16        unk2      Unknown
    0x04 uint16        width     Sprite width in pixels
    0x06 uint16        height    Sprite height in pixels

After that follows the image data. Image data is encoded bitwise MSB first (1=shadow, 0=transparent). Line changes happen only after full bytes, overhanging bits are truncated.
