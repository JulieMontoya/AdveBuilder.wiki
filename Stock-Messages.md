# Stock Messages

**Stock messages** are messages for standard situations which will occur in any game, such as "I don't understand!", "It's too dark to see anything!", "Nothing happens." or the dreaded "Game over!".

Message no. | Tag        | Message                              | Displayed when
------------|------------|--------------------------------------|------------------------------------
0           | WELCOME    | Welcome to another AdveBuilder game! | Start of new game
1           | NONSENSE   | I can't understand you.              | Command not recognised
2           | CANT_DO    | You can't do that!                   | Verb not applicable to object
3           | NO_EXIT    | You can't go in that direction!      | Unavailable exit selected
4           | DARK       | It's too dark to see anything.       | Room description
5           | PRE_INV    | You are carrying:                    | `INVENTORY` command
6           | INV_NONE   | Nothing                              | `INVENTORY` command
7           | NOT_HERE   | You see no such thing!               | Object neither carried nor in room
8           | NO_CARRY   | You have no such thing!              | Object not carried
9           | EXAM_0SPEC | You see nothing out of the ordinary. | `EXAMINE` command
10          | GAME_OVER  | Game over!                           | End of game
11          | NO_HAPPEN  | Nothing special happens.             | Command response
12          | FOUND      | There is something in there!         | `SEARCH` command
13          | WITH_WHAT  | You have nothing suitable.           | Command error
14          | STEALING   | That would be stealing!              | Attempt to leave room with certain objects

They were originally to be named system messages, but I think the new name is more accurate.

Stock messages are **mostly** game-independent, with some small exceptions.  Stock message 0 is always displayed at the beginning of a new game and so will contain game-specific text.  Additional, higher-numbered stock messages may be added for responses to game-specific commands.

## When to use messages and when to use stock_messages

As a general rule, stock messages are displayed as error responses to commands by setting `E%`.  If a particular command invocation requires a particular error to be reported that does not match any stock message, consider adding it as a stock message.  If you are going to refer to it in any assembly code, give it a meaningful tag; its ID number will be available in `SM_YOUR_TAG`.  For example, if you have added a stock message **There is nowhere to insert that!** with the tag `CANT_INSERT` then you can use something like this in your code:

```
    LDA #SM_CANT_INSERT
    STA bas_var_E
    RTS
```

If a message is displayed normally in the course of executing an action successfully, it probably should be a normal message; and certainly so if it is only displayed in one situation.  The cheap way to use a game message as a command response is to use the `LIVE` pseudo-command by setting `V%` and `M%` appropriately.

## Tags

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
