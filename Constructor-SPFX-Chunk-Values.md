## Description

The SPFX chunk is found inside the [level files](https://github.com/shlainn/game-file-formats/wiki/Constructor-level-files) and contains the placement for all objects in game.

The known values and their formats are:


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

