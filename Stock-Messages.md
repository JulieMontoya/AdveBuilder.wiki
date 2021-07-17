# Stock Messages

**Stock messages** are messages for standard situations which will occur in any game, such as "I don't understand!", "It's too dark to see anything!", "Nothing happens." or the dreaded "Game over!".

Message no. | Tag        | Message
------------|------------|-------------------------------------
1           | NONSENSE   | I can't understand you.
2           | CANT_DO    | You can't do that!
3           | NO_EXIT    | You can't go in that direction!
4           | DARK       | It's too dark to see anything.
5           | PRE_INV    | You are carrying:
6           | INV_NONE   | Nothing
7           | NOT_HERE   | You see no such thing!
8           | NO_CARRY   | You have no such thing!
9           | EXAM_0SPEC | You see nothing out of the ordinary.
10          | GAME_OVER  | Game over!
11          | NO_HAPPEN  | Nothing special happens.

They were originally to be named system messages, but I think the new name is more accurate.

Tags were a late addition to the database.  It is intended in a future version of the packing script to export the stock message "tags" as variable definitions in the BeebAsm source, so they can be referred to directly.  For example

```
    LDA bas_var_D       \  retrieve next room
    BNE _tc_exitok
._tc_noexit
    LDA #NO_EXIT        \  stock message
```
as opposed to
```
    LDA bas_var_D       \  retrieve next room
    BNE _tc_exitok
._tc_noexit
    LDA #3              \  no exit
```
