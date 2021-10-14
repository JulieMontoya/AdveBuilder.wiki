The Game Data File is generated from the contents of the SQLite database by the included Perl scripts.

It is mostly self-contained, though some locations must match addresses hard-coded into the game engine.  These are the Huffman tree itself, which must appear at the beginning of the last page of the game data file; and the addresses of various tables used by the game engine, which must appear at certain fixed locations at the end of the file.

It is possible to edit the BeebAsm source produced by the scripts to move some data manually into the gap between the end of the Huffman tree and the beginning of the meta-table of tables, if the overhang into the penultimate page is smaller than this gap.

## The Final Page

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

## The Verb List

The verb list contains a series of records for the verbs used by the parser; with the characters in order, preceded by the verb's ID number  (synonyms have the same ID number)  OR &80.  The list is terminated by &00.

To access the verb list, we set Y=&F4 and call the following code:

```
.init_list_ptr
    LDA tree,Y
    STA list_ptr
    LDA tree+1,Y
    STA list_ptr+1
    RTS
```

This copies 2 bytes from `tree+&F4` and `tree+&F5` to the zero page locations `list_ptr` and `list_ptr+1`.  We can then search linearly through the list using `LDA (list_ptr),Y`, updating `[list_ptr]` after each word so Y=0 on the first letter.  

## The Noun List

The noun list contains a series of records for the nouns and modifier-words used by the parser; with the characters in order, preceded by the noun's ID number  (which probably, but not necessarily, corresponds with an object in the game)  OR &80.  The list is terminated by &00.

To access the verb list, we set Y=&F6 and call `init_list_ptr`, then use `LDA (list_ptr),Y` as above  (the code is actually the same, we just initialise it differently).

## The Message Tables

The game message table and stock message table are tables of two-byte addresses of each compressed message.  A common routine selects the base address of a table using a hard-coded high byte and the Y register for the low byte; then A selects a record within that table.  First, the contents of the accumulator -- giving the wanted message number -- are stored in a temporary location and `list_ptr` is initialised as above.  Then, the number of the wanted record is retrieved, doubled and placed in Y.  If the carry flag is set from the `ASL`, we need to increase the value in `list_ptr+1` to account for tables with more than 128 entries; entries #128-255 will be in the second page of the list.  Now `(list_ptr),Y` will be the low byte of the address of the selected record, which we copy to the stream pointer.  (Or anywhere in zero page except `list_ptr`.  This little bit of future-proofing is fairly cheap, X isn't doing much else here anyway.  If I had not done this, I would be sure to think of a need for it).  

```
.init_strm_ptr
    LDX #stream_ptr
.init_ptr
    STA tempY
    JSR init_list_ptr
    LDY #0
    LDA tempY
    ASL A               \  here C=1 if A was >= 128
    TAY                 \  now Y is 2 * what A used to be MOD 256
    BCC _ip1            \  see if or not we need to .....
    INC list_ptr+1      \    ..... add 256 to list_ptr
._ip1    
    LDA (list_ptr),Y
    STA 0,X
    INY
    LDA (list_ptr),Y
    STA 1,X
    RTS                 \  with Z=0
```

## The Rooms Table

This is a table of two-byte addresses of the packed record (light status, exits and description) for each room.

There is no room 0.  Position 0 in the rooms table is not presently used and holds a copy of the address of the record for room 1.  _It could be repurposed for the starting address of a table if `SEARCH` is made a built-in command._

## The Objects Table

This is a table of two-byte addresses of the packed record  (carryability, statefulness, carried and in-room descriptions and examine message)  for each object.

There is no object 0.  Position 0 in the objects table instead points to a list of the initial locations of each object.  The first item in the list is its length, which is equal to the count of objects + 1.  (It's more useful to store one more than the last wanted position in a list when counting upwards, because you usually want to test the value in the index register after you have increased it but before you have done anything with the data it points to).

## Initial Locations

The List of Initial Locations begins with one byte giving the length of the list plus 1; then the location of object #1 at the beginning of a new game, the location of object #2, the location of object #3, and so forth.  Placing the count+1 first in the list ensures that it will be correctly set during the first pass through the loop, ready to test the loop counter against at the bottom of the loop; we use one more than the length to account for already having increased Y after copying the last value.

Objects that are not in play  (because they have yet to be discovered or only exist as surrogates for stateful objects)  should be given a starting location that is impossible to reach by normal gameplay.  Note that location 0 = carried, and location 255 = picked up in dark and not yet identified.

## The Huffman Tree

The Huffman tree begins on a page boundary, and consists of a series of 2-byte records for each node.  The first byte represents the left child, and the second byte the right child.  If the respective child is a branch node, then the record contains its offset in the table, which will be even.  If the child is a leaf node, then the record contains its payload multiplied by 2 **OR** &01, to force it to be odd.  We happen to know where there is an &01 byte in memory, so we can use a `BIT` instruction to perform a logical **AND** without affecting the accumulator, only the Z flag.

We descend the tree by reading a bit from the stream and moving to the left child node if it is 0, or the right child node if it is 1.  If the node is a leaf node, we have its payload already and can exit.  If the node is a branch node, we need to read another bit and descend another level.

An excerpt from the tree used in _Birthday Adventure_ follows.

```
.tree
    EQUB &02:EQUB &04  \  #0   LEFT #1   RIGHT #2  
    EQUB &06:EQUB &08  \  #1   LEFT #3   RIGHT #4  
    EQUB &0A:EQUB &0C  \  #2   LEFT #5   RIGHT #6  
    EQUB &41:EQUB &0E  \  #3   LEFT &20  RIGHT #7  
    EQUB &10:EQUB &12  \  #4   LEFT #8   RIGHT #9  
    EQUB &14:EQUB &16  \  #5   LEFT #10  RIGHT #11 
    EQUB &18:EQUB &CB  \  #6   LEFT #12  RIGHT e   
```
Bit stream: 0 0 0

We start at the root of the tree with offset 0, read a bit, it is a 0 so we go left to  (node 1 at)  offset 2.  The next bit is 0 so we go left again to  (node 3 at)  offset 6.  The next bit is another 0, so we look left and find bit 0 is set; this means we have reached a leaf node, with the payload &20.


```
.tree
    EQUB &02:EQUB &04  \  #0   LEFT #1   RIGHT #2  
    EQUB &06:EQUB &08  \  #1   LEFT #3   RIGHT #4  
    EQUB &0A:EQUB &0C  \  #2   LEFT #5   RIGHT #6  
    EQUB &41:EQUB &0E  \  #3   LEFT &20  RIGHT #7  
    EQUB &10:EQUB &12  \  #4   LEFT #8   RIGHT #9  
    EQUB &14:EQUB &16  \  #5   LEFT #10  RIGHT #11 
    EQUB &18:EQUB &CB  \  #6   LEFT #12  RIGHT e   
    EQUB &1A:EQUB &1C  \  #7   LEFT #13  RIGHT #14 
    EQUB &DF:EQUB &1E  \  #8   LEFT o    RIGHT #15 
    EQUB &20:EQUB &C3  \  #9   LEFT #16  RIGHT a   
    EQUB &E9:EQUB &22  \  #10  LEFT t    RIGHT #17 
    EQUB &24:EQUB &D3  \  #11  LEFT #18  RIGHT i   
    EQUB &E5:EQUB &DD  \  #12  LEFT r    RIGHT n   
    EQUB &E7:EQUB &26  \  #13  LEFT s    RIGHT #19 
    EQUB &D1:EQUB &28  \  #14  LEFT h    RIGHT #20 
    EQUB &2A:EQUB &EB  \  #15  LEFT #21  RIGHT u   
    EQUB &D9:EQUB &2C  \  #16  LEFT l    RIGHT #22 
    EQUB &2E:EQUB &C9  \  #17  LEFT #23  RIGHT d   
    EQUB &30:EQUB &32  \  #18  LEFT #24  RIGHT #25 
    EQUB &34:EQUB &C7  \  #19  LEFT #26  RIGHT c   
    EQUB &5D:EQUB &CF  \  #20  LEFT .    RIGHT g   
    EQUB &36:EQUB &DB  \  #21  LEFT #27  RIGHT m   
    EQUB &CD:EQUB &38  \  #22  LEFT f    RIGHT #28 
    EQUB &1B:EQUB &C5  \  #23  LEFT &0D  RIGHT b   
    EQUB &3A:EQUB &F3  \  #24  LEFT #29  RIGHT y   
    EQUB &E1:EQUB &3C  \  #25  LEFT p    RIGHT #30 
    EQUB &EF:EQUB &3E  \  #26  LEFT w    RIGHT #31 
    EQUB &D7:EQUB &40  \  #27  LEFT k    RIGHT #32 
    EQUB &42:EQUB &B3  \  #28  LEFT #33  RIGHT Y   
    EQUB &44:EQUB &A9  \  #29  LEFT #34  RIGHT T   
    EQUB &ED:EQUB &59  \  #30  LEFT v    RIGHT ,   
    EQUB &46:EQUB &43  \  #31  LEFT #35  RIGHT !   
    EQUB &4F:EQUB &48  \  #32  LEFT '    RIGHT #36 
    EQUB &4A:EQUB &4C  \  #33  LEFT #37  RIGHT #38 
    EQUB &93:EQUB &01  \  #34  LEFT I    RIGHT &00 
    EQUB &4E:EQUB &50  \  #35  LEFT #39  RIGHT #40 
    EQUB &52:EQUB &54  \  #36  LEFT #41  RIGHT #42 
    EQUB &56:EQUB &58  \  #37  LEFT #43  RIGHT #44 
    EQUB &F1:EQUB &83  \  #38  LEFT x    RIGHT A   
    EQUB &A7:EQUB &5A  \  #39  LEFT S    RIGHT #45 
    EQUB &E3:EQUB &9D  \  #40  LEFT q    RIGHT N   
    EQUB &5B:EQUB &5C  \  #41  LEFT -    RIGHT #46 
    EQUB &5E:EQUB &60  \  #42  LEFT #47  RIGHT #48 
    EQUB &62:EQUB &AF  \  #43  LEFT #49  RIGHT W   
    EQUB &8B:EQUB &75  \  #44  LEFT E    RIGHT :   
    EQUB &8F:EQUB &64  \  #45  LEFT G    RIGHT #50 
    EQUB &66:EQUB &68  \  #46  LEFT #51  RIGHT #52 
    EQUB &D5:EQUB &89  \  #47  LEFT j    RIGHT D   
    EQUB &87:EQUB &85  \  #48  LEFT C    RIGHT B   
    EQUB &53:EQUB &51  \  #49  LEFT )    RIGHT (   
    EQUB &9F:EQUB &97  \  #50  LEFT O    RIGHT K   
    EQUB &77:EQUB &6B  \  #51  LEFT ;    RIGHT 5   
    EQUB &69:EQUB &63  \  #52  LEFT 4    RIGHT 1   
._tree_end
```