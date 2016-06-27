
The synthesizer recognizes a custom MML
([Macro Music Language](https://en.wikipedia.org/wiki/Music_Macro_Language)),
based on [SiON](https://sites.google.com/site/sioncenter/)'s.
It's intended to be a form of musical notation readable by anyone. However, it
still requires some music theory knowledge.

While the [[Examples]] page describes how to write songs through various
use-cases, this page describes the language's grammar.


## Language's productions

Click on a production to expand its description. 

<details>
  <summary>INPUT = INSTRUMENT* SONG?</summary>
  Either an input string or a file. It's the grammar's starting symbol.
</details>

<details>
  <summary>INSTRUMENT = **INSTRUMENT_TK** **STRING** NOTE_MODIFIER+ **END_TK**
  </summary>
  Creates a new instrument. It may be loaded into a track through its
  identifying string.
</details>

<details>
  <summary>SONG = TRACK+</summary>
  A song, which is simply a collection of tracks.
</details>

<details>
  <summary>TRACK = PARSER_UNIT* **REPEAT_TK**? PARSER_UNIT+ **END_TK**
  </summary>
  A single track in a song. Each track has its own envelop, which can either be
  modified manually or loaded from an instrument.
</details>

<details>
  <summary>PARSER_UNIT = PARSER_MODIFIER | LOOP | MEASURE</summary>
  Base unit in which songs are written. It's required to force modifications to
  the parser (e.g., changing the song's key signature) into the start of a
  measure or loop.
</details>

<details>
  <summary>PARSER_MODIFIER = **BPM_TK** **NUMBER**
  * PARSER_MODIFIER = *KEY_TK* **NOTE_TK** ( **SHARP_TK** | **FLAT_TK** )?
  * PARSER_MODIFIER = **TEMPO_TK** **NUMBER** **NUMBER**
  </summary>
  Modifies the parser. The parameters for each token is interpreted as follows:

  * **BMP_TK:** Followed by the song's speed in beats per second. Defaults to
  60.
  * **KEY_TK:** Followed by the note which represents the song's key signature.
  May be any note **but** "rest". Defaults to 'c'.
  * **TEMPO_TK:** Followed by the number of beats in a bar and the
  representation of a beat. Note that the second number is closely related to
  the BMP. Defaults to 4/4.

  **NOTE:** Ideally, these modifiers should be synchronized on all tracks.
</details>

<details>
  <summary>LOOP = **LOOP_START_TK** MEASURE+ **LOOP_END_TK** **NUMBER**?
  </summary>
  A section of a track that should repeat a few times. The number that follows
  this production is the number of times that the section should be repeated.
  Defaults to 2 repetitions.
</details>

<details>
  <summary>MEASURE = (TRACK_MODIFIER | NOTE_MODIFIER | NOTE )+</summary>
  A single measure on a song. The sum of all note's durations must either equal
  the song's time signature or zero. A measure without notes is useful to add
  TRACK_MODIFIERs and NOTE_MODIFIERs before a **REPEAT_TK**.
</details>

<details>
  <summary>TRACK_MODIFIER = **ENVELOPE_TK** **NUMBER** **NUMBER**?
  * TRACK_MODIFIER = **WAVE_TK** **NUMBER**
  * TRACK_MODIFIER = **PANNING_TK** **NUMBER**
  * TRACK_MODIFIER = **ATTACK_TK** **NUMBER**
  * TRACK_MODIFIER = **KEYOFF_TK** **NUMBER**
  * TRACK_MODIFIER = **RELEASE_TK** **NUMBER**
  * TRACK_MODIFIER = **LOAD_TK** **STRING**
  </summary>

  **TODO**
* **TRACK_MODIFIER:** Modifies how notes are parsed into the track. This takes
place only during parsing.
</details>

<details>
  <summary>NOTE_MODIFIER = **OCTAVE_TK** **NUMBER**
  * NOTE_MODIFIER = **DURATION_TK** **NUMBER** **HALF_DURATION** *
  * NOTE_MODIFIER = **INCREASE_OCTAVE_TK**
  * NOTE_MODIFIER = **DECREASE_OCTAVE_TK**
  </summary>

  **TODO**
* **NOTE_MODIFIER:** Modifies how notes are synthesized. This takes effects
notes individually while synthesizing them.
</details>

<details>
  <summary>NOTE = **NOTE_TK** **NUMBER** **HALF_DURATION_TK**? (
  **NOTE_EXTENSION_TK** **NUMBER** **HALF_DURATION_TK**? )*</summary>

  **TODO**
</details>

**TODO:** MACRO    


## Language's terminal symbol

List of tokens and their accepted regular expressions:

**NOTE_TK** = 'a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g' | 'r'

**HALF_DURATION_TK** = '.'

**NOTE_EXTENSION_TK** = '^'

**SHARP_TK** = '+'

**FLAT_TK** = '-'

**OCTAVE_TK** = 'o'

**INCREASE_OCTAVE_TK** = '>'

**DECREASE_OCTAVE_TK** = '<'

**DURATION_TK** = 'l'

**LOAD_TK** = 'j'

**INSTRUMENT_TK** = 'i'

**ENVELOPE_TK** = 'v'

**WAVE_TK** = 'w'

**PANNING_TK** = 'p'

**ATTACK_TK** = 't'

**KEYOFF_TK** = 'k'

**RELEASE_TK** = 'q'

**LOOP_START_TK** = '['

**LOOP_END_TK** = ']'

**REPEAT_TK** = '$'

**MACRO_TK** = 'm'

**END_TK** = ';'

**BPM_TK** = 'B'

**KEY_TK** = 'K'

**TEMPO_TK** = 'T'

**STRING** = '_' [ 'a'-'z' 'A'-'Z' '0'-'9' ]*

**NUMBER** = [ '1'-'9' ] [ '0'-'9' ]* | '0'

