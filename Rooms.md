# Rooms

Locations in AdveBuilder are always referred to as "rooms" even if they are outdoors, or part of a larger room.

Every room has the following attributes:
+ An ID number:  the player always begins in room #1
+ A light status:  the room may be illuminated, or in darkness requiring the player to carry their own light source.
+ A description.
+ Exits connecting it to other rooms.

## Packed Room Records

A packed record in AdveBuilder's own format is generated from the SQLite3 data.

Attribute      | Bits
---------------|------
Light Status   | 1
Destination N  | 1-10
Destination NE | 1-10
Destination E  | 1-10
Destination SE | 1-10
Destination S  | 1-10
Destination SW | 1-10
Destination W  | 1-10
Destination NW | 1-10
Destination U  | 1-10
Destination D  | 1-10


The packing scheme ensures that each exit takes the minimum possible amount of space.  By far the most common case is for there to be no connection, which is indicated by a single bit 0  (no further information is required).  Where rooms do have exits to other rooms, it is most likely that these will lead to rooms with ID numbers close to the starting room; so a "near" exit is indicated by 10, followed by a signed 4-bit difference  (in the range -8 to +7)  from the starting room's ID.  Other, "far" exits are indicated by 11, followed by an 8-bit destination.

Type      | Bits
----------|-------------------------------------------------
No exit   | 0
Near Exit | 10 + 4 bit signed difference from current room
Far exit  | 11 + 8-bit signed absolute destination

If all ten exits are connected to far-away rooms, then this will require 1 + 10 * (2 + 8) = 101 bits = 13 bytes, which is more than the 11 bytes that would have been required to store the same data uncompressed; on the other hand, a corridor section with just two near exits and eight no-exits requires only 1 + 2 * (2 + 4) + 8 * 1 = 21 bits = 3 bytes, which is a considerable saving against the 11 bytes of uncompressed data.

The following table shows the number of bits used by various combinations of near and far exits:

Exits: |  0 near |  1 near |  2 near |  3 near |  4 near |  5 near |  6 near |  7 near |  8 near |  9 near | 10 near 
-------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------
 0 far |    11+5 |    16+0 |    21+3 |    26+6 |    31+1 |    36+4 |    41+7 |    46+2 |    51+5 |    56+0 |    61+3 
 1 far |    20+4 |    25+7 |    30+2 |    35+5 |    40+0 |    45+3 |    50+6 |    55+1 |    60+4 |    65+7 |         
 2 far |    29+3 |    34+6 |    39+1 |    44+4 |    49+7 |    54+2 |    59+5 |    64+0 |    69+3 |         |         
 3 far |    38+2 |    43+5 |    48+0 |    53+3 |    58+6 |    63+1 |    68+4 |    73+7 |         |         |         
 4 far |    47+1 |    52+4 |    57+7 |    62+2 |    67+5 |    72+0 |    77+3 |         |         |         |         
 5 far |    56+0 |    61+3 |    66+6 |    71+1 |    76+4 |    81+7 |         |         |         |         |         
 6 far |    65+7 |    70+2 |    75+5 |    80+0 |    85+3 |         |         |         |         |         |         
 7 far |    74+6 |    79+1 |    84+4 |    89+7 |         |         |         |         |         |         |         
 8 far |    83+5 |    88+0 |    93+3 |         |         |         |         |         |         |         |         
 9 far |    92+4 |    97+7 |         |         |         |         |         |         |         |         |         
10 far |   101+3 |         |         |         |         |         |         |         |         |         |         


The description data begins on the next byte boundary after the exits, and end with the encoded representation of a CR.

Each room also requires a 2-byte pointer to its record.  Since the first bit is always the light status, this can be read directly without unpacking anything by reading just the first byte of the record, and using `BMI` or `BPL` to jump to code for "lit" or "unlit" respectively.


