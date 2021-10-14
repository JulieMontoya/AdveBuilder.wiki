# The SQLite Database

All messages, text, objects and words used in the game are described by an SQLite database, which is packed by host-side tools into AdveBuilder's own native format.  Everything is then referred to in the BASIC program by its index within the database.

Some of the database contents will be constant from one game to another, as they represent built-in verbs and stock messages.

## The rooms table

The `rooms` table holds the description and light status for each room.

```
CREATE TABLE rooms (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    description TEXT NOT NULL DEFAULT '',
    light INTEGER NOT NULL DEFAULT 1
);
```

The `id` field is the number used to refer to the room.

The text in the `description` field is displayed at the beginning of a turn when the room is first visited, after `LOOK` has been typed or after a previously-saved position `RESTORE`d.  It should contain complete sentences; for example **you are inside a dingy flat over the newsagent's shop. the furniture consists of a few wooden crates and a threadbare mattress. the smell of abject despair pervades the place.** which will be displayed as

```
You are inside a dingy flat over the
newsagent's shop. The furniture consists
of a few wooden crates and a threadbare
mattress. The smell of abject despair
pervades the place.
```

or **You are in a spacious kitchen with all the usual stuff; cupboard, oven and so forth. Doorways lead East to a white room and South to a blue room. There is also a glass panelled door to the West, giving onto a yard.** which is displayed as:

```
You are in a spacious kitchen with all
the usual stuff; cupboard, oven and so
forth. Doorways lead East to a white
room and South to a blue room. There is
also a glass panelled door to the West,
giving onto a yard.
```

The first example makes use of the `disp_exits` entry point in the AdveBuilder game engine to generate a list of available directions automatically from the unpacked room data and display something like

```
Directions:
 West
```

The second example was taken from a game which did not use the `disp_exits` entry point, but instead relied on available directions being included directly within the room descriptions.

Note also that a sentence need not begin with a capital letter, as the text wrapping functionality within the game engine automatically forces to upper case the next letter after a full stop, exclamation mark or question mark.  This allows a  (tiny but possibly valuable)  saving to be made: a lower case letter is likely to occur more frequently, and hence have a shorter bit representation, than its upper case equivalent.

The `light` field should contain `0` if the room is dark, or `1` if the room is illuminated.

## The exits table

The `exits` table indicates which directions are available from each room.

```
CREATE TABLE exits (
    room INTEGER NOT NULL DEFAULT 0,
    direction INTEGER NOT NULL DEFAULT 0,
    dest INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (room,direction)
);
```

The `room` field is the starting room.

The value in the `direction` field corresponds with the numbers of the direction verbs:

1. North
2. Northeast
3. East
4. Southeast
5. South
6. Southwest
7. West
8. Northwest
9. Up
10. Down

The `dest` field is the destination room in the given direction.

The `rooms` and `exits` tables are used together to build the packed rooms table in the game database.  (An unused exit occupies only one bit in the packed record.)  Note that it is entirely possible  (and even intended!)  for the BASIC program to modify the room data after unpacking it and before displaying it; thus allowing for exits to be revealed when objects are moved  (the classic secret passage with an entrance hidden behind a bookcase),  or rooms to be conditionally illuminated depending on some game state register  (perhaps part of a factory is dark until a circuit breaker is reset).  

## The objects table

```
CREATE TABLE objects (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    start_room INTEGER NOT NULL DEFAULT 0,
    can_carry INTEGER NOT NULL DEFAULT 0,
    states INTEGER NOT NULL DEFAULT 0,
    state_byte INTEGER NOT NULL DEFAULT 0,
    desc_carried TEXT NOT NULL DEFAULT '',
    desc_in_room TEXT NOT NULL DEFAULT '',
    exam_msg TEXT NOT NULL DEFAULT ''
);
```

The `id` field is the object's identifier within the game.

The `start_room` field is the room number where the object is placed at the start of the game.

The `can_carry` field is `1` for an object that can be picked up and carried, `0` for an object which stays in place.

The `states` field is `0` for a stateless object, `1` for a bi-state object and `2` for a poly-state object.

The `state_byte` field is only used in the case of a poly-state object, and indicates which **C** register will be used to control its state.  It should be `0` for other types of object.  (Not that this matters much, as it doesn't even get packed into their records.)  A bi-state object is always controlled by its correspondingly-numbered **B** register, and its surrogate (used if **Bo** = 1) is always the immediate next numbered object.

The `desc_carried` field contains the description of the object as it would appear in an `INVENTORY` listing; for instance `a stick of chewing gum`.  It takes the general form of a non-capitalised noun phrase with no closing punctuation.  Besides `INVENTORY` listings  (in which the first character is forced to upper case to make a neat list),  it is also used in the responses generated by the `TAKE` and `DROP` built-in commands, such as `You pick up a stick of chewing gum`.  It will be stored in the game database ending with `BRK` or `CHR$(0)` so as not to force a new line after it is displayed.

The `desc_in_room` field contains the description of the object as it would appear in a room description; for instance `There is a stick of raspberry flavour chewing gum here.`  It takes the general form of a complete sentence describing the object and including  (usually)  a full stop  (or perhaps an exclamation mark to denote treasures!)  The sentence need not begin with a capital letter, as described above.

The `exam_msg` field indicates the response which should be shown when the object is `EXAMINE`d. It may be empty, indicating "nothing special" in which case a stock message **EXAM_0SPEC** is displayed; it may contain an integer, indicating the ID of a message to be displayed; or if it is non-empty and contains any non-numeric character, it is treated as a literal text string and encoded in the object's packed representation.  

An object's compressed record contains its carryable status, statefulness and state control if any and its examinability.  When the record is unpacked, workspace variables are initialised with the addresses of the first byte of its short description  (if it has one),  its long description and its `EXAMINE` message  (either within the object record itself if given as a string, within the messages table if given by number, or the address of the stock message **EXAM_0SPEC** if there is no special message).  Thus the behaviour of the `EXAMINE` built-in command is exactly the same in each case.  After an object has been uncompressed, its state is checked and if necessary, a surrogate object uncompressed over the top of it.

The game engine uses a separate table to hold the initial locations of objects; this is copied over the relevant part of the game state area at the beginning of a new game.

## The messages table

This table holds the in-game messages, which are compressed as a bit stream by the `pack_database` script. 

```
CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    message TEXT NOT NULL DEFAULT ''
);
```

The `id` field holds the ID number by which the message is referred.

The `message` field is the message itself.

## The system_messages table

This is exactly analogous for the stock messages used by the game engine.

```
CREATE TABLE system_messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    message TEXT NOT NULL DEFAULT '',
    tag TEXT NOT NULL DEFAULT ''
);
```

The `tag` field contains a text string which is used as a label to refer to the message in the game engine source code.

## The verbs table

The `verbs` table holds the words that are treated by the AdveBuilder parser as verbs.

```
CREATE TABLE verbs ( seq INTEGER PRIMARY KEY AUTOINCREMENT,
                     verb TEXT NOT NULL DEFAULT '',
                     vn INTEGER NOT NULL DEFAULT 0 );
```

The `seq` field is used to ensure verbs appear in the dictionary in the correct order, to ensure short words are matched in full before longer words for which they could be mistaken for abbreviations; entries are used strictly in ascending order of `seq`.

The `verb` field holds the text of the word, in capitals.

The `vn` field contains the verb number; synonyms have the same verb number.  Certain values of `vn` are used in pre-defined ways by commands  built into the game engine.  These are the eight compass directions, `UP`, `DOWN` and `BACK`; `LOOK`; `EXAMINE`; `TAKE`; `DROP`; `INVENTORY`, `SAVE`, `RESTORE` and `RESTART`.  

If `vn` = 0, this indicates a "noise word" which should be skipped in favour of a real word following.  This allows the player to type `WALK NORTH` and it to be interpreted as `NORTH` without having to create a noun for `NORTH`.  Similarly, `SAY ABRACADABRA` would be parsed as a verb `ABRACADABRA`, and `SAY HERE PUSS` would be parsed as the verb `HERE` and the noun `PUSS`.  This allows for simple "magic words" to be parsed directly; if an exact phrase must be entered verbatim without abbreviations, this can always be checked in BASIC using `$I%` to retrieve the command starting from the last word the parser attempted to match.

The verbs for the built-in commands are as follows:

seq | verb      | vn
----|-----------|-----
1   | NORTH     | 1
2   | EAST      | 3
3   | SOUTH     | 5
4   | WEST      | 7
5   | NE        | 2
6   | NORTHEAST | 2
7   | SE        | 4
8   | SOUTHEAST | 4
9   | SW        | 6
10  | SOUTHWEST | 6
11  | NW        | 8
12  | NORTHWEST | 8
13  | UP        | 9
14  | CLIMB     | 9
15  | DOWN      | 10
16  | DESCEND   | 10
17  | BACK      | 11
18  | LOOK      | 12
19  | EXAMINE   | 13
20  | READ      | 13
21  | TAKE      | 14
22  | GET       | 14
23  | PICKUP    | 14
24  | DROP      | 15
25  | PUTDOWN   | 15
26  | LEAVE     | 15
27  | INVENTORY | 16
28  | CARRYING  | 16
29  | LIST      | 16
30  | SAVE      | 17
31  | RESTORE   | 18
32  | RESTART   | 19
33  | GO        | 0
34  | WALK      | 0
35  | SAY       | 0

For player convenience, words can be abbreviated.  This is allowed for by treating as a match the first word that matched the entirety of the word typed, but considering anything shorter than the typed word to be a mismatch.  So any of `N`, `NO`, `NOR`, `NORT` or `NORTH` will be matched against `NORTH` and treated as verb 1; `NE` will be matched against `NE` and treated as verb 2; and `NORTHE`, `NORTHEA`, `NORTHEAS` or `NORTHEAST` will be matched against `NORTHEAST` and treated as verb 2.  There may be a later entry for `SEARCH`; as long as this has a `seq` value later than 7, `SE` will correctly be interpreted as Southeast / verb #8, but `SEA`, `SEAR` and `SEARC` will all be treated as `SEARCH`.

The verb list or dictionary is represented in the game database as a linearly-searchable series of simple, uncompressed records, each beginning with the verb number + &80, followed by the characters of the verb, in the exact order in which they are to be searched; with a BRK character (&00) after the last verb in the list.  (The dictionary can safely exceed 256 characters, as the search algorithm is such that a pointer is continuously updated after attempting to match each word so the Y register always contains 0 for the first character; therefore the 256-byte limit imposed by the Y register affects only the word being matched.)

It will look something like this in the game data source code:

```
.verb_list
    EQUB &81:EQUS"NORTH"
    EQUB &83:EQUS"EAST"
    EQUB &85:EQUS"SOUTH"
    EQUB &87:EQUS"WEST"
    EQUB &82:EQUS"NE"
\ ... stuff omitted
    BRK
._verb_list_end

```

## The nouns table

Exactly analogously with the `verbs` table, the `nouns` table holds the words that are treated by the AdveBuilder parser as non-verbs; i.e., modifiers and nouns.  Typically  (at least most of)  the noun numbers will align directly with objects in the game; that way, a command such as `TAKE TEAPOT` will return the verb number corresponding to the `TAKE` built-in command, and the noun number corresponding to an object which is described as a teapot.

```
CREATE TABLE nouns ( seq INTEGER PRIMARY KEY AUTOINCREMENT,
                     noun TEXT NOT NULL DEFAULT '',
                     nn INTEGER NOT NULL DEFAULT 0 );
```

The noun list or dictionary is represented unpacked in the game database as a series of records beginning with the noun number + &80, followed by the characters of the noun; with a BRK character (&00) after the last noun in the list.

## The encoding_tree table

This table is initially empty.  It is created by the `make_huffman_tree` script, and used by the `pack_database` script to compress bytes of text into a bit stream.

```
CREATE TABLE encoding_tree (
    ichar INTEGER PRIMARY KEY,
    bits TEXT NOT NULL DEFAULT ''
);
```

The `ichar` field is the ASCII code for the input character.  The `bits` field is a text string of "1" and "0" characters, representing the bit stream which encodes the character.

## The decoding_tree table

This table is initially empty.  It is created by the `make_huffman_tree` script, and used by the `pack_database` script to generate the decoding tree to be used by the AdveBuilder game engine.

```
CREATE TABLE decoding_tree (
    node INTEGER PRIMARY KEY AUTOINCREMENT,
    left_child INTEGER NOT NULL DEFAULT 0,
    left_is_payload INTEGER NOT NULL DEFAULT 0,
    right_child INTEGER NOT NULL DEFAULT 0,
    right_is_payload INTEGER NOT NULL DEFAULT 0
);
```

The `node` field is the node's number.

The `left_child` field contains _either_ the number of the left child node, if it is a branch node; _or_ the ASCII code of the left child's payload, if it is a leaf node.

The `left_is_payload` field contains either 0 or 1, and determines the meaning of the `left_child` field as above.

The `right_child` and `right_is_payload` fields are used likewise for the right child node.

# Scripts

## make_huffman_tree

This script generates the `encoding_tree` and `decoding_tree` tables based on a frequency analysis of all the compressible text (in the `rooms`, `objects`, `messages` and `system_messages` tables).

## pack_database

This script applies the compression scheme described by the `encoding_tree` table to all compressible text, and generates the game database file in the AdveBuilder engine's native format; including the verb and noun dictionaries, the uncompression tree and the table of tables at their expected locations.

## blunderer

This is the beginnings of a experimental script which allows you to create the `rooms` and `exits` tables interactively, by typing directions as though you were playing the game and entering descriptions for the rooms thus created.