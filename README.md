# Bartimaeus

**A free, open-source pro audio visualizer that runs in your browser.**
One HTML file. No install, no account, nothing leaves your computer.

> **Beta software.** Bartimaeus is still in development, so some features may not work fully yet. Export anything you want to keep, and please report problems you find.

See your sound like a pro: levels, loudness, spectrum, spectrogram, oscilloscope, stereo, tuner and more, live, from anything your computer plays. Record what you hear bit-perfect, then tag, trim and arrange it.

![Bartimaeus meters](docs/screenshots/meters.png)

## Quick start
1. Download this repo and open **`index.html`** in **Brave**, Chrome or Edge.
2. Pick a source: **File**, **Input** (mic, interface or BlackHole) or **Tab**.
3. Watch the meters. Press **● Rec** to record.
4. Stuck? Press **? Help**, or hover over anything.

## Brave (recommended)
Two one-time steps:
- **Export folder:** enable `brave://flags/#file-system-access-api` and relaunch Brave.
- **Computer sound:** use BlackHole (below). Brave's tab sharing is limited.

## Record your computer's sound (cleanest)
**Mac:** install [BlackHole 2ch](https://existential.audio/blackhole/). In **Audio MIDI Setup**, create a **Multi-Output Device** with your speakers + BlackHole and make it the Mac's output. Then pick **⟲ Loopback: BlackHole** under **Input**.
**Audio interface with loopback:** pick it under **Input**. If it has more than 2 channels, choose the loopback pair in the **Ch** menu.
**Windows:** VB-Cable. **Linux / Raspberry Pi:** the "Monitor of …" input.

For a bit-perfect copy: leave **Gain at 0 dB**, set your player to 100% and turn off its EQ and volume normalization.

## Using it
**Meters:** show or hide them under **Meters ▾**. Each graph has two corner icons: **⤢** enlarges it (Esc shrinks it), **❄** freezes it.

**Spectrum:** shows 20 Hz – 20 kHz. Use the buttons to switch:
- **Log / Linear** axis
- **Hz / Notes** labels
- **Rotate**
- **♪ Tone**: click and drag to play a note. Left-right sets pitch, up-down sets volume. Pick the waveform from the menu next to it.

**Producer tools:**
- **Ref** (Spectrum): load a song you love. The dashed line is its tone, solid is yours. **A/B** switches between them, level-matched.
- **Mono check** (Stereo): hear your mix in mono.
- **Stereo by frequency:** keep the bass near +1 (mono).
- **Tuner:** green means in tune.
- **PLR / PSR** (Levels): under about 7 means over-compressed.

**Recording:** type a name, then press **● Rec** and **■ Stop**. **Save clip** grabs the last 1–5 minutes. Everything goes to the **Library**.

**Library:**
- Click a cell to edit tags. Drop artwork into the Art column.
- Click a waveform to play from that spot.
- Export to a folder you pick once.
- **Quality check** proves a recording matches the original.

**Editor:** open a track with **Edit**. Drag to select, then Trim, Cut, Fade or Normalize. Press **→ DAW** to send the selection to a project.

**DAW:** each project has its own sounds. Drag them onto tracks, arrange them, then mix down to the Library.

**Image → sound** (Spectrogram): turns a picture into sound that draws itself on the Spectrogram.

![Reference compare](docs/screenshots/reference.png)
![Library](docs/screenshots/library.png)
![Editor](docs/screenshots/editor.png)
![DAW](docs/screenshots/daw.png)

## Good to know
- **Exports are WAV only.** 32-bit float is the default; 24-bit plays on every DJ player. Tags are written as ID3v2.3, with artwork.
- **Recordings live in your browser's storage.** They survive crashes, but clearing site data deletes them, so export what you want to keep.
- **Help → Reset settings** brings back the defaults.
- **Loudness** follows ITU BS.1770 / EBU R128, but the meters aren't certified.

Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License
[GPL-3.0](LICENSE): free to use, change and share. Changed versions you share must stay open source.
