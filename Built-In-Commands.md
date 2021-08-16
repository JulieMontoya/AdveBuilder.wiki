# Built-In Commands

The game engine provides all the logic for simple movement and object manipulation.  When a command is accepted and parsed, it is checked to see if it is a built-in command; and if so, a further rough feasibility check may be performed.  Control then returns to BASIC until the command is actioned.

This allows the BASIC program not only to implement commands beyond those built into the engine, but to interfere with the effects of built-in commands where necessary.  For example, there might be a location where objects `DROP`ped end up destroyed or possibly transported intact to another location.  Or there might be a particular exit such as a narrow doorway which becomes unavailable when carrying certain objects.

Two special commands, `DIE` and `LIVE`, are only intended to be invoked by logic in the BASIC program.  `DIE` displays the message given by the BASIC variable `M%` and ends the game with the **GAME_OVER** stock message.  `LIVE` similarly displays the message given by `M%`, but keeps the player alive for another turn.  No change is made to the game state.  `DIE` and `LIVE` also **ignore** any error condition in `E%`, in order to simplify the BASIC logic

The game state is updated when the command is **actioned**.  Calling `action_cmd` first checks for `DIE` or `LIVE`; then, if neither of these commands is being actioned, reads the value of `E%`.  If this is not zero, then this indicates an error.  The corresponding stock message is displayed and control is passed back to BASIC.  If `E%` is zero and the command is recognised as a built-in one, then any desired changes are made to the game state.

## DIRECTIONS

The direction commands recognised are `NORTH`, `NORTHEAST`, `EAST`, `SOUTHEAST`, `SOUTH`, `SOUTHWEST`, `WEST`, `NORTHWEST`, `UP`, `DOWN` and `BACK`, along with abbreviations `NE`, `SE`, `SW` and `NW` and synonyms `CLIMB` and `DESCEND`.  (Even if only four compass directions are used in an actual game, the packing scheme uses only one bit to represent a no-exit.)

### Check

The feasibility check consists of determining whether or not an exit is available in the selected direction, and if so setting `D%` and `K%` accordingly; otherwise, setting `E%` to **NO_EXIT**.

### Action

The destination room in `D%` is checked again, in case the BASIC logic has altered it to indicate a no-exit.  If the movement is permitted, the action consists of updating `prev_rm` from R%, and updating `R%` to match the destination.  Otherwise, stock message **NO_EXIT** is displayed.

## LOOK

Repeats the description of a room.

### Check

No check is required; `LOOK` is always available.

### Action

Set `show_desc` to force the description to be displayed at the next turn.

## EXAMINE

Displays a message corresponding to the player examining a named object, or the stock message **EXAM_0SPEC** if there is nothing interesting about the object.  Synonym `READ`.

### Check

If the object is not available  (i.e., neither carried nor in the room)  then `E%` is set to **NOT_HERE**.

### Action

The action consists of selecting and unpacking the object and displaying its `EXAMINE` message.  This is represented by its starting address, which may be defined as that of the stock message **EXAM_0SPEC** if the object is not interesting enough to examine.

## TAKE

Pick up a named object; or if no object is specified, the first movable object, ordered by ID, in the room.  Synonyms `GET`, `PICKUP`.

### Check

If the object is not in the room, `E%` is set to **NOT_HERE**.  If the object cannot be carried, `E%` is set to **CANT_DO**.

If no object is given, search for objects in the room which can be picked up; and either set `N%` to the first one found, or else set `E%` to **NOT_HERE**.

### Action

If the feasibility check failed and `E%` is non-zero, the stock message specified by `E%` is displayed and control returns to BASIC.  If `E%` is zero and `L%` is non-zero, the object specified by `N%` is moved to room 0  (carried by the player).  If `E%` is zero and `L%` is zero, the object specified is moved to room 255  (carried, but picked up in the dark and not identified).

## DROP

Put down a named object.  Synonyms `LEAVE`, `PUTDOWN`.

### Check

If the player is not  (knowingly; objects that were picked up in the dark are ignored here)  carrying the object, set `E%` to **NO_CARRY**.

### Action

Move the object specified by `N%` to room `R%`.

## INVENTORY

Display a list of objects carried by the player.  Synonyms `CARRYING`, `LIST`.

### Check

No check is required; `INVENTORY` is always available.

### Action

Stock message **PRE_INV** is displayed.  Any objects whose location is 0  (i.e., "carried")  are listed, indented and with the first letter capitalised for neatness.  If there are any objects in location 255  (i.e., "picked up in darkness and unidentified")  the count of these is shown.  If there is nothing to display, stock message **INV_NONE** is displayed.

## SAVE

Save the complete state of the game to disc in a manner that can be restored later.

### Check

No check is required; `SAVE` is always available.

### Action

The current and previous rooms `R%` and `prev_rm` are stored in the game state area and a parameter block set up for `OSFILE`.  If the command has more than one word, the last word is treated as a filename; otherwise, a default filename is used.  A call is made to `OSFILE &00` to save the game state area.

## RESTORE

Restore a previously-saved game state and resume play from that position.

### Check

No check is required; `RESTORE` is always available.

### Action

A parameter block is set up for `OSFILE`.  If the command has more than one word, the last word is treated as a filename; otherwise, a default filename is used.  A call is made to `OSFILE &FF` to load the game state area, `R%` and `prev_rm` are read back from the game state area and `show_desc` is set to force a description to be displayed on the next turn.

## RESTART

Abandon all progress and restart a game from the beginning.

### Check

No check is required; `RESTART` is always available.

### Action

The game state is initialised as for a new game, including displaying the stock message **WELCOME** and forcing the description to be displayed.

## DIE

### Check

No check is required; `DIE` is only available at the action stage.

### Action

The message whose ID is in `M%` is displayed.   `E%` is set to **GAME_OVER** and the corresponding stock message is displayed.

## LIVE

### Check

No check is required; `LIVE` is only available at the action stage.

### Action

The message whose ID is in `M%` is displayed.

