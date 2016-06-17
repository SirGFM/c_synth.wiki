## Overview

The following image describe the overall structure of the synthesizer:

[ IMAGE ]


## Persistent memory

After the synthesizer is initialized, it will reserve some of its memory for
storing the parsed objects. This information shall be kept for as long as the
parser is loaded and it's looked up when an unknown symbol is found during
parsing.

This area is divided into two "tables": the INSTRUMENT TABLE and the SONG TABLE.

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

