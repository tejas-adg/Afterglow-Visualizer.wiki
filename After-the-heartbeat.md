# After the heartbeat

These were the small changes after the first major motion checkpoint. None of them needed to make the ring louder.

- **Give the numbers a home.** All 48 frequency markers sit in one muted purple-gray row just inside the rim. Their centers use compact notation such as 48, 1.2k, and 15k. The two-line **Hertz / (Hz)** legend stays centered and still.
- **Give the text room to move.** We checked the visible edges of the characters at full travel, including when the rim contracted. The labels keep their own resting circle and share a bounded pull with their neighbors. The rim does not drag them.
- **Read the build at a glance.** The footer shows the source and executable sizes, the version, and a local machine label. If the name already contains a device word like Laptop or MacBook, we don’t append it again. It is a label, not automatic hardware detection.
- **Read the source on its own.** The comments explain what each include does, how the audio reaches the FFT, and why the motion and spacing math works. The version marker is **v0.0.9**.

## A title bar of our own

The stock white title bar is gone. A pink Newsreader Italic wordmark sits clear of the top and left edges, with minimize, maximize or restore, and close in their usual places. The buttons have no separate background. Hover and press change the glyph color, and keyboard focus gets a short underline. The Afterglow icon stays in the taskbar.

![Newsreader wordmark with inset from the window edges](https://github.com/user-attachments/assets/0d567972-b02b-4a9d-a0af-8e20d4de8c8c)

![Minimize, restore, and close glyphs without button backgrounds](https://github.com/user-attachments/assets/d8b43d0a-2496-4ebf-a43f-56d67d624023)

![Afterglow captured mid-song with active gold wedges and the custom title bar](https://github.com/user-attachments/assets/645f29a0-34b9-447c-84f6-d32658a190dc)

*Live 4K preview, with the local computer name masked. This is a later local build, not a change to the v0.0.9 source release.*

## Before shipping a Windows executable

The current checkpoint is source-only. **Wait until distribution to pay for signing.** When we’re ready to ship, set up [Microsoft Azure Artifact Signing Basic](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart) with a verified **Public Trust** profile. Review the certificate subject, sign and timestamp the final Release EXE, verify the signature, and test that exact file with Smart App Control enabled before uploading it.

[Back to the first checkpoint](Home) · [Build instructions](https://github.com/tejas-adg/Afterglow#readme-ov-file)

## The ring can read the room

The current [main-branch preview](https://github.com/tejas-adg/Afterglow/commit/db10ef1d61d5d9a4efb189a72e145ece6a9114d8) gives the title bar a pale-gold Newsreader wordmark and a quiet Manrope label. Double-click either word to open the repository. The window controls stay transparent, and the footer ends with System Audio.

A steady line over Hertz now displays the title the active media player publishes to Windows. It changed across two live track switches, cleared on pause, and returned on resume. It does not try to identify songs from the audio signal. The frequency labels take about 30% longer to settle, with the same 75% neighbor pull and no change to the pink rim.

![Live 4K Afterglow window with the updated title bar and active ring](https://github.com/user-attachments/assets/a0adf61a-827c-4417-ba35-14b08f7a1323)

![Detail of the live media title above the Hertz legend](https://github.com/user-attachments/assets/c8f0aaf1-22a5-443f-a03c-67222e437faf)

*Both frames are from the running Windows preview, with local details masked. These are main-branch changes, not a new release.*


## Curved wedge roots

Each wedge meets the outer edge of the solid pink stroke. The renderer samples the moving ellipse at both ends of the base and at its middle, then fits a quadratic curve through all three points. The base occupies 80% of its angular lane. Even at the seam between the highest and lowest bands, neighboring wedges have room to rise together.

![Live detail showing the pink rim meeting curved wedge bases with open gaps between bands](https://raw.githubusercontent.com/wiki/tejas-adg/Afterglow/curved-wedge-roots.png)

The image is a 430 × 480 crop from the approved running preview. The x64 Release spectrum, now-playing and wedge geometry tests passed. The geometry test checks adjacent paths at maximum oval stretch for quiet, single-peak, seam-pair and all-peak inputs at scene heights of 700 and 2160 DIPs. At 79 points across each base it checks fill membership 0.025 DIP to either side of the calculated edge.
[Source checkpoint](https://github.com/tejas-adg/Afterglow/commit/0d7edebdd7d28b1e3d644c6694ed719d714807fc)
