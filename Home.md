# The night the ring found a heartbeat

*An Afterglow dev diary · December 7, 2026*

It started with Overmono playing through the TV and a simple question: could we build our own visualizer? Not another stack of bars. A ring that looked as if it was listening.

First we gave it ears. Afterglow tapped the same digital mix Windows was sending to the speakers. No microphone, no special playlist. A small C++ program turned that signal into 48 bands and painted gold rays around a pink rim. Seeing the first ring answer a bass note was enough to keep us there.

Then we started looking closer. The rays grew broad at the base and tapered to smooth tips. Quiet bands had a soft crown; strong ones sharpened. The pink rim got a little give. One bass hit made it rebound like a woofer, and a long one made the wobble grow, then settle into a ceiling. A wedge at its peak could tug the whole circle into a slight oval.

The last detail was easy to miss from the couch. The frequency labels had their own motion, but they still felt separate. At the seam, **48 Hz** and **15 kHz** are miles apart in pitch and right beside each other on the screen. Why did one look nailed down when the other moved? We let each label pass part of its motion to the next. One pixel became 0.75, then about 0.56. The tug carried around the seam without making the neighboring wedge light up.

That was the first major checkpoint. It looked like a heartbeat: not because we drew one, but because a tiny motion had a consequence somewhere else. It was the first little piece of the kind of worlds we want to make in *Somewhere in Motion* and *Project: No Recourse*.

**Next:** [After the heartbeat](After-the-heartbeat) records the small refinements and the checklist before anyone downloads a Windows build.

[Build from source](https://github.com/tejas-adg/Afterglow#readme-ov-file)