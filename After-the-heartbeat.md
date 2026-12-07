# After the heartbeat

These were the small changes after the first major motion checkpoint. None of them needed to make the ring louder.

- **Give the numbers a home.** All 48 frequency markers sit in one muted purple-gray row just inside the rim. Their centers use compact notation such as 48, 1.2k, and 15k. The two-line **Hertz / (Hz)** legend stays centered and still.
- **Give the text room to move.** We checked the visible edges of the characters at full travel, including when the rim contracted. The labels keep their own resting circle and share a bounded pull with their neighbors. The rim does not drag them.
- **Read the build at a glance.** The footer shows the source and executable sizes, the version, and a local machine label. If the name already contains a device word like Laptop or MacBook, we don’t append it again. It is a label, not automatic hardware detection.
- **Read the source on its own.** The comments explain what each include does, how the audio reaches the FFT, and why the motion and spacing math works. The version marker is **v0.0.9**.

## Before shipping a Windows executable

The current checkpoint is source-only. **Wait until distribution to pay for signing.** When we’re ready to ship, set up [Microsoft Azure Artifact Signing Basic](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart) with a verified **Public Trust** profile. Review the certificate subject, sign and timestamp the final Release EXE, verify the signature, and test that exact file with Smart App Control enabled before uploading it.

[Back to the first checkpoint](Home) · [Build instructions](https://github.com/tejas-adg/Afterglow#readme-ov-file)