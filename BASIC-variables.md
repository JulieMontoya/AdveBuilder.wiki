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

`select_room` unpacks the room record corresponding to `R%` and stores the light status in `L%`, the exits in memory locations starting at `exits` and preloads the stream pointer with the room's description message.  If the room is lit, any objects being carried by the player that were picked up in the dark are transferred to the main inventory.

`art_light` sets `L%` under the following circumstances:
+ The light source is active and the player is carrying the light source
+ The light source is active and the light source is in the current room

(It's also possible for your BASIC program to do its own logic to update `L%`.)

`disp_desc` exits without doing anything if the room's description is not to be displayed.  If the description is wanted, it displays a stock message that the room is dark if `L%` is zero; otherwise, it displays the room's description.

`disp_exits` exits without doing anything if the room's description is not to be displayed or `L%` is zero; otherwise, it lists the available exits in the form of a comma-delimited list with an "and" sign after the penultimate one, e.g. `North, East & West`.

`get_cmd` sets `V%`, `M%`, `N%` and `I%` dependent upon the command typed.  If `TAKE` is entered without an object, `N%` will be set according to the first object found.  `I%` will be set to the address, within the command buffer, of the last word read by the parser; this may be useful if you need to implement something fancy  (for instance, a telephone where a certain number must be dialled to trigger an action -- you can pick up on the verb number for the `DIAL` command, and access the number dialled as `$I%`.)  It also updates `E%` where appropriate  (i.e. for a built-in command determined to be impossible, usually because an exit is unavailable, or the object referred to is neither in the room nor in hand), and maybe D% and K% if the command is a direction.

`action_cmd` first reads the value of E% and, if non-zero, displays that numbered stock message and returns.  Otherwise, if the command is a built-in one -- movement including `BACK`, `LOOK`, `EXAMINE`, `TAKE`, `DROP` or `INVENTORY` -- it actions the command by updating `R%` and `L%`, forcing the display of a room description, displaying an object's `EXAMINE` message, adjusting the location of the given object or listing the objects carried and the count of unidentified objects picked up in the dark.


