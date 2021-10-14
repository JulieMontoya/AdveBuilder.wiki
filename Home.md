AdveBuilder allows you to create text adventures for the BBC Micro, from an SQLite3 database on a Unix-like or Windows host.

# Important Concepts

## The Game Engine

AdveBuilder provides a **game engine**, written in 6502 Assembly language, which performs most of the functions of a text adventure: it handles the business of displaying room descriptions, listing available directions from a room, listing objects in a room, or _not_ doing any of the aforementioned if a room is indicated as being dark.  It can accept and parse a command, and can perform the following by itself: moving from room to room, repeating a description, examining objects, picking up and putting down objects and displaying the player's inventory.  It also provides functions to access the game state, display messages  (which are stored in a compressed form)  with automatic word wrapping so a word is never split across two lines on screen and initialise a new game.  The various stages are cleanly separated, with control returning to BASIC after each one is performed.  It is thus possible to interfere with the normal flow of events and implement complex logic where desired.

The AdveBuilder game engine uses some of the special variables A%-Z%, which have fixed addresses in memory, to pass values to and from BASIC.  (The engine simply uses the addresses corresponding to these variables as its own workspace locations; BASIC will pick up the value stored there when the variable is read, and write a value there when the variable is changed.)

## Commands

Commands entered by the player are assumed to consist of: an intransitive verb  (taking the slight linguistic liberty of treating directions as verbs in their own right, as opposed to "GO" and an adverb giving the direction);  a transitive verb and a noun; or a transitive verb, a modifier  (either a preposition, as in `GET INSIDE BAG` or an adjective, as in `TAKE 13MM SPANNER`)  and a noun.  To account for possible synonyms and variant spellings, each word is translated to a number.  Separate dictionaries are used; one for verbs, some of which are recognised by the game engine itself, and another for nouns and modifiers, probably corresponding with object IDs.  The matching algorithm searches linearly through the dictionaries, reporting a match against the first word at least as long as what was typed but never matching a word shorter than what was typed.  This means any word can be abbreviated to just enough characters to be able to identify it uniquely.  Some care might be required when building the dictionaries, to ensure short words are matched whole before they can be mistaken for abbreviations for longer words beginning with the same letters.

## The BASIC program

The BASIC program needs to load the engine code and game-specific data, then implement a loop similar to the following:

```
REPEAT
    CALL select_room
    CALL art_light
    CALL disp_desc
    CALL disp_exits
    CALL list_objects
    ?show_desc=0
    W%=USR get_cmd
    CALL action_cmd
UNTIL E%=10
```

with appropriate logic being implemented where necessary between stages, the bulk of it between `get_cmd` and `action_cmd` to implement verbs beyond the ones recognised natively by the game engine, and to override the default behaviour of the game engine where necessary.

## Everything is Numbers

+ The command parser converts a typed command to a set of numbers representing the verb, modifier (if given) and noun.  Separate dictionaries are used for verbs and other words.  Certain verb numbers are reserved for built-in commands.
+ Rooms are identified by numbers.
+ Objects are identified by numbers.
+ The location of each object in the game is held in an array of numbers in memory locations where the actual location depends on the object number, and the contents are the room number where the object is.
+ Messages are displayed by passing a number to a subroutine.

Puzzle logic then consists of manipulating and comparing numbers.  BASIC helper functions are provided to access bit values within the game state, and to indicate whether or not an object is **available** (in hand or in the room).

## Rooms

A **room** within the game refers to a specific, visitable location.  It may be outdoors, or it may be part of a much larger actual room; for instance, a long corridor within a game might have several game rooms along its length.  Rooms are linked by **exits**.  The AdveBuilder engine is aware of eight compass directions  (spelt out in full or abbreviated),  UP, DOWN and BACK.

The player's current room is passed to BASIC through the variable `R%`.

## Object Locations

Every object within the game has a location.  Two locations have special meaning as follows:
+ Location 0 indicates that an object is being carried by the player.
+ Location 255 indicates that an object has been picked up by the player in darkness, and is unidentified.

Other locations simply indicate rooms within the game.  An object may be "destroyed" by moving it to some location not corresponding to a real room that can be visited; room 254 was used in _Birthday Adventure_.

After a room's description has been displayed, the objects present in that room should be listed.

## Light and Dark

Rooms may be illuminated, or they may be dark.  If the player is carrying an activated light source, or it is present in the room with the player, the room will be treated as though it were lit.  Otherwise, no description will be displayed besides a generic "It is dark" message.  Objects may be picked up in the dark using `TAKE` without a noun, but will not be identified except as "something picked up in the dark" until the player moves into the light.

Canonically, object #9 is used as the light source in a game, and game state bit **B9** is used to indicate that it is activated. 

## Game State

The **game state** is the collective name for a set of memory locations used to indicate the location of each object and also to indicate whether various important events have happened.  The **state registers** are either single bits, or whole bytes.  The bit registers are accessible to BASIC via a function `FNb(bit%)` which reads a game state bit, and procedures `PROCsb(bit%)` and `PROCcb(bit%)` which respectively set and clear a game state bit,  They may be referred to for short in the AdveBuilder documentation as **B0** - **B255**, but note that these will not be recognised by BeebAsm or BASIC.  The byte registers, and the locations of objects, are accessible to BASIC using the ? operator.  A byte register is read or written as `gsc?reg%`, gsc standing for "game state character" -- _character_ being chosen in preference to _byte_ for not beginning with the same letter as _bit_.  An object's location is read or written as `loc?obj%`.  Note that objects are numbered starting from 1.  loc?0 is special, and contains the total number of objects in the game plus one  (literally, the smallest number that is larger than any object number used in the game).  Byte registers may be referred to for short as **C0** - **C63**, and locations may be referred to for short as **L1**, **L2**, **L3** and so forth up to the number of objects in the game.

## Text Compression

All text in the game is compressed using Huffman encoding.  This is as efficient as possible when the probabilities of occurrences of characters exactly follow a binary-weighted distribution, and becomes less so the greater the divergence from such an ideal distribution.

The use of bit-oriented text compression makes it very easy to repurpose essentially the same code to `ROL` bits into a byte one at a time, rather than descending down branches of a tree.  This in turn allows for variable-length bit-packed records; for instance, within the rooms data, only one bit is required to indicate a no-exit, six bits for an exit to a room with an ID within ±7 of the current room (which is most likely to be the case) and ten bits for an exit to any other room.  
