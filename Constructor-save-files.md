## Description

Save files contain all the information necessary to resume an interrupted game.

Their format looks like IFF (as used by [Level Files](Constructor-Level-files)) but Save files have only one chunk, labelled V150, and the size information is... strange.

The names of save files ranges from SLOT0.DAT - SLOT9.DAT dependant upon the save slot selected in game 

## Header Data

Save files start with a 1184 (0x4A0) byte header.

    Offset   Type      Description
    --------------------------------------------------------------------------------
    0x000    char[4]   Looks like an FourCC. Always V150
    0x004    uint32    So this would data size, but no. Always 440848 (0x0006BA10) or 280626688 (0x10BA0600) Big Endian
    0x008    char[32]  Save game name string. Zero terminated
    ...
    0x040    uint32    Number of days that have passed in game (aka The Date)
    ...
    0x114    uint8     Reference to which level file is used (00-04)
    ...

## Map Data

Next are 3 blocks of map data:

* The first is like the MAPD chunk in [Level Files](Constructor-Level-files), just updated. 
<table>
<tr><td>Size:</td><td>uint16 * width * height</td></tr>
</table>

* The second is like the EORD chunk in [Level Files](Constructor-Level-files), just updated. 
<table>
<tr><td>Size:</td><td>uint8 * width * height</td></tr>
</table>

* The third block is new. It seems to be related to object placement. I call it ObjectMap
<table>
<tr><td>Size:</td><td>uint16 * width * height</td></tr>
</table>

For reference, the level sizes are as follows:

<table>
<tr><th>Level</th><th>Width</th><th>Height</th><th>Size</th></tr>
<tr><td>1, 2, 3</td><td>279</td><td>278</td><td>77562</td></tr>
<tr><td>4, 5</td><td>280</td><td>279</td><td>78120</td></tr>
</table>

## Player Data

Next up are 5 blocks of 4656 (0x1230) bytes, 1 for the council and 1 for each player:

    Offset   Type      Description
    --------------------------------------------------------------------------------
    0x000    uint32    HQ ID (from ObjectMap) 0x6002 = Council, 0x6003 Green, ...
                       0000 if player isn't in the game
    ...
    0x014    uint32    Money
    ...

## Unknown Data

Then 3 strange blocks:

* The first is 592 bytes starting right after player data. It contains player names.

* The second is huge and consists of many UUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUU. And 4096 bytes of some data. And more UUUUUUUUUUUUUUUUUUUUUUUUUUUUUU. 22900 bytes in total, it seems.

* The third has many small numbers. 0x01 - 0x08

## Building Data

A variable amount of blocks for storing building data. 448 (0x1C0) bytes each.

Terminated when the ID reads '0xFFFFFFFF' which is then followed by a single uint32.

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

## Character Data

A variable amount of blocks for storing character data. 432 (0x1B0) bytes each.

Terminated when the ID reads '0xFFFFFFFF' which is then followed by a single uint32.

    Offset   Type       Description
    --------------------------------------------------------------------------------
    0x000    uint32     ID
    ...
    0x06C    uint32     Character Type (see below)
    ...
    0x0D8    uint32[2]  Position X/Y
    ...
    0x0E0    uint32     First Name Index
    0x0E4    uint32     Last Name Index
    ...
    0x144    uint32     Health

Character types

    0    Worker
    1    Foreman
    2    Repairman
    3    ??
    4    TenantM
    5    TenantF
    6    ??
    7    Baby
    8    Child
    9    Teenager
    10   ??
    11   ??
    12   Thief
    18   Police
    22   Fires and stuff?
    ??   Gangster
    ??   Squatter
    ??   Psycho
    ??   Clown
    ??   Mr Fixit
    ??   Ghost
    ??   Thug
    ??   Hippy
    ??   Zombie
    ??   Cockroach
    ??   Dog
    ??   Delivery Man

Interestingly, although the character IDs start at 0000 and increase by 1 each time, the final 3 are 01E0, 01E1 and 01E2. (Probably the 2 council workers that pave the roads and the 1 council worker that blows up sold buildings.)

## Estate Data

A level dependant amount of blocks for storing estate data. 236 (0xEC) bytes each.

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

## Footer Data

And 39 (0x27) bytes at the end. However this may vary, as this section said it was 123 previously!

The final 7 bytes read "SYNCCHK".