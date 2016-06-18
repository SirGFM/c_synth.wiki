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

