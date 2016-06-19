## Overview

The following image describe the overall structure of the synthesizer:

[ ARCHITECTURE DIAGRAM (TO BE ADDED) ]

Each module shall be released as a separated tools (usually called "offline" or
standalone tools). The parser, for instance, will be bundled with the c_synth
library, but will also be used on a tool to analyze the memory requirements for
a given song.

On later versions, tools may support multiples output formats. Eventually, the
encoder may support ogg vorbis and the compiler may support "fun platforms".


## Parser

The parser is the entry point for the synthesizer. It takes an input, written on
the library's own MML-based language, and parse it into tokens that the compiler
may use to synthesize the song.

The language defines three objects:

### Instruments

Describes how notes are played. It's composed of a base waveform and an
envelop.

[ ENVELOP GRAPH: AMPLITUDE x TIME (TO BE ADDED) ]

Each track keeps a local copy of their instrument. Therefore, even though loaded
instruments are immutable, one can modify a instrument that was loaded into a
track. Also, instruments may be loaded into track whenever desired (perhaps,
reverting local modifications).

### Tracks

Sequence of tokens used to synthesize a song. Each track has its own local
instrument, which may be modified as desired.

During a track's parsing, there are a few tokens that may affect it:

* **Parser token:** Whenever a new track starts to be parsed, default values for
the note duration, its octave etc are loaded into the parser. Those values alter
how notes are tokenized, but they aren't stored within a track's tokens. A
slightly counter-intuitive effect caused by those tokens is that modifications
(e.g., to the octave) done at the end of a loop will be ignored when the song
jumps back to its start.

* **Track tokens:** Modifies how notes are played. Those token may mainly affect
a track's instrument, but their effect is permanent. This means that if a song
repeats, care must be taken to make sure that the playing instrument is reloaded
as soon as it goes back to the start.

* **Flow tokens:** Those are used by the compiler to jump to another position in
the track. Currently, there are only two tokens on this category: the repeat
token (that marks the position within the track where it should continue, after
finishing playing it) and the loop token (that marks the number of times and the
segment that should be played). However, 'coda' and 'dal segno' tokens may be
added later.

* **Note tokens:** The note to be played and its duration.

Different from instruments, tracks aren't immutable. The compiler may operate on
the track itself in a "non-destructive" way. Usually, it will simply modify flow
tokens to count how many iterations should be done.

### Macros

c_synth macros are really similar to C macros. A macro defines sequences of
tokens that shall be output whenever they it's parsed. Different from an
instrument, a macro may be used to ease loading an instrument and playing a few
notes with it.

This feature can be highly desired for percussion tracks, since they are usually
defined by "single tone instruments" (e.g., snare, cymbal, tones, hi-hat) which
are achieved by playing a specific note with specifics configurations.

Different from instruments, macros are temporary and only last until the parsing
of the current track is complete.


## Persistent memory

During initialization, some memory must be reserved for objects. It will be used
to store songs and instruments throughout the synthesizer's execution. Also, for
lack of better place, macros (which are temporary and only exist while a single
song is rendered) are stored inside this memory.

Its important to note that the synthesizer will search this region to check if a
given object (usually an instrument) has already been loaded/exists. Also, the
offline tool [ INSERT TOOL NAME ] can be used to determine how much memory is
required for parsing a list of songs.

The persistent memory is divided into the following sub-regions:

### INSTRUMENT TABLE

The language specifies a format to declare and load instruments into a track.
Those are configurations for track's envelope, describing its initial and final
amplitude, the waver form and so on.

Instruments can either be loaded before hand (e.g., in a separated file) or per
song. Either way, they will all be stored into this table, in a global scope.
This results in a restriction: no two songs may define the same instrument. One
may define a file as a dependency for multiple songs, and define all instruments
into this single location.

After loading instruments into this table, they became immutable. However, each
track has its own instrument which may be modified on execution time (i.e.,
during the compilation process). This allows a single track to load different
instruments on different parts of a song, and also allows it to modify a
previous loaded instrument into a new one.

### SONG TABLE

TODO

