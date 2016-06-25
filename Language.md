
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


## Terminal symbols

Other than listing every terminal symbol recognized by the token, the section
also describes regular expressions for each symbol.

* **NOTE_TK:** A musical note. If not followed by its duration, will use the
current default one. 'r' stands for 'rest', the others follow the usual letter
notation.

    **NOTE_TK** = 'a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g' | 'r'

* **HALF_DURATION_TK:** Extends the note duration by one-half. Consecutive
symbols extends **the extension** by one-half. Ex.: 4. = 4 + 8; 4.. = 4 + 8 + 16

    **HALF_DURATION_TK** = '.'

* **NOTE_EXTENSION_TK:** Extends the previous note. Effectively, it's as if the
note duration is the sum of its own duration to the extension's one. However,
extensions may be placed on the next measure.

    **NOTE_EXTENSION_TK** = '^'

* **SHARP_TK:** Sharp accidental (raises the pitch of a note by one semitone).

    **SHARP_TK** = '+'

* **FLAT_TK:** Flat accidental (lowers the pitch of a note by one semitone).

    **FLAT_TK** = '-'

* **OCTAVE_TK:** Set the octave of notes. Should be followed by a number between
'1' and '8', ranging from the lowest octave to the highest. This only affect
notes during parsing.

    **OCTAVE_TK** = 'o'

* **INCREASE_OCTAVE:** Increases the octave (i.e., raises the note's pitch by 12
semitones).

    **INCREASE_OCTAVE_TK** = '>'

* **DECREASE_OCTAVE:** Decreases the octave (i.e., lowers the note's pitch by 12
semitones).

    **DECREASE_OCTAVE_TK** = '<'

* **DURATION_TK:** Set the default duration of notes. Must be followed by a
valid DURATION.

    **DURATION_TK** = 'l'

* **LOAD_TK:** Load an instrument into a track. This takes effect on "synthesize
time" (instead of during parsing), so it affect notes within a loop.

    **LOAD_TK** = 'j'

* **INSTRUMENT_TK:** An instrument (i.e., collection of note modifiers) that
might be loaded into a track.

    **INSTRUMENT_TK** = 'i'

* **ENVELOPE_TK:**  Determines how the note volume is enveloped, from key on to
key off.

    **ENVELOPE_TK** = 'v'

* **WAVE_TK:** Defines which waveform is to be used when synthesizing.

    **WAVE_TK** = 'w'

* **PANNING_TK:** Defines how the volume gets distributed between both channels
(if synthesizing in stereo).

    **PANNING_TK** = 'p'

* **ATTACK_TK:** Defines how long it takes the note to get from rest to full
volume,

    **ATTACK_TK** = 't'

* **KEYOFF_TK:** Defines how long until the playing note is "released" and
starts getting quieter.

    **KEYOFF_TK** = 'k'

* **RELEASE_TK:** Defines how long until a released note goes completely quiet.

    **RELEASE_TK** = 'q'

* **REPEAT_TK:**  Defines the repetition point for a track.

    **REPEAT_TK** = '$'

* **LOOP_START_TK:** Defines the start of a loop

    **LOOP_START_TK** = '['

* **LOOP_END_TK:** Defines the end of a loop

    **LOOP_END_TK** = ']'

* **MACRO_TK:** Starts recording a macro

    **MACRO_TK** = 'm'

* **END_TK:** Marks the end of a logical section: a macro, a track or an instrument.

    **END_TK** = ';'

* **BPM_TK:** Defines the song BPM.

    **BPM_TK** = 'B'

* **KEY_TK:** Defines the song base key signature.

    **KEY_TK** = 'K'

* **TEMPO_TK:** Defines the song time signature

    **TEMPO_TK** = 'T'

* **STRING:** A string.

    **STRING** = '_' [ 'a'-'z' 'A'-'Z' '0'-'9' ]*

* **NUMBER:** A number.

    **NUMBER** = [ '1'-'9' ] [ '0'-'9' ]* | '0'


## Parser productions

This section defines all production rules used by the parser. There are also
annotations of all restrictions imposed on the implementation, but which aren't
described on the actual language.

Start symbol: INPUT

TODO: 
* How to declare a macro?
* Macros go anywhere.

* **INPUT:** Either a input string or a file. Either way, even though a input
may have multiple instruments, only a single song may be present per input.

    INPUT = INSTRUMENT* SONG?

* **INSTRUMENTS:** Load a new instrument that may be later loaded into tracks.
The string defines the name through which the instrument shall be loaded.

    INSTRUMENT = **INSTRUMENT_TK** **STRING** NOTE_MODIFIER+ **END_TK**

* **SONG:** Defines a song, which is simply a collection of tracks.

    SONG = TRACK+

* **TRACK:** Defines a single track.

    TRACK = PARSER_UNIT* **REPEAT_TK**? PARSER_UNIT+ **END_TK**

* **PASER_UNIT:** Rule that allows a single measure, a loop (which is
composed by multiple measures) and parser configuration.

    PARSER_UNIT = PARSER_MODIFIER | LOOP | MEASURE

PARSER_MODIFIER ::= *BPM_TK* | *KEY_TK* | *TEMPO_TK* | TRACK_MODIFIER, this production should (ideally) be sync'ed in all tracks

LOOP ::= *LOOP_START_TK* MEASURE+ *LOOP_END_TK* *COUNT*?

MEASURE ::= (TRACK_MODIFIER | NOTE_MODIFIER | NOTE )+, SUM(NOTE.DURATION) == TEMPO

TRACK_MODIFIER ::= *OCTAVE_TK* | *DURATION_TK*

NOTE_MODIFIER ::= *ENVELOPE_TK* | *WAVE_TK* | *PANNING_TK* | *ATTACK_TK* | *KEYOFF_TK* | *RELEASE_TK* | *LOAD_TK*

NOTE ::= *NOTE_TK* *DURATION*? ( *NOTE_EXTENSION_TK* *DURATION*? )*


