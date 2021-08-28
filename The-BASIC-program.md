# The BASIC Program

The actual logic for the puzzles in the game is provided by a BASIC program.  The program makes calls to subroutines in the game engine which perform all the mundane aspects -- selecting a room, overriding its dark status if the player is carrying an active light source, displaying its description, listing the available exits, listing objects in the room, accepting commands, performing simple movement and and object manipulation and displaying error messages.



For example, mending a pipe might require you to have chewed a piece of chewing gum and be carrying the used gum and a roll of duct tape.  Your program needs to check the variables `V%` and `N%` and, **IF** they correspond to `MEND PIPE` **AND** `R%` indicates that the player is in the room with the leaking pipe **AND** the game state flags indicate that the gum has been chewed **AND** the chewed gum is available **AND** the duct tape is available, **THEN** update the game state to indicate that the pipe has been mended and display a message indicating that the command was successful.

In _Birthday Adventure_, the player can `EXAMINE` the gas meter inside the cupboard for a clue how to proceed, and the detail will be dependent upon a game state bit. We can use the following code to handle the command EXAMINE METER:
```
 1160IFV%=13ANDN%=6ANDR%=1ANDFNb(7)=0ANDFNb(5)PROCm(18):E%=0:V%=0
 1170IFV%=13ANDN%=6ANDR%=1ANDFNb(7)<>0ANDFNb(5)PROCm(19):E%=0:V%=0
```
This looks a little complicated because the BASIC has been written compactly, as though it were important to save every byte ..... because it will get that way. Line 1160 can be broken down as follows, writing it with plenty of whitespace as one might do on a modern system with plenty of memory:

```
1160 IF V% = 13
        AND N% = 6
        AND R% = 1
        AND FNb(7) = 0
        AND FNb(5)
     THEN PROCm(18)
        : E% = 0
        : V% = 0
```

**IF** the verb is 13 (`EXAMINE`), **AND** the noun is 6 (`METER`), **AND** the player is in room 1, **AND** game state bit **B7** is zero (`FNb(bit%)` is a function which returns `TRUE` if a game state bit is set, or `FALSE` if it is clear.  **B7** being zero indicates that the coin has not yet been inserted into the meter; it will be changed to 1 when the coin is inserted), **AND** **B5** (which indicates that the cupboard has been opened) is not zero, **THEN** display message #18 (`PROCm(msg%)` is a PROCedure which displays a given numbered message), set the error state to 0 (no error) and set the verb to 0 to override the original `EXAMINE` command (the engine would otherwise display the message "You see nothing out of the ordinary", which is the stock response to `EXAMINE` if no message is specified for an object).

The most complex piece of login in _Birthday Adventure_ is this:

```
 2020IFE%<>10ANDloc?9=6AND(R%>3ANDR%<7)ANDFNb(12)=0gsc?3=gsc?3+1:IFgsc?3>6PROCsb(12):PROCm(20):PROCm(21)
 2030IFR%=3ANDFNb(13)=0ANDFNb(12)PROCsb(13):PROCm(22):PROCm(21):PROCm(23)
```

Let's break it down again.  Line 2020:

```
IF E%<>10
   AND loc?9 = 6
   AND (R% > 3 AND R% < 7)
   AND FNb(12) = 0
THEN gsc?3 = gsc?3 + 1
   : IF gsc?3 > 6
     THEN PROCsb(12)
        : PROCm(20)
        : PROCm(21)
```

**IF** `E%` is not **GAME_OVER**  (we are at the bottom of the game loop, having just actioned a command which may have been fatal; and we don't want to spoil the 'Game Over' message with a clue that is now useless)  **AND** object #9  (the glowstick)  is in room #6  (where it started)  **AND** **B12**  (which indicates that the clue has been delivered)  is not set **THEN** increase **C3**  (`gsc?reg%` is how we access the **C** state registers in BASIC);  and after doing so, **IF** **C3** is more than 6 **THEN** set **B12** and display messages #20 and #21.

This is all an elaborate way of delivering a clue if the player seems to be stuck:  if the player has been in the bare brick room / top of ladder / loft area  (rooms #4-6)  for more than 6 turns, is still alive and object #9  (the glowstick)  is still in room #6  (the loft),  then we display a preamble `You hear something! It sounds like your own voice, coming from very far away:'` and a message apparently from the player in the future, `'I don't know if you can hear this, but this is me from the future. If you are still stuck, you have to use TAKE on its own.'`.

The following line is where we tie up the loose ends of the space-time continuum, by shouting into the past the _same_ message we received while trapped, immediately after escaping from the bare brick room:

```
IF R% = 3
   AND FNb(13) = 0
   AND FNb(12)
THEN PROCsb(13)
   : PROCm(22)
   : PROCm(21)
   : PROCm(23)
```

**IF** the player is in room #3  (the blue room, where the player lands on escaping the loft)  **AND** **B13** is not set  (meaning, the message has not yet been displayed)  **AND** **B12** is set  (otherwise, there was no message from the future)  **THEN** set **B13** and display messages 22, 21 and 23, which looks like this:

```
Suddenly, a swirling time vortex opens
before you! You feel a strange
compulsion to shout into it:
'I don't know if you can hear this, but
this is me from the future. If you are
still stuck, you have to use TAKE on its
own.'
The time vortex closes as suddenly as it
opened, and you snap back to normal.
```

If the player manages to work out for themself what to do within 6 moves, then "You have to use TAKE on its own" is never displayed and no time vortex opens up.

And while it does seem an elaborate length to go to for a simple eight-room test case, this was where play testers seemed to get stuck, so it's probably for the best; after all, what fun is a puzzle you can't solve?

## Entry Points

The various entry points into the machine code game engine are described below.

### init_game

This initialises everything in order to start a new game.  On return, the welcome message has been displayed, all objects are in their initial locations and all game state registers contain 0.

### select_room

This unpacks the database record for the current room to find its light status  (returned in `L%`),  the destination rooms for each direction  (in a block in memory)  and the starting address for its description text.

At this stage, the exits have not yet been displayed; so we can modify their availability or destination, if applicable.  For example, in a study, we might check the game state to see if a bookcase has been moved; and if so, open an exit leading to a secret passage.

### art_light

This handles an artificial light source that may be carried by the player or placed in a room.  In accordance with tradition, this is object #9, and is considered to be active when game state bit **B9** is set.  This allows for a simple bi-state object to be used.  If a polystate object is used  (e.g. to represent a light source which must be prepared somehow before it can be used; e.g. a flashlight which can exist without batteries, with batteries but switched off, switched on or with spent batteries),  you will need to set **B9** at the same time as its **C** register.  If the light source is permanently active, object #9 can be made stateless  (and object #10 used as a normal object)  but it is still necessary to set **B9** sometime after calling `init_game`.

On return, the light status may be upgraded to "light" in accordance with the game state.  

Depending on the exact details of your game, this logic may not be sufficient; for example, there may be more than one object that can be used as a light source, or there might be several rooms which change from dark to light when a generator is started or a fuse mended.  You can omit the call to it altogether, or supplement it with your own logic to set L% when desired. 

### disp_desc

This displays either the room's description or the stock message **DARK**, if required.

### disp_exits

This lists the available exits.  You do not need to call it if your description text already includes details of the available exits.  

### list_objects

This lists the objects in the room.

### get_cmd

This accepts a command and sets some BASIC variables to indicate what the command was and, if it is a built-in one, whether it will be successful or fail.  However, the game state has _not_ yet been updated to reflect the effect of the command.

It is thus possible for the BASIC program to tamper with a built-in command.  For instance, catching an animal might depend on the player carrying, or not carrying, a particular object.  

This is also the stage at which the bulk of the puzzle logic is likely to occur:  any command that just requires a message to be printed to action it can simply be changed to `LIVE`  (or perhaps `DIE`)  and the appropriate message selected.  Or you can set `V%=0` if you have already called `PROCm` to print the message.

### action_cmd

This actually performs the action according to a built-in command, or displays an error message if the command is not successful.

Note if you are counting turns somewhere in the game state: `SAVE` and `RESTORE` count as _one_ turn.  This is because when `RESTORE` is actioned, it will restore the count from when the `SAVE` command was actioned.  If your turn-counting has to be so tight that even using `SAVE` could make the game unwinnable, then you will need to deduct a turn _before_ actioning `SAVE` to ensure the game is still winnable immediately afterwards.  


```
   10MODE7
   20D%=0:E%=0:I%=0:K%=0:L%=0:M%=0:N%=0:R%=0:V%=0
   30HIMEM=&4900
   40*L.M.ABENGIN
   50*L.D.BIRTHDY
   60*K.1HELP|M
   70*K.2INV|M
   80*K.3TAKE|M
   90*K.4BACK|M
  100stream_ptr=&70
  110cmdbuf=&900
  120loc=&5B80
  130exits=&5F42
  140prev_rm=&5F50
  150get_state_bit=&5FD0
  160clear_state_bit=&5FD3
  170set_state_bit=&5FD6
  180select_msg=&5FD9
  190select_sysmsg=&5FDC
  200test_avail=&5FDF
  210test_avail_X=&5FE2
  220init_game=&5FE5
  230select_room=&5FE8
  240art_light=&5FEB
  250disp_desc=&5FEE
  260disp_exits=&5FF1
  270list_objects=&5FF4
  280get_cmd=&5FF7
  290action_cmd=&5FFA
  300inventory=&5FFD
 1000CLS
 1010CALLinit_game
 1020REPEAT
 1030CALLselect_room
 1040CALLart_light
 1050CALLdisp_desc
 1060CALLlist_objects
 1070?&82=0
 1080W%=USRget_cmd
 1090IF?cmdbuf<33THENV%=12:E%=0
 1100REMPRINT"V%=";V%;" M%=";M%;" N%=";N%;" E%=";E%;" NR=";D%;" I%=&";~I%;" L%=";L%
 2000CALLaction_cmd
 2010IF?cmdbuf=81THENE%=10
 2020UNTILE%=10
 2030END
 9990END
10000DEFFNpeek(P%)
10010Q%=!P%AND&FFFF:IFQ%>32767Q%=Q%OR&FFFF0000
10020=Q%
10030DEFPROCpoke(P%,Q%)
10040!P%=!P%AND&FFFF0000ORQ%AND&FFFF
10050ENDPROC
10060DEFFNb(A%)
10070=(USRget_state_bit AND&2000000)=0
10080DEFPROCsb(A%)
10090CALLset_state_bit
10100ENDPROC
10110DEFPROCcb(A%)
10120CALLclear_state_bit
10130ENDPROC
10140DEFPROCm(A%)
10150CALLselect_msg
10160ENDPROC
10170DEFPROCsm(A%)
10180CALLselect_sysmsg
10190ENDPROC
10200DEFFNa
10210=(USRtest_avail AND&2000000)<>0
10220DEFFNh(X%)
10230=(USRtest_avail_X AND&2000000)<>0
```