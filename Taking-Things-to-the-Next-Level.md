# Taking Things to the Next Level

Thoughts for extending AdveBuilder:

## Beyond BASIC

Although this documentation has been written assuming the AdveBuilder engine will be called from a pure BASIC wrapper program, there is no reason in principle why it should not be called from a wrapper written in assembly language, if you are capable of implementing the puzzle logic this way.

Even if you do not end up implementing the complete game in assembler, it is certainly possible to add functionality for game-specific situations.  For instance, if you have a lot of objects which need an adjective to specify them correctly, you might want to use some sort of translation table to take an adjective specified in `bas_var_M` and a noun specified in `bas_var_N`, and set `bas_var_N` to the object ID matching the adjective-noun combination, and maybe deal with naked nouns (e.g. GET TRIANGLE should pick up the first triangle seen regardless of its colour) and maybe naked adjectives (e.g. DROP BLUE could drop the first blue shape the player is carrying).

### Packed Tables of Bits

The AdveBuilder engine already uses _packed tables of bits_ for the **Bn** state bits and the visited state of each room; this allows for 8 * N bits to be stored in just N bytes.  If you create a packed table of bits where the first bit is the 128s bit of the first byte, the second bit is the 64s bit of the first byte, the eight bit is the units bit of the first byte, the ninth bit is the 128s bit of the second byte and so forth, you can access it using the following code:

```
    \ A => position in table
    JSR get_bit_offset
    \ now Y => byte offset, X => bit within byte
    LDA bit_table, Y    \  or   LDA (bit_table_ptr), Y
    AND bits_LR, X
    RTS
```

This might be useful for keeping a table of feasibilities of a particular command for each object.  A game with only 29 objects could pack a bit per object into just 4 bytes.  However, for the cases of commands applicable only to a limited number of objects, it might be more efficient to keep a list of objects for which the command is feasible, and check the contents of `bas_var_N`  (corresponding to `N%`)  against this list.

There is a possibility for much more sophisticated command despatch/feasibility logic if everything is being implemented in assembler.  Could possibly use some host-side tool to create actions, targeting BeebAsm directly and bypassing BASIC.  

## Extending the Engine

If you are going to implement commands in assembly language, it might be useful to extend the existing syntax and implement them as built-in commands rather than in separate wrapper code.  It might be desirable to extend one or more of the packed record formats in order to implement additional features, such as whether rooms and/or objects have a picture and if so, its location in memory to pass to a drawing subroutine; or to allow for more than two light levels and specify whether or not an object is visible in dim light.  (Light levels then could be 0: total darkness, 1: very dim -- can see exits but no objects, 2: dim -- can see only some objects and cannot examine or read anything, and 3: normal brightness.  Possible logical nightmare trying to deal with vitiated light spilling from adjoining rooms, especially from any portable light source placed there.)

## Graphics

It should be reasonably easy to add graphics to a game using AdveBuilder, in order to display pictures of rooms when they are described or some objects when they are `EXAMINE`d.  This could be in Teletext MODE 7 on a Model B, or in MODE 129 or MODE 130 on a Master 128 with shadow RAM.  The built-in text wrapping and automatic capitalisation _must_ be turned off while using `PLOT` / `VDU` commands in BASIC, or `OSWRCH` in assembler!

## Sideways Memory

It should be possible to have a shim in main memory which pages in a bank of sideways memory, executes a subroutine from there which will have access to its own bank of sideways memory as well as main memory, then pages the BASIC interpreter back in before the final `RTS`.

This could allow for high resolution graphics on a Model B without shadow RAM.

