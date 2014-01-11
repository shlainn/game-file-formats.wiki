## Description

Save game files contain all the information necessary to resume an interrupted game. The format looks like IFF (same as [Level Files](Constructor-Level-files)) but Save files have only one chunk V150 and the size information is... strange.
The names of save files range from SLOT0.DAT - SLOT9.DAT

## Header

The save files have a 1184 byte header. Most of it is unknown.

    Offset   Type      Description
    --------------------------------------------------------------------------------
    0x000    char[4]   Looks like an FourCC. Always V150
    0x004    uint32    Following that logic this would data size. But no. Always 440848
    0x008    char[32]  Save game name string. Zero terminated.
    ...
    0x040    uint32    Days since start (aka The Date)
    ...
    0x114    uint8     Reference to which level file is used (00-04).
    ...

## Map Data

Next are 3 blocks of map data. 

The first is like the MAPD chunk in [Level Files](Constructor-Level-files), just updated. 
<table>
<tr><td>Size:</td><td>uint16 * height * width</td></tr>
</table>

The second is like the EORD chunk in [Level Files](Constructor-Level-files), just updated. 
<table>
<tr><td>Size:</td><td>uint8 * height * width</td></tr>
</table>

The third block is new. It seems to be related to object placement. I call it ObjectMap
<table>
<tr><td>Size:</td><td>uint16 * height * width</td></tr>
</table>

## Player Data

Next up are 5 blocks of 4656 bytes. Details to be completed.


    Offset   Type      Description
    --------------------------------------------------------------------------------
    0x000    uint32    HQ ID (from ObjectMap) 0x6002 = Council, 0x6003 Green, ...
    ...

## Something

3 strange blocks. 

The first is 592 bytes starting right after player data. It contains player names.

The second is huge and consists of many UUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUU. And some data. And more UUUUUUUUUUUUUUUUUUUUUUUUUUUUUU.

The third has many small numbers. 0x01 - 0x08

WIP.

## Building Data

448 bytes each.

    Offset   Type       Description
    --------------------------------------------------------------------------------
    0x000    uint32     ID
    0x004    uint32[3]  Looks like Building IDs from ObjectMap
    ...
    0x030    uint32     Owner ID (0=Council, 1=Green, 2=Red, 3=Blue, 4=Yellow)
    ...
    0x05C    uint32[2]  Building entrance X/Y
    0x064    uint32[2]  Southern corner of site
    0x06C    uint32[2]  Size of site
    0x074    uint32[2]  Entrance to site (hole in fence)
    ...
    0x084    uint32     Max Health
    0x088    uint32     Current Health
    ...

The block is terminated by '0xFFFFFFFF' and an uint32

## Character Data

432 bytes each.

    Offset   Type       Description
    --------------------------------------------------------------------------------
    0x000    uint32     ID
    ...
    0x06C    uint32     Character Type (see below)
    ...
    0x0D8    uint32[2]  Position X/Y
    ...
    0x144    uint32     Health

Character types

    0    Worker
    1    Foreman
    2    Repairman
    4    TenantM
    5    TenantF
    7    Baby
    8    Child
    9    Teenager
    
    12    Thief
    18    Police
    22    fires and stuff?

The block is terminated by '0xFFFFFFFF' and an uint32

## Estate Data

Entries of 236 bytes, each.

    Offset   Type       Description
    --------------------------------------------------------------------------------
    0x000    uint32     ID
    0x004    uint32     x position of top right corner
    0x008    uint32     y position of top right corner
    0x00C    uint32     x position of bottom left corner
    0x010    uint32     y position of bottom left corner
    ....
    0x048    uint32     name (0000 0490 = JUNGLE, 0000 0491 = Well Blown, 0000 0492 = Hernia Farm)
    0x04C    uint32     cost
    ....

And 123 bytes at the end... 