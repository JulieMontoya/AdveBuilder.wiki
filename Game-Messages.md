# Game Messages

Game messages are specific to a particular game.  They may be displayed automatically by the game engine, for instance when an object is `EXAMINE`d, or using `PROCm(msg%)` in BASIC in response to some action.

Each message is compressed, starting on a byte boundary.  A table of the starting address of each message is generated, and a copy of the table's starting address is placed in a known location; so the game engine code can find the starting address of any message and uncompress and display it.

