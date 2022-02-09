# OVERVIEW

PIL is a simple programming language, designed especially for implementing the logic for puzzles in an AdveBuilder-type game and in a manner that should be understandable to someone already familiar with BBC BASIC.  A PIL program is compiled to produce a BeebAsm source code file which can be linked with the AdveBuilder game engine and the associated game database, and `CALL`ed from the BASIC program.

## VARIABLES

Variables in PIL are either numeric or Boolean.  Numeric variables correspond directly to game state bytes  (accessed in BASIC as `gsc?Z%`).  Boolean variables are game state bits.  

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

The `test`s are Boolean expressions using `AND` and `OR`.  Terms may be state bits or relations.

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

## ASSIGNMENT STATEMENTS

Assignment statements are of the form
```
variable := expression
```

Most variables are actually game state bytes. 

## SAY STATEMENTS

The `SAY` statement allows you to display mixed "text in speech marks" and values of variables  (as decimal numbers 0-255).  This gives more flexibility than using numbered messages from the database, at the expense of the text not being compressed.

Example:
```
SAY "You have scored " score " points out of a maximum " max_score "."
```

`SAY` always starts a new line at the end of the statement, but there is also a `SAYMORE` statement which leaves the cursor in place at the end of the statement  (i.e., like a semicolon ; in BASIC).

