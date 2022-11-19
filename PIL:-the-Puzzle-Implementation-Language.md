# OVERVIEW

PIL is a simple programming language, designed especially for implementing the logic for puzzles in an AdveBuilder-type game and in a manner that should be understandable to someone already familiar with BBC BASIC.  A PIL program is compiled to produce a BeebAsm source code file which can be linked with the AdveBuilder game engine and the associated game database, and `CALL`ed from the BASIC program.

## VARIABLES

Variables in PIL are either numeric or Boolean.  Numeric variables correspond directly to game state bytes  (accessed in BASIC as `gsc?Z%`)  and other game engine variables such as the exits, light status and  (indirectly)  the locations of objects.  Boolean variables are game state bits.  Stateful objects are directly affected by changes to their controlling state registers  (bits for bi-state objects, characters for polystate objects).

## IF STATEMENTS

An `IF` statement can span multiple lines  (_this is an improvement over BASIC_)  and include one or more `ELIF` (ELSE-IF)-`THEN` blocks.  The general format is:
```
IF test1 THEN
    statements
ELIF test2 THEN
    other statements
ELIF test3 THEN
    some different statements
ELSE
    backup plan
FI
```
Each successive `test` is tried in order.  If a test is satisfied, then the `statements` after its corresponding `THEN` are executed.  Otherwise, the next test is tried, and so forth.  If no test is satisfied, then the statements after `ELSE` are executed.  In any case, execution proceeds after `FI`.

The `test`s are Boolean expressions using `AND` and `OR`.  Terms may be state bits or relations (IS or IS, ISNT or NE, LT, GE ...).

There is no need to have any `ELIF`s, nor an `ELSE`. `THEN` is always required after `IF` or `ELIF`, but it is possible to have something like
`IF test THEN ELSE statements FI`
to do something only if a given condition is false.

`IF` statements may be nested.  This makes it easy to perform complex tests.  As an example, here is the complete logic for the `MEND` verb in _Bobajob Street_:

```
IF VERB IS VB_mend THEN
    IF NOUN IS OB_pipe THEN
        IF AVAIL OB_pipe THEN
            IF pipe_unmended THEN
                IF AVAIL OB_gum AND gum_chewed THEN
                    IF AVAIL OB_plaster THEN
                        SET pipe_mended
                        DESTROY OB_gum
                        DESTROY OB_plaster
                        LIVE 17
                    ELSE
                        LIVE 16
                    FI
                ELIF AVAIL OB_plaster THEN
                    LIVE 15
                ELSE
                    LIVE 14
                FI
            ELSE
                SAY "It's already mended!"
                ERROR := 0
            FI
        ELSE
            ERROR := 2
        FI
    ELSE
        ERROR := 7
    FI
FI
```
Note there is no penalty incurred by using `IF pipe_unmended THEN`, as the test for a state bit being unset takes the same number of cycles as the test for it being unset; the compiler is smart enough to avoid performing an explicit inversion, instead using the appropriate conditional branch for the actual test being performed.  Thanks to a sprinkling of syntactic sugar, the compiler even effectively automatically creates the symbol `pipe_unmended` based on the existence of a symbol `pipe_mended`: it knows there is no such symbol but this one contains the letters `un`, so it strips out the `un`, looks for a symbol `pipe_mended` referring to a game state bit, and tests instead for that being clear.

## BOOLEAN EXPRESSIONS

### RELATIONS

The following double-ended numeric relations are supported: Equality (`IS` or `EQ`), Inequality (`ISNT` or `NE`), Greater than or Equal to (`GE`), Less Than (`LT`), Less than or Equal to (`LE`), Greater Than (`GT`) and is a Multiple Of (`MULTOF`).

The following single-ended numeric relations are supported: Zero (`ZERO`), Not Zero (`NZ`), Negative (`NEG`), Positive Or Zero (`POZ` -- note the spelling; it's intentional, to avoid you being caught out if it were spelt POS.  If you need to check something is positive and not-zero, use `var GE 1` in preference to `var GT 0`).

The following functions return a Boolean value based on a supplied numeric value:

`CARRYING num_expr` -- TRUE if the object is carried and identified.

`NOCARRY num_expr` -- TRUE if the object is not carried, or was picked up in the dark and so unidentified.

`AVAIL num_expr` -- TRUE if the object is carried or present in the room.

### PROCESSOR FLAGS

You can test the status of the processor carry and overflow flags with `CFLAG` / `NCFLAG` and `VFLAG` / `NVFLAG`, but these are subject to change and must be tested before any operation is performed which may change them.  Typically these flags would be used to return information from a `PROC`edure.

Due to the 6502's internal architecture, _setting_ VFLAG is more expensive  (3 bytes, 4 cycles)  than clearing it  (1 byte, 2 cycles).

## ASSIGNMENT STATEMENTS

Assignment statements are of the form
```
variable := expression
```

Most variables are actually game state bytes, but you can also write to the destination rooms in each direction using the special variables `NORTH`, `NE`, `EAST`, `SE`, `SOUTH`, `SW`, `WEST`, `NW`, `UP`, `DOWN` and `BACK`; the light status `LIGHT` (L% in BASIC); the error state `ERROR` (`E%` in BASIC), VERB, NOUN, MODR and MESSAGE (both the last two being aliases for the readable and writable properties of `M%`).

If you need to change the exits from a room  (for example, making an exit unavailable if a state bit is clear representing a door closed or an obstacle that needs to be moved)  or its light status  (the game engine can handle one object acting as a light source, but perhaps the game lasts long enough for outdoor locations to become dark when the Sun sets, or you have other ways of affecting a room's light status dependent on game state registers),  you will need to call your routine before the room's description is displayed.  (Unless you _want_ the exit to be mentioned in the description, but the player to bounce off some invisible obstacle if they attempt it; in which case, you can check `ROOM` and `VERB` appropriately and set `ERROR` to `SM_NO_EXIT` or a newly-created stock message of your own between `get_cmd` and `action_cmd`.)

## NUMERIC EXPRESSIONS

Numeric expressions are evaluated in 8-bit unsigned arithmetic.  If a value becomes negative, it will get 256 added to it; if a value exceeds 255, it will get 256 subtracted from it.  It is possible to use addition (+), subtraction (-), multiplication (*), division (/) and modulus (%).  `*`, `/` and `%` have a higher priority than `+` and `-`, but this can be overridden using brackets.  Expressions written in their natural order such as `A * B + C` are more compact than breaking order with something like `C + B * A`, as the compiler doesn't have to interrupt an addition in progress to calculate a product.  You can always use BASIC if you need anything more sophisticated.

## NUMERIC FUNCTIONS

Functions take a single argument and return a single value.

### LOCOF num_expr

Evaluates `num_expr` and returns the location of that numbered object.

## SPECIAL VARIABLES

+ `_` - the current contents of the accumulator
+ `ROOM` - the current room number
+ `NORTH` - the destination going North, or 0 if North is unavailable
+ `NE` - the destination going Northeast
+ `EAST` - the destination going East
+ `SE` - the destination going Southeast
+ `SOUTH` - the destination going South
+ `SW` - the destination going Southwest
+ `WEST` - the destination going West
+ `BACK` - the previous room
+ `LIGHT` - the light status of the current room
+ `VERB` - the verb number
+ `NOUN` - the noun number
+ `MODR` - the modifier number (the same as NOUN for 2 word commands)
+ `ERROR` - the error state. 0 is OK, 10 is Game Over.

### THE EXTRA-SPECIAL VARIABLE `_`

This literally means "the present contents of the accumulator" and sometimes has special meanings as follows:

Immediately on entry from BASIC, `_` will contain the lowest 8 bits of the BASIC variable `A%`.

In a `FOR .. NEXT` or `FOREACH .. NEXT` loop, `_` is deliberately initialised with a new value each time around the loop.  (It is liable to get lost straight away unless you assign it to a variable).

In a `PROC`edure or function definition which takes a parameter, `_` contains the supplied parameter (if any) on entry.

In an `ELIF` clause within a series of successive comparisons, `_` will contain the left hand side of the last comparison performed, possibly from the `IF` itself.  (Note: there is some trickery around `GT` and `LE` operations which will cause `_` to contain the _right_ side of these comparisons!)

If an `IF`/`ELIF` test succeeds, `_` will contain the left side of the comparison at the beginning of the `THEN` clause.

```
IF VERB IS VB_crush THEN
    REM some statements
    REM at this point _ means VERB
ELIF _ IS VB_fill OR _ IS VB_load THEN
    REM some different statements
ELIF _ IS VB_inject THEN
    REM some other statements
REM some more ELIF .. THENs
FI
```

Note that an `AND` chain will fall through to an `ELIF` on the _first_ comparison that fails, but an `OR` chain will only fall through after performing the _last_ comparison.  If you are testing the same thing each time, of course, it makes no difference.

Within a series of mathematical operations, `_` is the last value read, calculated or stored.

After a variable assignment, `_` is the value stored.

You can't assign to `_`  (at least, not explicitly; you are in effect _always_ assigning a value to `_` _implicitly_).  

After a test for `num1 GT num2` or `num1 LE num2`, `_` will contain the _right-hand_ operand!  Due to the 6502's internal architecture, which only provides tests for "strictly less than" and "greater or equal", these operations are actually implemented by reversing the operands to `LT` and `GE` respectively.

### `LIGHT` AND DIRECTIONS

If you need to change the light status or exit destinations, you should do so before the description is displayed.  (But setting `LIGHT := 1` after the description has been displayed forces objects picked up to be identifiable immediately.)

At the bottom of the game loop, after `action_cmd` has completed, it is possible for the player to have died in the course of actioning the command; so any logic you need to implement strictly _after_ a turn is completed  (e.g. in _Bobajob Street_, `EXAMINE MACHINE` also prints the screen contents by performing `EXAMINE SCREEN` immediately afterwards)  might need either be contained in an `IF ERROR ISNT 10 THEN .. FI` statement, or called using a construct such as `IFE%<>10CALLbtwn_turns` in BASIC, to avoid printing messages that no longer apply.

### `ERROR`

Setting `ERROR` to anything other than 0 displays a stock message.  Setting `ERROR` to 10 displays the "Game Over" message and ends the game.

### `VERB`, `MODR` AND `NOUN`

These represent the dictionary indices of the verb (first word), modifier (second word) and noun (last word) within the command; there are two separate dictionaries for verbs and others.  If the command contains only two words, `MODR` and `NOUN` will be equal.  This might be important if you have several objects which must be referred to using an adjective and a noun.

## SAY STATEMENTS

The `SAY` statement allows you to display mixed "text in speech marks" and values of variables  (as decimal numbers 0-255).  This gives more flexibility than using numbered messages from the database, at the expense of the text not being compressed.

Example:
```
SAY "You have scored " score " points out of a maximum " max_score "."
```

`SAY` always starts a new line at the end of the statement, but there is also a `SAYMORE` statement which leaves the cursor in place at the end of the statement  (i.e., like a semicolon ; in BASIC).

## ONE-ARGUMENT STATEMENTS

### DROP num_expr

Evaluates `num_expr` and moves that numbered object to the current room.

### MINUSMB num_expr : Minus MayBe

Evaluates `num_expr` and if bit 7 is set  (i.e. representing a negative number if treated as a signed value)  displays a `-` sign, followed by the twos complement of `num_expr`; otherwise, displays `num_expr`.  Leaves the cursor in place after the last digit (like ; in BASIC).

# PROCEDURES

A procedure is a named block of statements which can be called up anywhere in a program with a single statement.  A procedure definition begins with a `DEFPROC` statement and ends with `ENDPROC`:

```
DEFPROCwibble
    SAY "WIBBLE"
ENDPROC
```

Note that only one `ENDPROC` is allowed!  If you need to return from a procedure early,
especially within an IF ... FI structure, and are sure this will result in cleaner code
and not a horrible mess that will be impossible to debug in future, you can use `EXIT`.

A procedure can be called using `PROC` and its name:

```
    IF VERB IS VB_wibble THEN
        PROCwibble
    FI
```

A procedure may optionally take a single, numeric parameter; which is then accessible through the `_` special variable:

```
DEFPROCmove_ghost
    gn := _
    REM gn is number of ghost to be moved
    ...
ENDPROC

...

PROCmove_ghost 12
PROCmove_ghost 13
```

# FUNCTIONS

Functions are similar to procedures, but return a numeric value and are called as part
of an expression, rather than a statement in their own right.  A function definition
begins with `DEFFN` and ends with `RETURN value`:

```
DEFFNinvis
    ans := 0
    IF ROOM IS 27 AND CARRYING OB_hat THEN
        ans := 128
    FI
RETURN ans
```

An early return from a function can be effected, if you really must, with `ERET value`:

```
DEF FNscore
    sc := 0
    IF ERROR IS 10 THEN
        ERET 0
    FI
    REM player is not dead .....
RETURN sc

A function can be called with `FN`, its name and an optional numeric argument:

```
IF FNmagic NOUN THEN
    ...
FI

Note there are no local variables in functions or procedures; everything all shares
one big, happy global namespace, for the benefit of the `SAVE` and `RESTORE` built-ins.
You will need to assign variables for temporary use out of the way of any you are
using for game state.  (There is nothing to stop you from creating multiple aliases
for the same location in different places.)

