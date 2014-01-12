## Description

LEV01.DAT - LEV05.DAT are level description files for the 5 scenarios in Constructor. They use the Interchange File Format (IFF) format. Level files contain information about

* the palette (CMAP Chunk)
* terrain sprites (BLKS Chunk)
* map data (MAPD Chunk)
* additional map information (EORD Chunk)
* Object placement (SPFX Chunk)
* something (BRSH Chunk)

A lot of the information on this site is taken from <http://www.black-mesa.freeserve.co.uk/>

## IFF Format

The interchange file format (IFF) is a chunked format for storing various kinds of data. Each chunk looks like this:

    0x00   char[4]     FourCC   Chunk Identifier
    0x04   uint32      size     Data size
    0x08   byte[size]  data     Chunk Data

The level data is wrapped into a FORM chunk. It's data part consists of a 4 byte subheader "MAPS" and further subchunks which follow the IFF format and have all the level information.

## CMAP Chunk

This is the color palette. It is also used for the sprites. 256 entries of 3 bytes each. RGB format. Color 0 is treated as transparent.

## BLKS Chunk

Isometric terrain blocks. 256 bytes per block which results in a 32x15 image drawn in an isometric style. No line separators, just a block of data to be arranged like this.

    ..............XXXX..............
    ............XXXXXXXX............
    ..........XXXXXXXXXXXX..........
    ........XXXXXXXXXXXXXXXX........
    ......XXXXXXXXXXXXXXXXXXXX......
    ....XXXXXXXXXXXXXXXXXXXXXXXX....
    ..XXXXXXXXXXXXXXXXXXXXXXXXXXXX..
    XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
    ..XXXXXXXXXXXXXXXXXXXXXXXXXXXX..
    ....XXXXXXXXXXXXXXXXXXXXXXXX....
    ......XXXXXXXXXXXXXXXXXXXX......
    ........XXXXXXXXXXXXXXXX........
    ..........XXXXXXXXXXXX..........
    ............XXXXXXXX............
    ..............XXXX..............

There are 256 X in this listing... :)

## MAPD Chunk

This chunk contains the terrain data for the map. It has a 4 byte header

    0x00   uint16     width    Map Width
    0x02   uint16     height   Map Height

After the header are width*height uint16 entries pointing to terrain sprites from the BLKS Chunk. From each uint16, the 12 lower bits are the sprite ID and the 4 highest bits are flags for flipping the bitmap.

    tile & 0x0FFF     Tile ID (sequential number in BLKS)

    tile & 0x1000     horizontal flip
    tile & 0x2000     vertical flip

A block of data which contains the same information as the MAPD Chunk also appears in [Save Files](Constructor-Save-files). There it is updated to reflect the status of the running game.

## EORD Chunk

This chunk contains the additional data for the map. It has no header. The data are width*height uint8 entries. The meaning is unclear. Observed values:

    0x00     empty space
    0x01     roads
    0x02     sidewalks
    0x04     buildings can be placed here

Other values are rarely observed. It is possible that those are flags of some kind.
A block of data which contains the same information as the EORD Chunk also appears in [Save Files](Constructor-Save-files). There it is updated to reflect the status of the running game.

## SPFX Chunk

This chunk appears to be for object placement, fixed starting positions and such.

The format seems to be:
        
    multiple times:
    uint16     x       X position on the map
    uint16     y       Y position on the map
    uint16     value   can mean different things
    ...
 
    uint16     end     Terminator (FFFFh)

The length of data after 'value' varies depending on the value in 'value'. Here are the known values and their formats:

    value:    0830h
    desc :    Team's HQ
    data :
    uint16    y check   Must match y position above
    uint16    Team      The team the HQ belongs to (0 - Council, 1 - Green, 2 - Red, 3 - Blue, 4 - Yellow)
    uint16    y check   The y position again, must match above
    uint16    Skill     The skill level of the player (to be confirmed, normally 0) (From <http://www.black-mesa.freeserve.co.uk/>)
    uint16    unknown   unknown
    uint16    unknown   unknown
    uint16    FFFFh     Terminator
    
    notes:    If the team's HQ is placed on a valid square but there isn't enough room left on the land to build it a random location is used instead.
              It is possible to place a HQ on a piece of land without the gate touching the pavement. Doing so will make it impossible for anyone to get in or out of the HQ.
- - -
    value:    08FBh
    desc :    
    data :
    uint16    FFFFh     Terminator
- - -
    value:    08FCh
    desc :    Tree
    data :
    uint16    FFFFh     Terminator
- - -
    value:    08FDh
    desc :    Tree
    data :
    uint16    FFFFh     Terminator
- - -
    value:    08FEh
    desc :    Tree
    data :
    uint16    FFFFh     Terminator
- - -
    value:    08FFh
    desc :    Tree
    data :
    uint16    FFFFh     Terminator

## BRSH Chunk

Unknown. WIP.

