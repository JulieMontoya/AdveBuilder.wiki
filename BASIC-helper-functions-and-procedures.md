# BASIC helper functions and procedures

The BASIC stub provides the following FNs and PROCs:

## PROCsb(A%)

**S**et **B**it.  This PROCedure calls an entry point in the game engine to set a game state bit.  For example, if the player has activated the light source, then call `PROCsb(9)` to set **B9** to indicate to the engine that the light source is active.

## PROCcb(A%)

**C**lear **B**it.  This PROCedure calls an entry point which does the opposite of the above.  For example, if the player has turned off the light source, then call `PROCcb(9)` to clear **B9** to indicate to the engine that the light source is inactive.

## FNb(A%)

**B**it.  This FuNction uses `USR` to call an entry point which reads a game state bit and return the processor status flags.  The BASIC function returns 0 for `FALSE` if the Z flag was set  (i.e., the state bit was _not_ set),  or -1 for `TRUE` if the Z flag was not set  (i.e., the state bit _was_ set).  For example, if a command should behave differently depending on the value of game state bit **B6**, then this can be read as `FNb(6)` and the BASIC program proceed accordingly.

## PROCm(A%)

**M**essage.  This PROCedure calls an entry point in the game engine which uncompresses and displays a message from the game database with proper line wrapping, so you do not have to deal with awkward multi-line PRINT statements yourself.  Usually you would just set `V%` to either the `LIVE` or `DIE` special command, `M%` to a message number and let `action_cmd` deal with displaying a message, but this is made available in case you ever need it.

## PROCsm(A%)

**S**tock **M**essage.  This does likewise for a stock message.  Usually you would just set `E%` to indicate an error with a command and let `action_cmd` deal with displaying a stock message, but this is made available in case you ever need it.

## FNa

**A**vailable.  This FuNction uses `USR` to call an entry point which checks the location of the object specified by `N%`, and sets Z if the object is either in-hand or in the same room as the player  (and thus available for a command).

## FNh(X%)

**H**ere.  This FuNction does something similar, but accepts a parameter to check the availability of _any_ object, not just the one in the current command.  You may need to use it if, for example, an action requires multiple objects to be available in order to complete it. 

## FNv(A%)

**V**isited.  This FuNction checks whether or not a given room has been visited.  This may be used to implement various conditional behaviours, such as giving a clue if the destination of a concealed exit has not been visited within a certain number of turns, or implementing fiendish mazes.

Names have been kept deliberately short so as to minimise space consumption.
