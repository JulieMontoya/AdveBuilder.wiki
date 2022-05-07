The **game engine** is at the heart of everything.  It provides a set of machine code routines to handle all the following:
+ Select and unpack individual records from a database
+ Display room and object descriptions (`LOOK`)
+ Alter the way certain objects are described depending on the game state
+ Keep track of which rooms have been visited by the player
+ Handle picking up and carrying objects which may be present in any room (`TAKE` and `DROP`)
+ Suppress descriptions of dark rooms
+ Display additional information about objects (`EXAMINE`)
+ List the player's inventory (`INVENTORY`)
+ Handle the player's movement from room to room by compass directions (`NORTH`, `SOUTHEAST`, `UP` &c.)
+ Accept commands from the player, look up words in an internal dictionary and return their associated numbers
+ Test the feasibility of built-in commands (for instance, only allow objects to be picked up if they are in the current room and defined as "carryable")
+ Display text messages from the database
+ `SAVE` and `RESTORE` the state of the game
+ Transparently handle wrapping of text, so words are never split across lines; and do so in a way that is compatible with `PRINT` in BASIC

The game engine works in conjunction with a compressed database file  (which is generated from an SQLite
database on the host system)  which holds all the game text and dictionaries, and a BASIC program which
`CALL`s the machine code subroutines.  Information is passed between BASIC and machine code using some of
the "permanent" integer variables `A%` - `Z%`, and through defined areas of memory.

The supplied minimal BASIC program just runs the game engine functions.  This already allows the player
to wander around the rooms and collect, examine and drop objects.  Commands will automatically be
converted to numbers representing the verb, modifier and noun.  The program is extended with `GOSUB`routines
or `PROC`edures to provide commands other than the built-in ones, and/or to override the built-in behaviour.
Helper functions are included to read game state bits and check whether objects are "available"  (i.e.,
either carried or present in the room with the player).  You can then construct a series of IF statements
to check the feasibility of a command and manipulate the game state accordingly.

## TEXT WRAPPING

Text wrapping is performed transparently by intercepting OSWRCH.  Printable characters are buffered until
a space, newline or NUL / BRK is encountered; if there is room on the current line to fit the contents
of the buffer, they are printed at the end of the current line, otherwise they are printed at the beginning
of the next line.  If the terminating character is a space, a space is printed after the word unless the
word exactly reached the right-hand marking and the cursor is now at the beginning of a line. In any
case, the buffer is then cleared for the next word. 

While text wrapping is active, you just need to `PRINT` text with spaces between words, and the game
engine will take care never to let a word overflow the end of a line  (unless you try to display more
than 40 characters without a space).  If you end a `PRINT` statement with a semicolon, you must make
sure the last character printed is a space or `CHR$(0)` to force-flush the word buffer.

It is necessary to turn off text wrapping before user input is expected, so characters will appear
as soon as they are typed; and also before printing any control characters or Teletext graphics.  Entry
points `wrap_on` and `wrap_off` are provided to turn text wrapping on and off respectively.

Automatic capitalisation is also provided:  if the next non-space character after a full stop,
exclamation mark or question mark, is a lower-case letter, then it will be substituted with its equivalent
upper-case letter.  This improves the compression efficiency by using the (more frequently-occurring, so
represented by a shorter code) lower-case version of the letter at the beginning of a sentence.  An entry
point `shift_on` is provided, for when it is necessary to force an upper-case letter without having just
printed an end-of-sentence marker.

## GAME STATE

The game engine provides a set of general-purpose registers which are `SAVE`d and `RESTORE`d by
built-in commands, for the purpose of keeping track of game state.  There are 256 **bit** registers
which can take either of two states, and 64 **character** (byte) registers which can take any of up
to 256 states.  The appearance of certain objects can be affected directly by state registers.

BASIC helper functions are provided to allow your BASIC program to read and write the bit registers;
the character registers can be accessed directly using the `?` operator.

**IMPORTANT:** If you are using a state register to count turns, _do not change the count on a_ `SAVE`
_or_ `RESTORE` _command!_  Otherwise, the `SAVE` will waste a turn in the same game; `RESTORE` will
restore the value that was `SAVE`d, but then it will get updated and waste a turn in the restored
game.

## ROOMS

A **room** within the game refers to a fixed location  (which may actually be  part of a larger room, or
outdoors);  with a long description  (which is displayed on the first visit, or when the player types
`LOOK`), an optional short description  (which is displayed on subsequent visits)  and  (usually)  one
or more exits to other rooms.

The game engine is designed with the expectation that the available exits from a room will be listed in
some detail in its long description, but not in the short description.  If the room has already been
visited and a short description is been provided, a list of available directions will be automatically
generated and displayed after the room description.  But if there is no separate short description, then
the list of directions will be suppressed.

### DARK

Rooms may be defined in the database as **light** or **dark**.  In a dark room, the description is
suppressed in favour of a stock message saying that it is too dark to see anything.  Objects can be
picked up unseen using just `TAKE`, but will not be identified in the player's inventory until the
player moves into the light.

This behaviour can be overridden by game logic at the appropriate stage.

### EXITS

Rooms are connected by **exits**; each of which has a starting room, a direction and a destination
room.  This creates a one-way connection, thus allowing for a path to change direction between
leaving one room and entering the next.  You can use this to create a curved corridor, or a classic
maze.

When the player enters a room, its light status, exit destinations and the addresses of its short
and long descriptions are unpacked from the database.  At this point, nothing has been displayed
yet, and it is possible to manipulate the exit destinations and light status depending on the game
state.  (For instance, an exit may become available if a task has been performed; outdoor locations
may become dark after sunset; indoor locations may become lit if a power supply can be arranged
somehow.)

The player may also be carrying some sort of portable light source, such as a lantern or
flashlight.  This is explicitly allowed for in the game engine:  there is a subroutine to change
the light status of a room to light if object #9 is carried or present in the room, and state bit
B9 is set.  (The number 9 is chosen for historical reasons; it was what Scott Adams used in the
_Adventure International_ series of games.)

## OBJECTS

In the course of the game, the player will encounter various **objects**, some of which can be picked up
and carried and used in various ways to perform tasks and progress through the game.

An object has a "carryable" status, a long description  (which is displayed with a room's description),
a short description  (which is displayed in inventory listings, and may be blank if the object cannot
be carried), a starting location and an optional `EXAMINE` message in the database, and a current
location in the game state.

### EXAMINE TEXT

It is possible for an object to have a static message displayed when it is `EXAMINE`d.  This behaviour may
be overridden if necessary.

### OBJECT LOCATIONS

An object, obviously, should only exist in one place at any time.  Every object has a current location,
which is part of the game state; and a starting location, which is stored in the game database.  After
a room's location is displayed, any objects in the room are listed.

The special location 0 is used for objects which are being carried.  The special location 255 is used
for unidentified objects which have been picked up in darkness.  Objects which are out of play  (yet to
be discovered by `SEARCH`ing, or consumed in the course of completing a task)  may be given any room
number which cannot be reached in the game; 254 was used in _Birthday Adventure_ and _Bobajob Street_
but the final choice is left to the programmer.

### STATEFUL OBJECTS

The game engine incorporates a mechanism whereby the description data and `EXAMINE` message, if applicable,
for an object can be substituted with the data for a different object, dependent upon game state.  This allows
the appearance of an object to be changed easily as things are done to it, while referring to the object by
the same number all the time.

## COMMANDS

The player enters a command, which may take any of the following forms:

```
VERB
```

```
VERB NOUN
```

```
VERB MODIFIER
```

```
VERB MODIFIER NOUN
```

Note that parts of speech are used in rather a loose sense here: after all, we are not considering the Queen's
English, but some limited, artificial dialect.  A command such as `NORTH` is arguably an abbreviation of
"GO NORTH"; however, in our dialect, "to North" acts as a verb meaning "to go North in some manner".  Likewise,
"modifiers" may be adjectives  (if they are modifying the noun, as in `PUSH GREEN BUTTON`); or prepositions or
adverbs (if they are modifying the action, as in `GET INSIDE BOX`.)

The dictionary numbers for the verb, modifier and noun are returned in the BASIC variables `V%`, `M%` and `N%`
respectively.  If the command is a built-in one, its feasibility will have been tested if applicable, but
nothing will have changed yet.  This allows the programmer to override built-in behaviour, by implementing
their own behaviour instead.  Built-in commands only take effect when **actioned**.  

## PARSING COMMANDS

The first word of the command is found and its location in memory stored in the BASIC variable `I%`.  The
word is then matched against the verbs dictionary.  If it is identified as a "noise word"  (i.e., not
significant; remember, in our dialect, `WALK` in `WALK SOUTH` would be a noise word and `SOUTH` the verb)
then the parser moves on to try matching the next word in the command, updating `I%` accordingly.

A typed word is deemed to match a dictionary word if all the letters typed match the same number of letters
at the beginning of the dictionary word.  This allows words to be abbreviated, for the convenience of the
player.  If the typed word is longer than the dictionary word, then it is deemed not to match; this means
`NORTHEAST` will never match `NORTH`.  But `NORTH` _would_ match `NORTHEAST`; so it is important to arrange
the dictionary so shorter words are tested before longer ones.

If a match was found, the word's value from the verbs dictionary is stored in the BASIC variable `V%` and
the parser continues.  (Synonyms are handled implicitly, by giving them the same value in the dictionary;
for instance, `GET` and `TAKE` both return 14.)  Otherwise, it returns with `V%=0`, `M%=0` and `N%=0`.

As soon as we have found a verb, we switch dictionaries.  This allows noun values to be aligned, as far as
possible, with the objects to which they refer.  The first non-noise word after the verb is treated as the
**modifier** and stored in the BASIC variables `M%` and `N%`  (because we don't know, until we have reached
the end of the typed command, whether there is actually a separate verb).  If the command is only one word
long, or the second word does not match any in the dictionary, then the parser returns with `M%=0` and
`N%=0`.

Any words after the second are matched in turn against the modifier/noun dictionary, and `N%` updated
accordingly, until either the end of the command is reached or a word is found that does not match any
in the dictionary.  Thus, the last word of the command will be treated as the **noun**.

On return from parsing, `I%` always contains the location in memory of the last thing the parser was
looking at.  This allows for the programmer to do their own matching without adding every possibility
as a dictionary word.  For instance, there may be a telephone in the game where the player has to `DIAL`
a certain number; there is no need to store all the possible numbers in the dictionary, the programmer
can just read the value of `$I%` directly to see what the player "dialled".

### DICTIONARY NUMBERS

Words looked up in the dictionary return a number; words which have the same number will be treated as
synonyms of each other.  Separate dictionaries are used for verbs and "others"  (nouns and modifiers).

### VERB NUMBERS

Certain verb numbers are reserved for the built-in commands, as follows:

Number | Verb
------:|------------------
1-10   | Directions
11     | BACK
12     | LOOK
13     | EXAMINE
14     | TAKE
15     | DROP
16     | INVENTORY
17     | SAVE
18     | RESTORE
19     | RESTART
20     | DIE (pseudo-command)
21     | LIVE (pseudo-command)

.........!.........!.........!.........!.........!.........!.........!.........!

The `LIVE` and `DIE` pseudo-commands are intended to be invoked by your own
code.  They display message number `M%` from the database and either give the
player another turn or not, respectively.  This is envisaged as being the
most common case for a user-supplied command.

### NOUN AND MODIFIER NUMBERS

Modifiers and nouns share a dictionary.

Nouns are expected to return the numbers of the objects to which they refer.
If an object must be referred to using an adjective as a modifier, you will
need to provide your own code to handle this.

Modifier numbers may be assigned arbitrarily; in practice you probably will
want to have them grouped together so you can use adjective numbers -- with
a suitable offset subtracted -- as indices into an array of object numbers,
referring to the same noun with different adjectives  (for instance, a red
button, a green button, a yellow button and a blue button).  

### VERB

Verbs such as `SOUTH`, `LOOK` and `INVENTORY` are intransitive  (they aren't done _to_ something specific)  or
reflexive  (they are done _to_ the subject), and so don't need a noun.

`TAKE` is normally a transitive verb, requiring a noun to indicate what is to be taken.  However, the game engine
incorporates a special feature (for the player's convenience, but which also forms the basis of one of the
puzzles in _Birthday Adventure_) where `TAKE` on its own picks up the first carryable object listed in the room
description.

### VERB NOUN

Verbs such as `DROP` are transitive and require a noun to make sense.

### VERB MODIFIER

A command such as `BREATHE DEEPLY` consists of a verb and a modifier.

### VERB MODIFIER NOUN

Sometimes there may be several objects with a similar description; such as a red button and a green button, requiring
the player to use an adjective to identify which one they mean.  This behaviour is not provided intrinsically by the
game engine, but may easily be added by the programmer.  

### HANDLING MODIFIERS

In the simplest case, when an adjective applies only to one possible noun, the modifiers themselves can be
aligned numerically with the objects to which they refer.  For example, if both a 9mm. spanner and a 13mm.
spanner exist in the game, you can use the words `9MM` and `13MM` to refer directly to the respective spanner
objects, and give `SPANNER` some sentinel value.  If we see this special noun, we can look at the modifier,
maybe do some heuristics based on the locations of the real objects if there is no modifier, and adjust `N%`
accordingly.

### VERB NOUN [NOISE] NOUN

This form really exists only as a useful by-product of the architecture.  A command such as `HIT NAIL WITH HAMMER`
is parsed as verb: HIT, modifier: NAIL, noun: HAMMER.  Similarly `GIVE RECORDER TO EMMA` is parsed as verb: GIVE,
modifier: RECORDER, noun EMMA.  (Note that `GIVE EMMA RECORDER` would also make sense.  Since the TO gets lost in
the parsing process, you will have to assume which of `M%` and `N%` refers to what is being given, and which is
saying to whom.)

Again, this is something you will have to handle with your own code.

Some commands are built into the game engine, which can handle them more or less by itself.  Other commands
need to be implemented by the programmer.  The built-in commands are the compass directions `NORTH`, `NE`, `EAST`,
`SE`, `SOUTH`, `SW`, `WEST`, `NW`; `UP`, `DOWN` and `BACK`; `LOOK`, `EXAMINE`, `TAKE`, `DROP`, `INVENTORY`;
`SAVE`, `RESTORE` and `RESTART`.  There are also two built-in pseudo-commands `LIVE` and `DIE` which are not
accessible directly by verbs, but display a message from the database and end the turn  (and possibly the game).
Most game actions will end up displaying a message to say that something happened; your code can set `V%` to the
appropriate value for `LIVE` or `DIE`, `M%` to the number of the message, and it will be displayed when the
command is actioned.


# ENTRY POINTS

The various entry points into the machine code game engine are described below.

## init_game

This initialises everything in order to start a new game.

On return, the welcome message has been displayed, all rooms are set to unvisited, all objects are in their initial locations and all game state registers contain 0.

## select_room

This unpacks the database record for the current room to find its light status, the destination rooms in each direction and the starting addresses for its description text.

On return, `L%` is set to the light status, and the exit destinations and the starting addresses in memory of the "long" and "short" descriptions are populated.  (If only one description is present, its starting address will be used for both.)  At this stage, the exits have not yet been displayed; so we can modify their destinations, if applicable.  For example, in a study, we might check the game state to see if a bookcase has been moved; and if so, open an exit leading to a secret passage.

## art_light

This handles an artificial light source that may be carried by the player or placed in a room.  In accordance with tradition, this is object #9, and is considered to be active when game state bit **B9** is set.  This allows for a simple bi-state object to be used.  If a polystate object is used  (e.g. to represent a light source which must be prepared somehow before it can be used; e.g. a flashlight which can exist without batteries, with batteries but switched off, switched on or with spent batteries),  you will need to set **B9** at the same time as its **C** register.  If the light source is permanently active, object #9 can be made stateless  (and object #10 used as a normal object)  but it will still be necessary to set **B9** sometime after calling `init_game`.

On return, the light status `L%` may have been upgraded to "light" in accordance with the game state.  

Depending on the exact details of your game, this logic may not be sufficient; for example, there may be more than one object that can be used as a light source, or there might be several rooms which change from dark to light when a generator is started or a fuse mended.  You can omit the call to it altogether, or supplement it with your own logic to set `L%` when desired. 

## disp_desc

This displays either the room's description or the stock message **DARK**, if required.

If the room is dark, the stock message **DARK** is displayed.  The room's visited status will not be changed, in order for the long description to be displayed the first time a room is visited with a light.

If the room is illuminated, any objects picked up by the player in the dark are transferred to the regular inventory.

If the room has never been visited, or the verb is `LOOK`, the long description is displayed.  It is expected that the available exits will be included in the description text.  The room's status is then set to visited.

If the room has been visited before, the short description is displayed, followed by a list of available exits.  However, if the starting addresses of the long and short descriptions are the same, the list of exits is suppressed.

## disp_exits

This lists the available exits.  You probably will not need to use it in most cases; it is called automatically by `disp_desc` after displaying a short description.

## list_objects

This lists the objects in the room.

## get_cmd

This accepts a command and sets some BASIC variables to indicate what the command was and, if it is a built-in one, whether it will be successful or fail.  However, the game state has _not_ yet been updated to reflect the effect of the command.

It is thus possible for the BASIC program to tamper with a built-in command.  For instance, catching an animal might depend on the player carrying, or not carrying, a particular object.  

This is also the stage at which the bulk of the puzzle logic is likely to occur:  any command that just requires a message to be printed to action it can simply be changed to `LIVE`  (or perhaps `DIE`)  and the appropriate message selected.  Or you can set `V%=0` if you have already called `PROCm` to print the message.

This accepts a command from the user and parses it; setting BASIC variables
`V%`, `M%` and `N%` to numbers corresponding to the first word (verb),
second word (modifier) and last word (noun) respectively.  Execution then
falls through automatically to the following routine.

## test_cmd

This tests the feasibility of a built-in command; for example, `DROP` will
fail if the player specifies an object they are not carrying.    

On return, the error status `E%` will be set if a built-in command is
recognised but not possible for some reason.

The above routine falls through to this code.

You probably will only ever need to call this explicitly if you are
doing something interesting with modifiers.  

## action_cmd

This actually performs the action according to a built-in command, or displays an error message if the command is not successful.


.........!.........!.........!.........!.........!.........!.........!.........!


```
 the locations in memory of the "carried" and "in room" descriptions and the `EXAMINE` message are populated.
```