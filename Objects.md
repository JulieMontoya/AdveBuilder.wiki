# Objects

Objects in AdveBuilder have at least the following attributes:

+ A "carryable" status
+ A description of the object as a noun phrase, for listing it in the player's inventory
+ A description of the object as a complete sentence, for listing it in a room description
+ A message which is displayed when the object is `EXAMINE`d

Objects may also include _statefulness_ data as described below.

## Stateful Objects

Objects may be _stateless_ or _stateful_.  A stateless object exists in only one state, and always has the same description and `EXAMINE` text.  A stateful object is one which can exist in two or more states; for example, the umbrella in _Birthday Adventure_ can be folded or open.  The AdveBuilder engine can change the displayed text automatically in accordance with the contents of a game state register.

A _bi-state_ object exists in one of two states.  If the like-numbered game state bit is 0, then the object is displayed normally.  If it is 1, then whenever the object is referred to, then the description text or `EXAMINE` message for the _next_ numbered object will be substituted.  (This surrogate object is never referred to directly in the game).

There are several stateful objects in _Birthday Adventure_.  The umbrella, the gas meter cupboard, the glowstick and the mother hen are all bi-state, as can be seen from the database:

```
INSERT INTO objects VALUES(1,2,1,1,0,'an umbrella (folded)','There is a colourful umbrella here, folded up.',
'It''s folded up, but it looks quite colourful.');
INSERT INTO objects VALUES(2,254,1,0,0,'an umbrella (opened)','There is a colourful umbrella here, opened.',
'It''s quite large and very colourful now it''s opened out.');

INSERT INTO objects VALUES(5,1,0,1,0,'','There is a small cupboard here.','');
INSERT INTO objects VALUES(6,254,0,0,0,'','There is a small cupboard here with a gas meter inside it.','');

INSERT INTO objects VALUES(9,6,1,1,0,'a small plastic tube','There is a small plastic tube here.',
'The tube is made of soft translucent white plastic. It contains a liquid and a small glass vial.');
INSERT INTO objects VALUES(10,254,1,0,0,'a glowing glowstick','There is an activated glowstick glowing here.',
'It is giving off a yellowish glow.');

INSERT INTO objects VALUES(11,8,0,1,0,'','There is a vicious-looking mother hen here!','7');
INSERT INTO objects VALUES(12,254,0,0,0,'','There is a mother hen here, pecking at a bag of bird seed.','7');
```

In each case, the surrogate object is given a non-existent starting room, so its description will never ordinarily appear.  The umbrella is _always_ referred to as object #1.  Game state bit 1 is used to indicate whether it will be described as folded or opened, and which message is displayed when it is `EXAMINE`d.  Game state bit 5 indicates whether the meter cupboard is open.  Game state bit 9 determines whether object 9 will be described as a plastic tube or an active glowstick, and game state bit 11 determines how the mother hen is described.

Note that the `EXAMINE` message for the hen is just the number 7.  When the database is packed, this will be detected as numeric and packed as a reference to message 7.  The cupboard has no `EXAMINE` message, which will be packed as a reference to stock message 9.

A _polystate_ object can exist in several states.  A polystate object has an associated _byte_ register in the game state are, which can indicate any object to be used as a surrogate.  For example, a game might contain a bottle which is initially full of milk, which must be used to solve one puzzle, and later refilled with water and used to solve another puzzle.  A programmer who is not averse to allowing players to stalemate themselves might also allow the bottle to be broken by careless play, and a _really_ evil programmer might want to make the glass shards fatal if picked up without gloves.  Whether players will forgive such brutality is dependent upon the quality of the puzzles and the text in the rest of the game ;)

## Movable and Fixed Objects

Every object has a single bit indicating whether or not it can be picked up and carried.  Any attempt to `TAKE` an object with a carry status of 0 will give the **CANT_DO** stock message.

## Overriding Built-in Behaviour

Sometimes, it is necessary to implement logic more complex than that built into the AdveBuilder engine.  For instance, the `EXAMINE` command just knows how to display a message associated with an object; and, if the object is a stateful one, whether to use the one from the real object or its surrogate, depending on the object's own associated game state register.  This is adequate for the vast majority of cases, but sometimes we need to do something other than the built-in behaviour of a command.

In _Birthday Adventure_, the player can `EXAMINE` the gas meter which is hidden inside the cupboard for a clue how to proceed, and the detail will be dependent upon a game state bit.  We can use the following code in BASIC, after `get_cmd` has been called but before `action_cmd`, to handle the command `EXAMINE METER`:
```
 1160IFV%=13ANDN%=6ANDR%=1ANDFNb(7)=0ANDFNb(5)PROCm(18):E%=0:V%=0
 1170IFV%=13ANDN%=6ANDR%=1ANDFNb(7)<>0ANDFNb(5)PROCm(19):E%=0:V%=0
```

This looks a little complicated because the BASIC has been written compactly, as though it were important to save every byte .....  because it will get that way.  Line 1160 can be broken down as follows, writing it with plenty of whitespace as one might do on a modern system with plenty of memory:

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

**IF** the **verb** is 13 (`EXAMINE`), **AND** the **noun** is 6 (`METER`), **AND** the player is in **room** 1, **AND** game state bit 7 is zero  (`FNb(bit%)` is a function which returns TRUE if a game state bit is set, or FALSE if it is clear.  Game state bit 7 being zero indicates that the coin has not yet been inserted into the meter; it will be changed to 1 when the coin is inserted),  **AND** game state bit 5  (which indicates that the cupboard has been opened; the 5 is forced by the bi-state object 5)  is not zero, **THEN** display message #18  (`PROCm(msg%)` is a PROCedure which displays a given numbered message),  set the error state to 0  (no error)  and set the verb to 0 to override the original `EXAMINE` command (the engine would otherwise display the message "You see nothing out of the ordinary", which is the stock response to `EXAMINE` if no message is specified for an object).

Line 1170 is similar, but displays message _#19_ if the coin _has_ been inserted into the gas meter.

Under any circumstance which does not match one or the other of these lines, the command parser will have pre-selected the "not here" message in response to `EXAMINE METER`  (since object 6 is always considered to be in "room 254", whether or not we are co-opting its associated text snippets to substitute for object 5)  and we can just let `action_cmd` do its thing, as this behaviour is correct  (the player is not in room 1, or the cupboard has not been opened).

The same principle can be used when objects `DROP`ped in a particular room should be destroyed, or end up in a different room from where the player is currently standing.

# Object Record Format

+ Carryable: 1 => can carry, 0 => fixed
+ States: 0 => stateless, 10 => bi-state, 11 + 6 bits => polystate
+ Examine: 0 => nothing special, 10 + 8 bits giving length of "in room" message => embedded text, 11 + 6 bits giving message number => game message
+ Padding bits if needed to reach byte boundary
+ Length of "carried" description (1 byte)
+ "Carried" description (as a noun phrase), ending with &00
+ Padding bits if needed to reach byte boundary
+ "In room" description (as a sentence), ending with &0D
+ Padding bits if needed to reach byte boundary
+ Examine message -- if present
+ Padding bits if needed to reach byte boundary -- if examine message present

field        | bits        | meaning
-------------|-------------|-----------------------------------------
carry status | 0           | cannot carry
carry status | 1           | can carry
states       | 0           | stateless object
states       | 10          | bi-state object controlled by **Bo**
states       | 11 + 6 bits | poly-state object controlled by **Cx**
examine      | 0           | nothing special
examine      | 10 + 8 bits | included message at given offset
examine      | 11 + 6 bits | display given numbered game message
