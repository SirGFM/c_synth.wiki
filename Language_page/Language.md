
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

---

<details>
  <summary>INSTRUMENT = <b>INSTRUMENT_TK</b> <b>STRING</b> NOTE_MODIFIER+ <b>END_TK</b>
  </summary>
  <p>Creates a new instrument. It may be loaded into a track through its
  identifying string.</p>
</details>

---

<details>
  <summary>SONG = TRACK+</summary>
  <p>A song, which is simply a collection of tracks.</p>
</details>

---

<details>
  <summary>TRACK = PARSER_UNIT* <b>REPEAT_TK</b>? PARSER_UNIT+ <b>END_TK</b>
  </summary>
  <p>A single track in a song. Each track has its own envelop, which can either
  be modified manually or loaded from an instrument.</p>
</details>

---

<details>
  <summary>PARSER_UNIT = PARSER_MODIFIER | LOOP | MEASURE</summary>
  <p>Base unit in which songs are written. It's required to force modifications
  to the parser (e.g., changing the song's key signature) into the start of a
  measure or loop.</p>
</details>

---

<details>
  <summary>PARSER_MODIFIER = <b>BPM_TK</b> <b>NUMBER</b>  
  PARSER_MODIFIER = <b>KEY_TK</b> <b>NOTE_TK</b> ( <b>SHARP_TK</b> | <b>FLAT_TK</b> )?  
  PARSER_MODIFIER = <b>TEMPO_TK</b> <b>NUMBER</b> <b>NUMBER</b>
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

---

<details>
  <summary>LOOP = <b>LOOP_START_TK</b> MEASURE+ <b>LOOP_END_TK</b> <b>NUMBER</b>?
  </summary>
  <p>A section of a track that should repeat a few times. The number that follows
  this production is the number of times that the section should be repeated.
  Defaults to 2 repetitions.</p>
</details>

---

<details>
  <summary>MEASURE = (TRACK_MODIFIER | NOTE_MODIFIER | NOTE )+</summary>
  <p>A single measure on a song. The sum of all note's durations must either equal
  the song's time signature or zero. A measure without notes is useful to add
  TRACK_MODIFIERs and NOTE_MODIFIERs before a <b>REPEAT_TK</b>.</p>
</details>

---

<details>
  <summary>TRACK_MODIFIER = <b>ENVELOPE_TK</b> <b>NUMBER</b> <b>NUMBER</b>?  
  TRACK_MODIFIER = <b>WAVE_TK</b> <b>NUMBER</b>  
  TRACK_MODIFIER = <b>PANNING_TK</b> <b>NUMBER</b>  
  TRACK_MODIFIER = <b>ATTACK_TK</b> <b>NUMBER</b>  
  TRACK_MODIFIER = <b>KEYOFF_TK</b> <b>NUMBER</b>  
  TRACK_MODIFIER = <b>RELEASE_TK</b> <b>NUMBER</b>  
  TRACK_MODIFIER = <b>LOAD_TK</b> <b>STRING</b>
  </summary>
  <p>Modifies how the track synthesizes. Those modifications are parsed into actual
  tokens and take effect when synthesizing the song. The parameters for each token
  are interpreted as follows:</p>
  <p><b>ENVELOPE_TK:</b> The amplitude of notes, in the range 0 (muted) to 100
  (loudest). If two numbers are received, it'll interpolate linearly between both.
  Defaults to 60.</p>
  <p><b>WAVE_TK:</b> Set the track's waveform. Defaults to 0 (i.e., a square wave).</p>
  <table>
    <tr>
      <td>Waveform</td>
      <td>Enumeration</td>
      <td>Integer identifier </td>
    </tr>
    <tr>
      <td>12.5% Pulse wave</td>
      <td>WF_12_5_PW</td>
      <td>0</td>
    </tr>
    <tr>
      <td>25% Pulse wave</td>
      <td>WF_25_PW</td>
      <td>1</td>
    </td>
    <tr>
      <td>50% Pulse wave</td>
      <td>WF_50_PW</td>
      <td>2</td>
    </tr>
    <tr>
      <td>75% Pulse wave</td>
      <td>WF_75_PW</td>
      <td>3</td>
    </tr>
    <tr>
      <td>Triangle wave</td>
      <td>WF_TRIANGLE</td>
      <td>4</td>
    </tr>
    <tr>
      <td>Saw-tooth wave</td>
      <td>WF_SAWTOOTH</td>
      <td>5</td>
    </tr>
    <tr>
      <td>White noise</td>
      <td>WF_WHITENOISE</td>
      <td>6</td>
    </tr>
  </table>
  <p><b>PANNING_TK:</b> Distribution of the track's sounds between the channels. If not
  on stereo mode, this is ignored.  0 outputs everything to the left channel and
  100 outputs everything to the right channel. Defaults to 50.</p>
  <p><b>ATTACK_TK:</b> How long, as a percentage (in the range [0, 100]) of the note's
  duration until the maximum amplitude is reached. Defaults to 5.</p>
  <p><b>KEYOFF_TK:</b> How long, as a percentage (in the range [0, 100]) of the note's
  duration until the note starts to fade out (i.e., until it's released). Defaults
  to 70.</p>
  <p><b>RELEASE_TK:</b> How long, as a percentage (in the range [0, 100]) of the note's
  duration until the note completely fades out (i.e., gets completely silent).
  Defaults to 80.</p>
  <p><b>LOAD_TK:</b> Load the instrument with the given name into the track.</p>
</details>

---

<details>
  <summary>NOTE_MODIFIER = <b>OCTAVE_TK</b> <b>NUMBER</b>  
  NOTE_MODIFIER = <b>DURATION_TK</b> <b>NUMBER</b> <b>HALF_DURATION_TK</b>*  
  NOTE_MODIFIER = <b>INCREASE_OCTAVE_TK</b>  
  NOTE_MODIFIER = <b>DECREASE_OCTAVE_TK</b>
  </summary>
  <p>Modifies how notes are turned into tokens. Those modifications takes effect only
  when parsing a song. The parameters for each token are interpreted as follows:</p>
  <p><b>OCTAVE_TK:</b> Changes the octave of parsed notes. 0 is the lowest and 8 is the
  highest. Defaults to 4.</p>
  <p><b>DURATION_TK:</b> Set the default duration of notes. Each power of two represents
  a time figure (1 = whole note, 2 = half, 4 = quarter, ...). Any number of
  <b>HALF_DURATION_TK</b>s may be used to add another one-half to the current
  duration (e.g., 2. = 2 + 4, 4.. = 4 + 8 + 16, ...). Defaults to 4.</p>
  <p><b>INCREASE_OCTAVE_TK:</b> Increases the octave of parsed notes.</p>
  <p><b>DECREASE_OCTAVE_TK:</b> Decreases the octave of parsed notes.</p>
</details>

---

<details>
  <summary>NOTE = <b>NOTE_TK</b> ( <b>SHARP_TK</b> | <b>FLAT_TK</b> ) <b>NUMBER</b>?
  <b>HALF_DURATION_TK</b>* ( <b>NOTE_EXTENSION_TK</b> <b>NUMBER</b>?
  <b>HALF_DURATION_TK</b>* )*</summary>
  <p>A note in usual letter notation. 'r' stands for rest.</p>
  <p>If followed by a number and/or <b>HALF_DURATION_TK</b>, it will override the
  track's default duration.</p>
  <p>Although a note's duration must fit within the current measure,
  <b>NOTE_EXTENSION_TK</b>s may be used to extend it into another measure (again,
  with override-able duration).</p>
</details>

---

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

