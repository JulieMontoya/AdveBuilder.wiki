The **game engine** is at the heart of everything.  It provides a set of machine code routines to handle all the following:
+ Display room and object descriptions from a database
+ Handle wrapping of text so words are never split across lines
+ Handle picking up and carrying objects which may be present in any room (`TAKE` and `DROP`)
+ Display additional information about objects (`EXAMINE`)
+ List the player's inventory (`INVENTORY`)
+ Handle the player's movement from room to room by compass directions (`NORTH`, `SOUTHEAST`, `UP` &c.)
+ Display messages from the database
+ Accept commands from the player, look up words in an internal dictionary and return their index numbers
+ Test the feasibility of built-in commands (for instance, only allow objects to be picked up if they are in the current room and defined as "carryable")
+ `SAVE` and `RESTORE` the state of the game

All this is achieved by having a BASIC program which sets variables and `CALL`ing machine code routines.
Besides the usual `A%`, `X%` and `Y%` which affect the registers at `CALL` time, some other "permanent"
variables are "borrowed" for use by the game engine.

## COMMANDS

The player enters a command, which may take any of the following forms:

```
VERB
```

```
VERB NOUN
```

```
VERB MODIFIER
```

```
VERB MODIFIER NOUN
```

Note that parts of speech are used in rather a loose sense here: after all, we are not considering the Queen's
English, but some limited, artificial dialect.  A command such as `NORTH` is arguably an abbreviation of
"GO NORTH"; however, in our dialect, "to North" acts as a verb meaning "to go North in some manner".  Likewise,
"modifiers" may be adjectives  (if they are modifying the noun, as in `PUSH GREEN BUTTON`); or prepositions or
adverbs (if they are modifying the action, as in `GET INSIDE BOX`.)

## PARSING

The first word of the command is found and its location in memory stored in the BASIC variable `I%`.  The
word is then matched against the verbs dictionary.  If it is identified as a "noise word"  (i.e., not
significant; remember, in our dialect, `WALK` in `WALK SOUTH` would be a noise word and `SOUTH` the verb)
then the parser moves on to try matching the next word in the command, updating `I%` accordingly.

A typed word is deemed to match a dictionary word if all the letters typed match the same number of letters
at the beginning of the dictionary word.  This allows words to be abbreviated, for the convenience of the
player.  If the typed word is longer than the dictionary word, then it is deemed not to match; this means
`NORTHEAST` will never match `NORTH`.  But `NORTH` _would_ match `NORTHEAST`; so it is important to arrange
the dictionary so shorter words are tested before longer ones.

If a match was found, the word's value from the verbs dictionary is stored in the BASIC variable `V%` and
the parser continues.  (Synonyms are handled implicitly, by giving them the same value in the dictionary;
for instance, `GET` and `TAKE` both return 14.)  Otherwise, it returns with `V%=0`, `M%=0` and `N%=0`.

As soon as we have found a verb, we switch dictionaries.  This allows noun values to be aligned, as far as
possible, with the objects to which they refer.  The first non-noise word after the verb is treated as the
**modifier** and stored in the BASIC variables `M%` and `N%`  (because we don't know, until we have reached
the end of the typed command, whether there is actually a separate verb).  If the command is only one word
long, or the second word does not match any in the dictionary, then the parser returns with `M%=0` and
`N%=0`.

Any words after the second are matched in turn against the modifier/noun dictionary, and `N%` updated
accordingly, until either the end of the command is reached or a word is found that does not match any
in the dictionary.  Thus, the last word of the command will be treated as the **noun**.

On return from parsing, `I%` always contains the location in memory of the last thing the parser was
looking at.  This allows for the programmer to do their own matching without adding every possibility
as a dictionary word.  For instance, there may be a telephone in the game where the player has to `DIAL`
a certain number; there is no need to store all the possible numbers in the dictionary, the programmer
can just read the value of `$I%` directly to see what the player "dialled".

### VERB

Verbs such as `SOUTH`, `LOOK` and `INVENTORY` are intransitive  (they aren't done _to_ something specific)  or
reflexive  (they are done _to_ the subject), and so don't need a noun.

`TAKE` is normally a transitive verb, requiring a noun to indicate what is to be taken.  However, the game engine
incorporates a speacial feature (for the player's convenience, but which also forms the basis of one of the
puzzles in _Birthday Adventure_) where `TAKE` on its own picks up the first carryable object listed in the room
description.

### VERB NOUN

Verbs such as `DROP` are transitive and require a noun to make sense.

### VERB MODIFIER

A command such as `BREATHE DEEPLY` consists of a verb and a modifier.

### VERB MODIFIER NOUN

Sometimes there may be several objects with a similar description; such as a red button and a green button, requiring
the player to use an adjective to identify which one they mean.  This behaviour is not provided intrinsically by the
game engine, but may easily be added by the programmer.  (In the simplest case, when an adjective applies only to one
possible noun, the modifiers themselves can be aligned numerically with the objects to which they refer.  For example,
if both a 9mm. spanner and a 13mm. spanner exist in the game, you can use the words `9MM` and `13MM` to refer directly
to the respective spanner objects, and give `SPANNER` some sentinel value.  If we see this special noun, we can look
at the modifier, maybe do some heuristics based on the locations of the real objects if there is no modifier, and
adjust `N%` accordingly.)

### VERB NOUN [NOISE] NOUN

This form really exists only as a useful by-product of the architecture.  A command such as `HIT NAIL WITH HAMMER`
is parsed as verb: HIT, modifier: NAIL, noun: HAMMER.  Similarly `GIVE RECORDER TO EMMA` is parsed as verb: GIVE,
modifier: RECORDER, noun EMMA.  (Note that `GIVE EMMA RECORDER` would also make sense.  Since the TO gets lost in
the parsing process, you will have to assume what is being given to whom.)


Some commands are built into the game engine, which can handle them more or less by itself.  Other commands
need to be implemented by the programmer.