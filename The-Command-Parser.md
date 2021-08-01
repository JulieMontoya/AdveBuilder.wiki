# The Command Parser

The command parser implements a language which is not quite the Queen's English, but is made up of English words.  Each sentence is taken as a command specifying an action to perform, and optionally an object upon which to perform it, in one of the following forms:
+ VERB
+ VERB NOUN
+ VERB MODIFIER NOUN

For example: `NORTH`, `TAKE LAMP`, `INVENTORY`, `RUB LAMP`, `SWITCH ON LAMP`, `USE 13MM SPANNER`.  A modifier may be an adverb, preposition or adjective, depending on how it is modifying the action; in the last two examples, the modifier `ON` is affecting what is done _to_ the lamp, the modifier `13MM` is specifying _which_ of several spanners.

The parser attempts to match words in the typed command against lists in the game database, and return numbers corresponding to the first, second and last words of the command.  Additionally, the location in memory of the last word parsed will be returned through the BASIC variable `I%`, allowing it to be read using the `?` and `$` operators.  This allows the BASIC program to handle "words" that are not included in the parser lists.  For example, a game might include a telephone and require the player to `DIAL` a certain number to receive a clue or trigger an action.  Instead of adding all recognised numbers to the word list, you can simply examine `$I%` to get the number dialled.

Position | BASIC variable | Meaning
---------|----------------|---------------------------------------------
First    | `V%`           | Verb
Second   | `M%`           | Modifier (adjective, preposition or adverb)
Last     | `N%`           | Noun
n/a      | `I%`           | Index in memory of last word parsed

After skipping spaces, the _first_ word is compared against each word in turn in the _verb list_.  If we run out of characters in the typed word without a mismatch, the words are deemed to match; this allows all words to be abbreviated to their shortest uniquely-identifiable form.  (This requires some care in the ordering of the list; for instance, `NORTH` must be tested for before `NORTHEAST`, otherwise `NORTH` or `N` would match it.)  The search stops as soon as a word is matched, and its value is returned in the BASIC variable `V%`.  If the end of the list is reached without matching a word, 0 is returned.

The command is then checked to see if there are any more words.  If not, we return to BASIC with `M%` and `N%` both set to 0.

If there is anything left in the command buffer, spaces are skipped and the position within the command buffer copied to the BASIC variable `I%`.  We then switch to the noun list.  If the second word matches a word in the list, its value is stored in `M%` and copied to `N%` in case only two words have been entered.  We then continue skipping spaces, updating `I%` and trying to match words, each time overwriting the value last stored in `N%` so that by the time the end of the command is reached, `N%` will always refer to the _last_ word matched.  `I%` will point to the first character of the last word the parser tried to match, whether or not it succeeded.

### Noise Words

The player might type something like `WALK NORTH`.  This is a fine use of the Queen's English as per the Oxford Dictionary, with a verb and an adverb; however, in our simplified language, we want to treat `NORTH` as the verb  (yes, we know .....  verbing nouns weirds the language up)  and `WALK` is just a noise word.  The AdveBuilder engine treats words with a value of 0 as noise words.  If such a word is matched, it is ignored, and the next word in the command searched against the same list.  Noise words in the verb list include `GO`, `WALK` and `SAY`.

### EXTRACT FROM THE VERB TABLE

id | verb      | vn
---|-----------|-----
1  | NORTH     | 1
2  | EAST      | 3
3  | SOUTH     | 5
4  | WEST      | 7
5  | NE        | 2
6  | NORTHEAST | 2
7  | SE        | 4
8  | SOUTHEAST | 4
9  | SW        | 6
10 | SOUTHWEST | 6
11 | NW        | 8
12 | NORTHWEST | 8
13 | UP        | 9
14 | CLIMB     | 9
15 | DOWN      | 10
16 | DESCEND   | 10
17 | BACK      | 11

This is an excerpt from an "empty" database  (which actually begins containing all the built-in commands).  The list in the game database is created in ascending order of `id`.  vn is the value returned in `V%`.  A similar table exists for nouns and modifiers. 

