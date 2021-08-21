# BASIC variables

The AdveBuilder engine communicates with the BASIC program through some of the "permanent" variables `A%` - `Z%`, as follows:

Variable | Meaning
---------|--------------------------------------------------------------------------------
D%       | Destination.  If command is a movement command, the room in that direction.
E%       | Error.  If non-zero, determines stock message displayed at `action_cmd`.
I%       | Index of word. Start address of last word parsed.
K%       | Light status for destination room.
L%       | Light status for current room.
M%       | Modifier  (second word from command).  At `action_cmd`, can also mean Message.
N%       | Noun  (last word from command, may be = M%).
R%       | Current room.
V%       | Verb  (first word from command).

**Note that only the least significant byte is touched by the game engine  (except for I% where the least significant two bytes are used).**  It is recommended to set all these variables to zero when your game first loads.  Avoid trying to store values outside the range 0-255, or else the game engine might have a different idea than BASIC whether something is zero.

## Assembler Labels

The following variables are defined in the AdveBuilder engine Source Code as entry points and workspaces:

### Entry Points

`select_room` unpacks the room record corresponding to `R%` and stores the light status in `L%`, the exits in memory locations starting at `exits` and preloads the stream pointer with the room's description message.  If the room is lit, any objects being carried by the player that were picked up in the dark are transferred to the main inventory.

`art_light` sets `L%` under the following circumstances:
+ The light source is active and the player is carrying the light source
+ The light source is active and the light source is in the current room

(It's also possible for your BASIC program to do its own logic to update `L%`.)

`disp_desc` exits without doing anything if the room's description is not to be displayed.  If the description is wanted, it displays a stock message that the room is dark if `L%` is zero; otherwise, it displays the room's description.

`disp_exits` exits without doing anything if the room's description is not to be displayed or `L%` is zero; otherwise, it lists the available exits in the form of a comma-delimited list with an "and" sign after the penultimate one, e.g. `North, East & West`.

`get_cmd` sets `V%`, `M%`, `N%` and `I%` dependent upon the command typed.  If `TAKE` is entered without an object, `N%` will be set according to the first object found.  `I%` will be set to the address, within the command buffer, of the last word read by the parser; this may be useful if you need to implement something fancy  (for instance, a telephone where a certain number must be dialled to trigger an action -- you can pick up on the verb number for the `DIAL` command, and access the number dialled as `$I%`.)  It also updates `E%` where appropriate  (i.e. for a built-in command determined to be impossible, usually because an exit is unavailable, or the object referred to is neither in the room nor in hand), and maybe D% and K% if the command is a direction.

`action_cmd` first reads the value of `E%` and, if non-zero, displays that numbered stock message and returns.  Otherwise, if the command is a built-in one -- movement including `BACK`, `LOOK`, `EXAMINE`, `TAKE`, `DROP` or `INVENTORY` -- it actions the command by updating `R%` and `L%`, forcing the display of a room description, displaying an object's `EXAMINE` message, adjusting the location of the given object or listing the objects carried and the count of unidentified objects picked up in the dark.

`get_state_bit` reads the value of a bit **B0** - **B255** in the game state.  You must use `USR` in BASIC to capture the processor status.  On entry, A holds the bit to read.  On return, Z=1 if the bit is 0 or Z=0 if the bit is 1.

`clear_state_bit` clears a game state bit **B0** - **B255**.  On entry, A holds the bit to clear.

`set_state_bit` sets a game state bit **B0** - **B255**.  On entry, A holds the bit to set.

`select_msg` selects and displays a game message given in A.

.select_sysmsg selects and displays a stock message given in A.

`test_avail` tests the availability of the object referred to by the noun in a command; an object is deemed "available" if it is either in the player's hands **OR** in the current room.  You must use `USR` in BASIC to capture the processor status.  On entry, BASIC variable `N%` holds the number of the object to check.  On return, Z=1 if the object is available  (either being carried, or in the room with the player).

`test_avail_X` does likewise, but for the object whose ID number is in the X register.  (Would you be surprised to learn it is literally the instruction immediately following `LDX bas_var_N` ?)

`init_game` initialises all game state bit and character registers to zero, the locations of all objects to their starting locations, displays the **WELCOME** stock message and forces a description to be displayed.

### Workspaces

Some BASIC variables are used for addresses of byte-sized variables.

In BBC BASIC, a single byte of memory can be accessed directly with the `?` operator, which can be used on the left-hand or right-hand side of an = sign to write or read it directly. `?addr%` means the byte in location `addr%`. `addr%?offset%` means the byte in location (`addr%` + `offset%`).  In the second form, the thing before the `?` must be a variable; but in either form the thing after the `?` can be a variable, constant or expression  (probably in brackets, because ? has quite a high priority anyway and you want your expression to have an even higher one).  This makes it easy to access lists of bytes as used by the machine code program.

`gsc` is **g**ame **s**tate **c**haracter and holds the address of the first game state register **C0**.  The **C** registers are accessed in BASIC as `gsc?reg%`.  For example, to decrease the value in **C4**, use `gsc?4 = gsc?4 - 1`.

`loc` is the address of the first byte of the object locations.  The location of an object can be accessed in BASIC using `loc?obj%`.  For example, to set the location of object #14 to the room in which the player is currently standing, use `loc?14=R%`.  There is no object 0; `loc` itself holds the number of objects in the game plus one.

`emo` is **e**xits **m**inus **o**ne and holds the table of destination rooms from each possible exit.  We subtract one to be able to use an offset of 1 for North, and so use the values of `V%` directly.  For instance, you can create an exit to the Northwest  (verb #7)  by assigning a value to the location `emo?7` immediately after returning from `select_rm`.  `BACK` is verb #11; so if you wish to create a strictly one-way path, you can use `emo?11=0` to block exit 11 on arrival.


