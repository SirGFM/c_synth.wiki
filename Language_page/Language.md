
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
  <summary>INPUT = INSTRUMENT\* SONG?</summary>
  Either an input string or a file. It's the grammar's starting symbol.
</details>

<details>
  <summary>INSTRUMENT = **INSTRUMENT_TK** **STRING** NOTE_MODIFIER+ **END_TK**
  </summary>
  <p>Creates a new instrument. It may be loaded into a track through its
  identifying string.</p>
</details>

<details>
  <summary>SONG = TRACK+</summary>
  <p>A song, which is simply a collection of tracks.</p>
</details>

<details>
  <summary>TRACK = PARSER_UNIT\* **REPEAT_TK**? PARSER_UNIT+ **END_TK**
  </summary>
  <p>A single track in a song. Each track has its own envelop, which can either
  be modified manually or loaded from an instrument.</p>
</details>

<details>
  <summary>PARSER_UNIT = PARSER_MODIFIER | LOOP | MEASURE</summary>
  <p>Base unit in which songs are written. It's required to force modifications
  to the parser (e.g., changing the song's key signature) into the start of a
  measure or loop.</p>
</details>

<details>
  <summary>PARSER_MODIFIER = **BPM_TK** **NUMBER**  
  PARSER_MODIFIER = **KEY_TK** **NOTE_TK** ( **SHARP_TK** | **FLAT_TK** )?  
  PARSER_MODIFIER = **TEMPO_TK** **NUMBER** **NUMBER**
  </summary>
  <p>Modifies the parser. The parameters for each token are interpreted as
  follows:</p>
  <p><b>BMP_TK:</b> Followed by the song's speed in beats per second. Defaults
  to 60.</p>
  <p><b>KEY_TK:</b> Followed by the note which represents the song's key
  signature. May be any note <b>but</b> "rest". Defaults to 'c'.</p>
  <p><b>TEMPO_TK:</b> Followed by the number of beats in a bar and the
  representation of a beat. Note that the second number is closely related to
  the BMP. Defaults to 4/4.</p>
  <p><b>NOTE:</b> Ideally, these modifiers should be synchronized on all
  tracks.</p>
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
  TRACK_MODIFIER = **WAVE_TK** **NUMBER**  
  TRACK_MODIFIER = **PANNING_TK** **NUMBER**  
  TRACK_MODIFIER = **ATTACK_TK** **NUMBER**  
  TRACK_MODIFIER = **KEYOFF_TK** **NUMBER**  
  TRACK_MODIFIER = **RELEASE_TK** **NUMBER**  
  TRACK_MODIFIER = **LOAD_TK** **STRING**
  </summary>
Modifies how the track synthesizes. Those modifications are parsed into actual
tokens and take effect when synthesizing the song. The parameters for each token
are interpreted as follows:  
**ENVELOPE_TK:** The amplitude of notes, in the range 0 (muted) to 100
(loudest). If two numbers are received, it'll interpolate linearly between both.
Defaults to 60.  
**WAVE_TK:** Set the track's waveform. Defaults to 0 (i.e., a square wave).  
|     Waveform     |  Enumeration  | Integer identifier |  
|:----------------:|:-------------:|:------------------:|  
| 12.5% Pulse wave |   WF_12_5_PW  |          0         |  
|  25% Pulse wave  |    WF_25_PW   |          1         |  
|  50% Pulse wave  |    WF_50_PW   |          2         |  
|  75% Pulse wave  |    WF_75_PW   |          3         |  
|   Triangle wave  |  WF_TRIANGLE  |          4         |  
|  Saw-tooth wave  |  WF_SAWTOOTH  |          5         |  
|    White noise   | WF_WHITENOISE |          6         |  
**PANNING_TK:** Distribution of the track's sounds between the channels. If not
on stereo mode, this is ignored.  0 outputs everything to the left channel and
100 outputs everything to the right channel. Defaults to 50.  
**ATTACK_TK:** How long, as a percentage (in the range [0, 100]) of the note's
duration until the maximum amplitude is reached. Defaults to 5.  
**KEYOFF_TK:** How long, as a percentage (in the range [0, 100]) of the note's
duration until the note starts to fade out (i.e., until it's released). Defaults
to 70.  
**RELEASE_TK:** How long, as a percentage (in the range [0, 100]) of the note's
duration until the note completely fades out (i.e., gets completely silent).
Defaults to 80.  
**LOAD_TK:** Load the instrument with the given name into the track.
</details>

<details>
  <summary>NOTE_MODIFIER = **OCTAVE_TK** **NUMBER**  
  NOTE_MODIFIER = **DURATION_TK** **NUMBER** **HALF_DURATION_TK**\*  
  NOTE_MODIFIER = **INCREASE_OCTAVE_TK**  
  NOTE_MODIFIER = **DECREASE_OCTAVE_TK**
  </summary>
Modifies how notes are turned into tokens. Those modifications takes effect only
when parsing a song. The parameters for each token are interpreted as follows:  
**OCTAVE_TK:** Changes the octave of parsed notes. 0 is the lowest and 8 is the
highest. Defaults to 4.  
**DURATION_TK:** Set the default duration of notes. Each power of two represents
a time figure (1 = whole note, 2 = half, 4 = quarter, ...). Any number of
**HALF_DURATION_TK**s may be used to add another one-half to the current
duration (e.g., 2. = 2 + 4, 4.. = 4 + 8 + 16, ...). Defaults to 4.  
**INCREASE_OCTAVE_TK:** Increases the octave of parsed notes.  
**DECREASE_OCTAVE_TK:** Decreases the octave of parsed notes.
</details>

<details>
  <summary>NOTE = **NOTE_TK** ( **SHARP_TK** | **FLAT_TK** ) **NUMBER**?
  **HALF_DURATION_TK**\* ( **NOTE_EXTENSION_TK** **NUMBER**?
  **HALF_DURATION_TK**\* )\*</summary>
  A note in usual letter notation. 'r' stands for rest.  
  If followed by a number and/or **HALF_DURATION_TK**, it will override the
  track's default duration.  
  Although a note's duration must fit within the current measure,
  **NOTE_EXTENSION_TK**s may be used to extend it into another measure (again,
  with override-able duration).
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

**STRING** = '_' [ 'a'-'z' 'A'-'Z' '0'-'9' ]\*

**NUMBER** = [ '1'-'9' ] [ '0'-'9' ]\* | '0'

