## Description

SPR files are collections of sprites and other game graphics. All sprites are 8-bit palette images with transparency. The palette is provided externally from [LEVEL-Files](Constructor-Level-files). SPR files can have a corresponding [SHD file](Constructor-.SHD-files) which has shadow sprites for all sprites. 

Most of this information is from <http://www.black-mesa.freeserve.co.uk/>

## Format

SPR files contain a header with offsets to every sprite in the file.

    0x00 uint32        num       number of sprites in the
    0x04 uint32[num]   offsets   offset to sprite data or 0 if there is no sprite

Offsets can be 0. In this case no sprite data is present and the entry should be skipped.

Each sprite has an 8 byte header

    0x00 int16         offsX     X Offset to the origin of the sprite
    0x02 int16         offsY     Y Offset to the origin of the sprite
    0x04 uint16        width     Sprite width in pixels
    0x06 uint16        height    Sprite height in pixels

After that follows the image data. Transparent areas are RLE-encoded. Any bytes with a value of zero are followed by a byte giving the length of the transparent run. Bytes with a value > 0 point to palette entries.
Note that this doesn't apply to FONTS.SPR and MICE.SPR.
MICE.SPR does not use RLE for transparency, however color 0 is still the transparent color.
FONTS.SPR still WIP.

Some sprites in HOUSES.SPR are overlayed on the previous sprite to create animations. It is unclear yet if this is indicated anywhere or hardcoded.