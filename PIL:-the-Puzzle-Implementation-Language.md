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

The `test`s are Boolean expressions using `AND` and `OR`.  Terms may be state bits or relations (IS or IS, ISNT or NE.

There is no need to have any `ELIF`s, nor an `ELSE`. `THEN` is always required after `IF` or `ELIF`, but it is possible to have something like
`IF test THEN ELSE statements FI`
to do something only if a given condition is false.

`IF` statements may be nested.  This makes it easy to perform complex tests.  As an example, here is the logic for the `MEND` verb in _Bobajob Street_:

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
Note there is no penalty incurred by using `IF pipe_unmended THEN`, as the test for a state bit being unset takes the same number of cycles as the test for it being unset; the compiler is smart enough to avoid performing an explicit inversion, instead using the appropriate conditional branch for the actual test being performed.  The compiler even effectively automatically creates the symbol `pipe_unmended` based on the existence of a symbol `pipe_mended`: it knows there is no such symbol but this one contains the letters `un`, so it strips out the `un`, looks for a symbol `pipe_mended` and tests for that being clear.

## BOOLEAN EXPRESSIONS

### RELATIONS

The following double-ended numeric relations are supported: Equality (`IS` or `EQ`), Inequality (`ISNT` or `NE`), Greater than or Equal to (`GE`), Less Than (`LT`), Less than or Equal to (`LE`), Greater Than (`GT`) and is a Multiple Of (`MULTOF`).

The following single-ended numeric relations are supported: Zero (`ZERO`), Not Zero (`NZ`), Negative (`NEG`), Positive Or Zero (`POZ` -- note the spelling; it's intentional, to avoid you being caught out if it were spelt POS).

The following functions return a Boolean value based on a supplied numeric value:

`CARRYING num_expr`

### PROCESSOR FLAGS

You can test the status of the processor carry and overflow flags with `CFLAG` / `NCFLAG` and `VFLAG` / `NVFLAG`.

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

