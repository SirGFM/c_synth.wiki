c_synth is a software synthesizer written in C. This library, when complete, will
be able to compile songs, render them into memory (either per track or as a single
track) and stream the song as requested by the user.

The language used is based on the
[Macro Music Language](https://en.wikipedia.org/wiki/Music_Macro_Language) used by
[SiON](https://sites.google.com/site/sioncenter/), an ActionScript3 software
synthesizer library.

The library is still under development. It's still missing a "noise" wave (useful
for percussion) and it can only render individual tracks. The current
[master](https://github.com/SirGFM/c_synth) is quite old, and most of its features
has already been refactored into the
[devel](https://github.com/SirGFM/c_synth/tree/devel) branch.