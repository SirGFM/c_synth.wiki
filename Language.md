
The language recognized by the parser is a variant of
[SiON](https://sites.google.com/site/sioncenter/)'s MML
([Macro Music Language](https://en.wikipedia.org/wiki/Music_Macro_Language)).
It's intended to be a form of musical notation readable by anyone.

The language (the parser, actually) forces each track to respect the song's time
signature. This aims to simplify parsing a MML song into a sheet music, if
desired.

Bellow is the formal description of the language. Each production is expressed
as a regular expression, where bold terms represents terminal symbols. The lexer
operates over ASCII characters and produces the terminals symbols understood by
the parser.

For a less formal approach, check out the [[Examples]] page. Also, each
production rule is accompanied by a short description, so it's worth a read even
if you don't understand the notation. (I'll be sure to use something better
later... Like syntax diagrams!)

## Lexer productions

* **NOTE_TK:** A musical note. If not followed by its duration, will use the
current one. 'r' stands for 'rest', the others are the usual letter notation.

    **NOTE_TK** = 'a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g' | 'r'

* **DURATION:** The note's duration. 1 stands for whole note , 2 for half note,
4 for quater note and so on. The number may be followed by a number of '.'s,
where each one adds half the original duration (i.e., 4. = 4 + 8).

    **DURATION** = ( '1' | '2' | '4' | '8' | '16' | '32' | '64' ) '.'*

* **NOTE_EXTENSION_TK:** Extends the previous note. Effectively, it's as if the
note duration is the sum of its own duration to the extension's one. However,
extensions may be placed on the next measure.

    **NOTE_EXTENSION_TK** = **TBD**

* **OCTAVE_TK:** Set the octave of notes, '1' being the lowest and '8' the
highest. This takes effect only during parsing.

    **OCTAVE_TK** = 'o' ( '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' (

* **DURATION_TK:** Set the default duration of notes.

    **DURATION_TK** = 'l' DURATION

* **LOAD_TK:** Load an instrument into a track. This takes effect on "synthesize
time" (instead of during parsing), so it affect notes within a loop.

    **LOAD_TK** = **TBD** (e.g., "load(" NAME ')' )

* **INSTRUMENT_TK:** An instrument (i.e., collection of note modifiers) that
might be loaded into a track.

    **INSTRUMENT_TK** = **TBD** (e.g., "inst(" NAME ')' )

*ENVELOPE_TK*
*WAVE_TK*
*PANNING_TK*
*ATTACK_TK*
*KEYOFF_TK*
*RELEASE_TK*

*END_TK*
*REPEAT_TK*
*BPM_TK*
*KEY_TK*
*TEMPO_TK*
*LOOP_START_TK*
*LOOP_END_TK*
*COUNT*

## Parser productions



TODO: 
* How to declare a macro?

Macros go anywhere.

INPUT ::= INSTRUMENT* SONG?

INSTRUMENT ::= *INSTRUMENT_TK* NOTE_MODIFIER+ *END_TK*

SONG ::= TRACK+

TRACK ::= PARSER_UNIT* *REPEAT_TK*? PARSER_UNIT+ *END_TK*

PARSER_UNIT ::= PARSER_MODIFIER | LOOP | MEASURE

PARSER_MODIFIER ::= *BPM_TK* | *KEY_TK* | *TEMPO_TK* | TRACK_MODIFIER, this production should (ideally) be sync'ed in all tracks

LOOP ::= *LOOP_START_TK* MEASURE+ *LOOP_END_TK* *COUNT*?

MEASURE ::= (TRACK_MODIFIER | NOTE_MODIFIER | NOTE )+, SUM(NOTE.DURATION) == TEMPO

TRACK_MODIFIER ::= *OCTAVE_TK* | *DURATION_TK*

NOTE_MODIFIER ::= *ENVELOPE_TK* | *WAVE_TK* | *PANNING_TK* | *ATTACK_TK* | *KEYOFF_TK* | *RELEASE_TK* | *LOAD_TK*

NOTE ::= *NOTE_TK* *DURATION*? ( *NOTE_EXTENSION_TK* *DURATION*? )*


