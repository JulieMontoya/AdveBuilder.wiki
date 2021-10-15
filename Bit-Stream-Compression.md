# Bit Stream Compression

At the heart of the AdveBuilder engine is an uncompression scheme based on treating memory as a stream of bits that can be accessed sequentially from a given starting address.  This is then used in two different ways.

The important code is as follows:
```
.real_get_one_bit
    LDA (stream_ptr),Y
    LDX stream_bit
    AND bits_LR,X
    PHP \ save the zero flag
    INX
    STX stream_bit
    CPX #8
    BCC _getbit1
    LDX #0
    STX stream_bit
    INC stream_ptr
    BNE _getbit1
    INC stream_ptr+1
._getbit1
    LDX tree_pos \ current position on tree
    PLP \ restore the saved zero flag
    RTS
```
`stream_ptr` is a two-byte variable in zero page which holds the current _byte_ position within the stream pointer.  `stream_bit` is a single byte in zero page which holds the current _bit_ position within the current byte.  We assume on entry that Y=0.  `bits_LR` is a table of values &80, &40, &20, &10, &08, &04, &02, &01, which are `AND`ed in turn with the value at `(stream_ptr),Y`.  We then immediately push the processor status byte to the stack with `PHP`, so as to preserve the Z flag while we adjust the stream bit and maybe deal with wrapping around from 7 to 0, then restore the Z flag with `PLP`.

## Huffman Tree Text Compression

A host-side tool generates a Huffman tree from the text in the game database, optimised for the frequencies of each character:  the more commonly each character occurs, the shorter its code.

### A Simple Example

Suppose we want to generate a tree for the text "good morning".  There are eight unique characters: space, d, g, i, m, n, o and r.  First we begin by assigning each character as the payload of a leaf node, and labelling the node with the number of times it occurs (its frequency).

`#1 space:1` `#2 d:1` `#3 i:1` `#4 m:1` `#5 r:1` `#6 g:2` `#7 n:2` `#8 o:3`

Now we take the two least-frequently occurring nodes and make them the children of a new parent node.  We then keep repeating this process until we have only one orphan node, and that becomes the root of the tree.

`#3 i:1` `#4 m:1` `#5 r:1` `#6 g:2` `#7 n:2` `#9: space or d:2` `#8 o:3` 

`#5 r:1` `#6 g:2` `#7 n:2` `#9: space or d:2` `#10 i or m:2` `#8 o:3`

`#7 n:2` `#9: space or d:2` `#10 i or m:2` `#8 o:3` `#11 r or g:3` 

`#10 i or m:2` `#8 o:3` `#11 r or g:3` `#12 n, space or d:4`

`#11 r or g:3` `#12 n, space or d:4` `#13 i, m or o:5`

`#13 i, m or o:5` `#14 r, g, n, space or d:7`

`#15 r, g, n, space, d,  i, m or o:12`

Now we can represent this as a table;

node # | freq | left | right | parent | payload
-------|------|------|-------|--------|---------
    15 |   12 |   14 |    13 |        |
    14 |    7 |   11 |    12 |     15 |
    13 |    5 |    8 |    10 |     15 |
    12 |    4 |    7 |     9 |     14 |
    11 |    3 |    5 |     6 |     14 |
    10 |    2 |    3 |     4 |     13 |
     9 |    2 |    1 |     2 |     12 |
     8 |    3 |      |       |     13 | o
     7 |    2 |      |       |     12 | n
     6 |    2 |      |       |     11 | g
     5 |    1 |      |       |     11 | r
     4 |    1 |      |       |     10 | m
     3 |    1 |      |       |     10 | i
     2 |    1 |      |       |      9 | d
     1 |    1 |      |       |      9 | space


```
Adding a leaf node: o       3  25.00%
Adding a leaf node: g       2  16.67%
Adding a leaf node: n       2  16.67%
Adding a leaf node: &20     1   8.33%
Adding a leaf node: d       1   8.33%
Adding a leaf node: i       1   8.33%
Adding a leaf node: m       1   8.33%
Adding a leaf node: r       1   8.33%
The least likely orphan is: '&20' (1)
The next least likely   is: 'd' (1)
The tree has 9 nodes of which 8 are leaves and 7 are orphans.
The least likely orphan is: 'i' (1)
The next least likely   is: 'm' (1)
The tree has 10 nodes of which 8 are leaves and 6 are orphans.
The least likely orphan is: 'r' (1)
The next least likely   is: 'g' (2)
The tree has 11 nodes of which 8 are leaves and 5 are orphans.
The least likely orphan is: 'n' (2)
The next least likely   is: 'd|&20' (2)
The tree has 12 nodes of which 8 are leaves and 4 are orphans.
The least likely orphan is: 'm|i' (2)
The next least likely   is: 'o' (3)
The tree has 13 nodes of which 8 are leaves and 3 are orphans.
The least likely orphan is: 'g|r' (3)
The next least likely   is: 'd|&20|n' (4)
The tree has 14 nodes of which 8 are leaves and 2 are orphans.
The least likely orphan is: 'o|m|i' (5)
The next least likely   is: 'd|&20|n|g|r' (7)
The tree has 15 nodes of which 8 are leaves and 1 are orphans.
```

Each character occurring at least once in the whole of the text for the game is represented as the _payload_ of a leaf node,  along with the number of times it occurs  (the node's _frequency_).  We then begin a recursive process of joining the two nodes with the lowest frequencies to a new node, whose frequency becomes the sum of the frequencies of its children, until only one node remains.  This is the root of the tree; and the codes representing the routes down the tree from the root to a leaf node, going left on a 0 and right on a 1, are the shortest possible representations for the original text.

Each node on the uncompression tree is represented by 2 bytes.  The first is _either_ the node number of its left child; _or_ if its left child is a leaf node, its payload * 2 OR &01.  The second is likewise either the node number of its right child, or if its right child is a leaf node, its payload * 2 OR &01.  All branch nodes have even numbers, so an odd number indicates that a valid character code has been reached.  We can recover the character code with an `LSR` operation.

To display a character, we begin by resetting the tree position to node 0.  We then descend down the tree as we read the bit stream; left if the bit read is zero, right if the bit read is one.  As soon as we have a payload, we fall out of the loop.  We then perform an `LSR A` to get the actual character code, and jump to a subroutine which displays a character.  This is a drop-in replacement for `OSASCI` but performs text wrapping and automatic capitalisation.

```
.real_disp_char
    JSR real_reset_tree_pos
    \  now we are at the root of the tree
.dc1
    \  Get a bit from the stream and update current node
    JSR real_descend_tree
    \  A still contains position on tree
    BIT bits_LR+7   \ check lowest bit
    BEQ dc1         \ keep going until it's set
    LSR A
    \ JMP osasci
    JMP real_maybe_auto_cap

.real_descend_tree
    JSR real_get_one_bit
    BEQ _desc_left
._desc_right
    LDA tree+1,X \ its right child
    STA tree_pos
    RTS
._desc_left
    LDA tree,X   \ its left child
    STA tree_pos
._rts
    RTS
```
Amazingly, all this complex bit manipulation does not slow down the BBC Micro's 2MHz 6502 processor too much.  The speed of text display is not uncomfortably slow.

The game engine expects the Huffman tree to begin exactly 256 bytes before the game engine code.

## Variable Bit Length Records

Room and object records are bit-packed in a way that minimises space usage.  Each record is a stream of bits, beginning on a byte boundary.  There is also a table of addresses of records, allowing each one to be accessed directly.

## Room Records

The first bit of a room record is its light status; 1 for a lit room, or 0 for a dark room.  If we ever need to determine the light status of a room other than the current room, we can simply read the first byte of the room's record, and use either `BMI` or `BPL` to jump to code for "lit" or "unlit" respectively.

Next come the exits.  There are ten possible directions  (eight compass directions plus UP and DOWN)  but in practice most of them will not be available from any given room; so we can represent "no exit" with a single bit 0.  Again in practice most exits will lead to a room whose ID number is close to that of the current room, and can thus be indicated by a special, short representation indicating the difference between the current and destination rooms.  Only in a few cases will it become necessary to specify an absolute destination.

The exits are specified, clockwise from North then Up and Down, as follows:

Type      | Bits
----------|-------------------------------------------------
No exit   | 0
Near Exit | 10 + 4 bit signed difference from current room
Far exit  | 11 + 8-bit signed absolute destination

The following table shows the number of bits used by various combinations of near and far exits, including light status:

Exits: | 0 near| 1 near| 2 near| 3 near| 4 near| 5 near| 6 near| 7 near| 8 near| 9 near|10 near 
-------|------:|------:|------:|------:|------:|------:|------:|------:|------:|------:|------:
 0 far |    11 |    16 |    21 |    26 |    31 |    36 |    41 |    46 |    51 |    56 |    61 
 1 far |    20 |    25 |    30 |    35 |    40 |    45 |    50 |    55 |    60 |    65 |         
 2 far |    29 |    34 |    39 |    44 |    49 |    54 |    59 |    64 |    69 |       |         
 3 far |    38 |    43 |    48 |    53 |    58 |    63 |    68 |    73 |       |       |         
 4 far |    47 |    52 |    57 |    62 |    67 |    72 |    77 |       |       |       |         
 5 far |    56 |    61 |    66 |    71 |    76 |    81 |       |       |       |       |         
 6 far |    65 |    70 |    75 |    80 |    85 |       |       |       |       |       |         
 7 far |    74 |    79 |    84 |    89 |       |       |       |       |       |       |         
 8 far |    83 |    88 |    93 |       |       |       |       |       |       |       |         
 9 far |    92 |    97 |       |       |       |       |       |       |       |       |         
10 far |   101 |       |       |       |       |       |       |       |       |       |         

A dead-end room with only one exit available and that to a room whose ID id within -8..+7 of the current room needs only two bytes to indicate its light status and single exit; a corridor section with two exits needs 3 or 4 bytes.

There is also a compressed description for the room, beginning on the next byte boundary.

## Object Records

The first bit of an object's record indicates its carry status:  1 = carryable, 0 = not carryable.  This can be checked for any object other than the current one by reading the first byte of its record, and testing the `N` flag with `BPL` or `BMI`.

This is followed by the object's statefulness:

Type      | Bits
----------|-------------------------------------
Stateless | 0
Bi-state  | 10
Polystate | 11 + 6 bit state register **C0-63**

Bi-state objects are always controlled by their corresponding numbered game state bit **Bo**; if this is set to 1, then the description and `EXAMINE` data from the _next_ numbered object will be substituted.  Polystate objects have a controlling status byte **Cn** which, if non-zero, gives the object number to be substituted.  Substituting a polystate object with its own ID number allows it to keep its normal appearance while being different as far as the game logic is concerned.

After the statefulness is the object's `EXAMINE` information:

Type             | Bits
-----------------|--------------------------------------------
Nothing special  | 0
Literal text     | 10 + 8 bit offset from in-room description
Numbered message | 11 + 6 bit message number

At the next byte boundary is the length in bytes of the carried description; then the compressed description of the object when carried; then on the next byte boundary, the compressed description of the object in the room; and finally, maybe the compressed text to be displayed when the object is `EXAMINE`d.

## The Last Page of the Game Data File

The game engine includes some hard-coded addresses, and so expects the last page of a game data file to consist of the following:

Offset | Length | Meaning
-------|--------|--------------------------------------------
&00    |    2*? | Root of Huffman tree
.....  | .....  | .....
&F4    |      2 | Address of verb list `verb_list`
&F6    |      2 | Address of noun list `noun_list`
&F8    |      2 | Address of game message table `msg_table`
&FA    |      2 | Address of stock message table `smsg_table`
&FC    |      2 | Address of rooms table `room_table`
&FE    |      2 | Address of objects table `obj_table`

### The Verb List

The verb list contains a series of records for the verbs used by the parser; with the characters in order, preceded by the verb's ID number  (synonyms have the same ID number)  OR &80.  The list is terminated by &00.

### The Noun List

The noun list contains a series of records for the nouns and modifier-words used by the parser; with the characters in order, preceded by the noun's ID number  (which probably, but not necessarily, corresponds with an object in the game)  OR &80.  The list is terminated by &00.

### The Message Tables

The game message table and stock message table are tables of two-byte addresses of each compressed message.  A common routine selects the base address of a table using a hard-coded high byte and the Y register for the low byte; then A selects a record within that table.  If bit 7 of A is set, the `ASL A` to double it will set the C flag.  We can then `ADC #0` to the high byte of the address, and this takes care of tables with up to 256 entries.

### The Rooms Table

This is a table of two-byte addresses of the packed record (light status, exits and description) for each room.

There is no room 0.  Position 0 in the rooms table is not presently used and holds a copy of the address of the record for room 1.  _It could be repurposed for the starting address of a table if `SEARCH` is made a built-in command._

### The Objects Table

This is a table of two-byte addresses of the packed record  (carryability, statefulness, carried and in-room descriptions and examine message)  for each object.

There is no object 0.  Position 0 in the objects table instead points to a list of the initial locations of each object.  The first item in the list is its length, which is equal to the count of objects + 1.  (It's more useful to store one more than the last wanted position in a list when counting upwards, because you usually want to test the value in the index register after you have increased it but before you have done anything with the data it points to).

