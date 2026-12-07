# Afterglow Field Notes

**The music plays. The ring has a pulse.**

Afterglow is a native C++20 Windows visualizer. It listens to the default multimedia output through WASAPI loopback, not the microphone. The pink rim gives the bass some weight, and the gold wedges show where the frequencies are.

## What you’re looking at

- **48 gold wedges:** one per logarithmically spaced frequency band. The label is a rounded band center, not an exact tone detector.
- **Pink rim:** bass makes it swell and rebound. Strong sustained bass builds a larger wobble with diminishing gains. Near-peak wedges can stretch the rim into a slight oval.
- **Purple-gray labels:** each label moves separately from the pink rim. One label also tugs its neighbors: a 1 px move contributes 0.75 px one step away, about 0.56 px two steps away, then tapers. The circle wraps, so 48 Hz and 15 kHz can tug on each other without sharing audio energy.

## Read or build it

Start with the [README](https://github.com/tejas-adg/Afterglow#readme-ov-file) for build commands, then follow the reading map at the top of [main.cpp](https://github.com/tejas-adg/Afterglow/blob/main/main.cpp). Read [spectrum.h](https://github.com/tejas-adg/Afterglow/blob/main/spectrum.h) for the FFT and band edges, then [ring_motion.h](https://github.com/tejas-adg/Afterglow/blob/main/ring_motion.h) for the envelopes and rebound.

## Release status

**v0.0.9 is source-only.** There is no signed Windows installer or executable download yet. Before distributing an executable, we’ll sign and timestamp the Release build, verify its signature, and test it with Smart App Control enabled.
