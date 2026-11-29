# Bartimaeus

**A free, open-source pro audio visualizer that runs in your browser.**
One HTML file. No install, no account, no network, no tracking. Everything stays on your computer.

**The main point is seeing your sound like a pro.** Bartimaeus is a free alternative to paid meter apps. You get studio-grade meters in one window, live:
- **Levels and loudness:** true peak, LUFS, LRA and PLR/PSR.
- **Frequency:** spectrum and spectrogram, with a reference track overlay.
- **Shape and stereo:** waveform, oscilloscope, stereo field, stereo by frequency.
- **Pitch:** a tuner.

Point it at anything your computer plays, your DAW, a mic or a file.

Everything else supports that: record what you're watching bit-perfect, tag and trim it in the Library and Editor, and sketch ideas in the mini DAW. It's simple enough for anyone, and every control has in-app help and hover tips.

![Meters: levels, spectrum with a reference track, spectrogram, oscilloscope, stereo, tuner](docs/screenshots/meters.png)

## Quick start

1. Download or clone this repo.
2. Double-click **`index.html`** and open it in **Brave** (recommended, see below), **Chrome** or **Edge**.
3. Pick a source (**File**, **Input**, **Tab / system audio** or **Loopback…**) and watch the meters. Press **● Rec** to record.
4. Press **? Help** (or H) any time. Hover tips are on: point at anything to see what it does.

**Run it from GitHub Pages:** in your repo go to **Settings → Pages → Deploy from a branch → `main` / root**. The app will be live at `https://<your-username>.github.io/<repo-name>/`. It still runs 100% in the visitor's browser.

## Recommended browser: Brave
Bartimaeus is built for privacy, and Brave is a privacy-first browser built on Chrome's engine, so everything works. Do these two one-time steps:

1. **Export folder:** open `brave://flags/#file-system-access-api`, set it to **Enabled** and relaunch Brave. You can then pick an export folder once and every export saves straight there. Without this, exports go to your Downloads folder, which still works.
2. **Recording your computer's sound:** Brave's tab/system audio sharing is limited, so use **Loopback…** with BlackHole (Mac), or your audio interface's loopback. It's the cleanest way anyway: a straight digital copy.

The first time you pick an input, allow the microphone prompt; that's how browsers give access to any audio input, including BlackHole. Brave Shields don't affect Bartimaeus: it never goes online.

## Recording quality: what "bit-perfect" means here
- Bartimaeus records **WAV**, never MP3. Recording a 320 kbps stream gives you an exact copy of what your player outputs. Nothing more is lost, but nothing MP3 already threw away can come back.
- **Tested:** a simulated loopback device, recorded while the screen was busy (panels enlarged, screens switched, the page frozen for 250 ms at a time). Result: **zero dropped samples** and every sample identical to the source.
- **The one limit:** on some systems the browser hands web apps 16-bit audio from inputs. 16-bit (96 dB of range) is far cleaner than any 320 kbps MP3, so for MP3/AAC sources it makes no difference. For **24-bit hi-res sources**, a desktop recorder like Audacity can capture the extra bits if you need them.
- **Check your own setup:** play a WAV through your loopback, record it, then run **Library → Quality check**. It tells you if your chain is bit-perfect, and if not, why.

## What it does

| | |
|---|---|
| **Visualizer (the core)** | Levels (peak, true peak, RMS, LUFS M/S/I, LRA, PLR/PSR, correlation), loudness history, 3-band waveform, spectrum, spectrogram, oscilloscope, stereo, stereo by frequency, tuner |
| **Producer tools** | Reference track with level-matched A/B, mono check, "is my bass mono?", dynamics, tuner |
| **Recording** | Bit-perfect capture (verified by the built-in Quality check), crash-safe, Save clip of the last 1–5 minutes |
| **Library** | Rekordbox-style list with zoomable 3-band waveforms, ID3v2 tags, album art, Kid3-style tag/file-name tools |
| **Editor** | Trim, cut, fade, normalize, gain, undo; export WAV 16/24/32-bit float |
| **DAW** | Projects with their own sounds, tracks, drag/shorten/cut/duplicate, mixdown back to the Library |
| **Fun** | ♪ Tone generator you play on the Spectrum (sine, square, saw, triangle); Image → sound (draw a picture on the Spectrogram) |

### Reference track and A/B
Click **Ref** on the Spectrum and load a song you love. Its average tone shows as a **dashed line**, turned to the same loudness as yours. Your own average is the **solid line**. Where yours sits lower, your mix is missing that range. **A/B** switches what you hear, level-matched, and your own track picks up where it left off.

![Reference compare on the Spectrum](docs/screenshots/reference.png)

### Stereo by frequency, Mono check, Tuner, PLR/PSR
- **Stereo by frequency**: is each range mono (+1), wide (0) or out of phase (red)? Bass below 120 Hz should stay near +1, or it can vanish on phones and club systems.
- **Mono check** (Stereo panel): hear left + right summed. Anything that gets quieter or disappears has a phase problem.
- **Tuner**: the note and how many cents sharp or flat it is. Green = in tune.
- **PLR / PSR** (Levels): how far the peaks stick out above the loudness. Under about 7 = squashed.

### Library, Editor, DAW
![Library](docs/screenshots/library.png)
![Editor](docs/screenshots/editor.png)
![DAW](docs/screenshots/daw.png)

## Meters
Show or hide any meter from **Meters ▾**. Click the tiny **⤢** icon in a meter's corner to enlarge it (**Esc** shrinks it back), or the **❄** icon to freeze just that graph.
Spectrum and Spectrogram cover exactly the range of human hearing, 20 Hz – 20 kHz. Spectrum: Mid, L/R or Mid/Side; Log or Linear frequency axis; rotate it to line up with the Spectrogram; scale in Hz, Notes or Hz + Notes; note names as ABC or Do Re Mi.
Oscilloscope: 5–500 ms window (200 ms default) and Freeze. Stereo: Scaled, Linear, Lissajous (mixing-meter orientation, mono = vertical).

## Sources
- **Input**: mic or audio interface.
- **Tab / system audio**: pick a tab ("Share tab audio" on), or "Entire screen" + "Share system audio" for everything.
- **File**: or drag an audio file onto the page.

## Cleanest capture of your Mac's master (digital loopback, before the DAC)
Click **Loopback…** in the app: it checks for BlackHole, gives you a one-click **Use BlackHole**, and shows these steps.

1. Install **BlackHole 2ch** (free, open source): https://existential.audio/blackhole/
2. Open **Audio MIDI Setup** > **+** > **Create Multi-Output Device**. Tick your speakers/headphones **and** BlackHole 2ch.
   Set the Multi-Output, BlackHole and your speakers to the **same sample rate as your music** (usually 44.1 kHz).
3. System Settings > Sound > Output: pick the **Multi-Output Device**. You still hear everything.
4. In Bartimaeus click **Input** and pick **⟲ Loopback: BlackHole 2ch** (loopback devices are listed first).
   Pick it first after opening the page, so the engine starts at BlackHole's rate and nothing is resampled.
5. For a bit-clean copy: player volume at 100%, and turn off Sound Check / volume normalization / EQ in your player.
6. Export as 24-bit WAV. A 16-bit source lands exactly on 24-bit values, so nothing is changed.

**Audio interface with loopback (best option if you have one):** set your Mac's Sound output to the interface,
turn on Loopback in the interface's control app, then pick the interface under **Input**. If it has more than 2 channels,
a **Ch** menu appears: pick the pair the loopback lives on (often 3-4). If only Ch 1-2 appear, route the loopback onto inputs 1-2
in the interface's control app.

Windows: VB-Cable (or "Stereo Mix") works the same way. Linux: pick the "Monitor of …" source.

## Gain
- **Gain slider (top bar)**: changes the live input level for the meters and anything you record (-24 to +24 dB). Double-click resets to 0 dB.
  Leave it at **0 dB for a bit-clean capture**.
- **Editor > Apply gain**: changes a selection (or the whole track) by any number of dB after recording. Library copies are 32-bit float, so this loses nothing.
  If the new peak goes over 0 dBFS you'll get a warning: undo, or export as 32-bit float.

## Recording
1. Type a name in the **Name this file** box (you can type it while recording).
2. **● Rec** starts. **■ Stop** saves it to the **Library**. Nothing else changes.
3. **Save clip** (or `C`, or Enter in the name box) saves the last 1:00–5:00 (15 s steps, default 3:00) to the Library. Export from the Library when you're ready.

## Library
Click any Title/Artist/Album/Genre cell to edit it. Drop or paste album art into the Art column.
Right-click the column header to show/hide columns (File name, Year, Comment…).
**Tags from file name** / **File name from tags** work like Kid3 (pattern `{artist} - {title}`); **auto-tag** does it for new recordings. Imports keep their existing tags and cover art.

Rekordbox-style table with tags and big waveforms: **3-Band** (blue lows, amber mids, white highs) or **Colour**.
Zoom a row with pinch or Ctrl/Cmd+scroll, move with Shift+scroll, double-click to fit.
Click anywhere on a waveform to play from that spot. Only one track plays at a time. Space pauses.
Sort by any column, search, import audio files.
Pick an **export folder** once (button next to the export buttons); every export saves there with no prompts. Existing files are never overwritten.
Brave blocks this by default: enable `brave://flags/#file-system-access-api`, or set Brave's download folder and turn off "Ask where to save each file".

## Editor
Open a track with **Edit**. Drag to select, scroll to zoom, then Trim, Cut, Fade in/out, Normalize (-0.3 dBFS), Undo.
Fill in the tags and **Save** or **Export WAV**.

## Quality check
In the Library, **Quality check** compares a recording with the original file (use a WAV): it reports **bit-perfect**, a volume change, a sample-rate change, or other differences, with the fix.

## Export format
WAV only. **32-bit float** (the highest quality, an exact copy) is the default.
24-bit sounds identical and plays on every DJ player and CDJ; 16-bit (with TPDF dither) is there if something requires it.
Library copies are kept as 32-bit float internally, so editing never loses quality.
Tags are written as **ID3v2.3 only** (Kid3's "Tag 2"), with album art. No other metadata, nothing auto-filled.

## Safety & settings
- Recordings are written to storage every 3 s while recording and recovered after a crash.
- Unsaved Editor changes come back as a draft. Settings are remembered.
- **Help → Reset settings** returns to the clean-capture defaults (Gain 0 dB, WAV 32-bit float, clip 3:00).
- The **Light / Dark** button switches themes.

## Notes
- Recordings are stored in this browser's storage. Clearing site data for local files deletes them, so export anything you want to keep.
- Loudness readings follow ITU BS.1770 / EBU R128 closely but aren't certified.

## Changelog
- **v2.6.7**: ♪ Tone waveform menu: Sine, Square, Saw, Triangle (alias-free); the fundamental still lands on the cursor. Fix: no ghost of old sound on the meters when you come back to the window.
- **v2.6.6**: Spectrum axis ends labelled 20 and 20k (exactly the range of human hearing).
- **v2.6.5**: Hover tips on by default. README: Brave setup and a recording-quality section.
- **v2.6.4**: Log / Linear frequency axis for the Spectrum and Spectrogram (one switch for both, so they stay lined up).
- **v2.6.3**: Every graph has a tiny ❄ Freeze icon in its corner; it stops just that picture while measuring and history carry on. Hover still works on a frozen Spectrum. Library: Image → sound results get their own Image sounds tab. Fix: Spectrum no longer blank after switching light/dark.
- **v2.6.2**: Image → sound fills the whole Spectrogram by default (20 Hz – 20 kHz); Lowest / Highest still adjustable. Not mirrored when scrolling left to right; made at -6 dBFS so the meters stay out of the red.
- **v2.6.1**: Stereo by frequency is now a slim strip under the Stereo meter.
- **v2.6.0**: Producer tools: Reference track with level-matched A/B and an average-tone overlay on the Spectrum; Stereo by frequency; Tuner; Mono check; PLR / PSR dynamics in Levels. Repo package: GPL-3.0 license, screenshots.
- **v2.5.3**: ♪ Tone: up-down sets the volume, so the tone peaks right where your cursor is (max -3 dBFS). Spectrogram scrolls left to right by default.
- **v2.5.2**: Scale button has a third option, Hz + Notes: Hz on the bottom, notes along the top (Spectrogram and rotated Spectrum: notes on the other side).
- **v2.5.1**: Note scale labels never overlap: every note when there is room, otherwise C D E G A, then C E G, then just C.
- **v2.5.0**: Every meter has a tiny enlarge icon in its top-left corner (replaces double-click). Esc shrinks it back.
- **v2.4.1**: Lissajous is now rotated like a mixing meter: mono is a vertical line, stereo width spreads sideways, out-of-phase goes horizontal.
- **v2.4.0**: Spectrum: ♪ Tone button plays and sweeps a note anywhere (even while audio plays); Scale toggle shows Hz or every musical note; note names as ABC or Do Re Mi. Image → sound: turns a picture into audio that draws it on the Spectrogram. Oscilloscope goes up to 500 ms (200 ms default).
- **v2.3.0**: Quality check: proves whether a recording is a bit-perfect copy of the original, and explains any difference. Recording runs on the audio thread (no dropouts when the screen is busy). Spectrum: hover for frequency/note, click and drag for a test tone.
- **v2.2.0**: DAW projects, each with its own sounds. Send a whole recording from the Library (→ DAW) or a highlighted part from the Editor (→ DAW project).
- **v2.1.0**: Simple mode removed: the full app is always shown. "Studio" renamed to DAW.
- **v2.0.1**: auto-tag now sits with the name and Art box, before the mini player.
- **v2.0.0**: Mini player always visible in the top bar, with album art and file name, and it keeps your last song (even after restarting). Simple mode (default) with plain words and a friendly level meter; Pro mode shows every graph and setting. New "Make a song" studio: drag recordings onto tracks, move, shorten, cut, copy, set each track's volume, then Save my song into your Library. Louder / Quieter buttons in the Editor.
- **v1.13.1**: Hover any Levels number (PEAK, MAX, TP MAX, RMS, LUFS, LRA, CORR) or bar to see what it means and what a good value is.
- **v1.13.0**: Mini player next to the name field: when a track is playing on another screen you can play/pause, stop and click its waveform to jump anywhere.
- **v1.12.1**: BPM and Key removed for now (not shown, not imported, not written to exports).
- **v1.12.0**: Export folder: pick it once and every export saves straight there. Remembered between sessions. Falls back to Downloads in browsers that block it (Brave by default).
- **v1.11.0**: Shorter Help. Right-click the Library column headers to show/hide fields (Year, Comment, File name…). New File name column. Kid3-style "File name from tags" and "Tags from file name". Importing reads existing tags and cover art (WAV ID3/INFO, MP3 ID3). Exports are named by File name. Editor Save button turns red while you have unsaved changes.
- **v1.10.2**: Expanding/shrinking a graph (double-click) never clears the Waveform or Spectrogram. Both keep their history and keep filling in while you are on another screen.
- **v1.10.1**: Fix: Waveform and Spectrogram keep their picture when switching light/dark, resizing the window, changing screens or flipping scroll direction. Paused meters stay visible after a theme switch.
- **v1.10.0**: Oscilloscope: time window 5–100 ms, Freeze button, millisecond scale. Slimmer Waveform (¼ height). Spectrogram scroll direction button.
- **v1.9.0**: Light/dark mode. Reset settings to defaults; all settings remembered. Edit tags right in the Library. Tags from title (Kid3 style) + auto-tag. Album art column, art slot next to the name, art in the Editor. Exports write ID3v2 only (no other tags, no auto year). Crash-safe: recordings save while recording, unsaved edits and your last screen come back after a crash.
- **v1.8.0**: Help guide (? button or H), Hover tips mode, styled gain box. Save clip: 1:00–5:00 in 15 s steps, default 3:00. Editor keeps your zoom after cuts. Esc always closes Help. Default export is now 32-bit float.
- **v1.7.0**: Rotate the Spectrum so it lines up with the Spectrogram, with 0 dB on the left or right. Spectrum controls are now buttons on the panel.
- **v1.6.0**: Recording time ruler in the Waveform from the moment you hit Rec. Frequency scale on the Spectrogram.
- **v1.5.0**: Loopback… panel: detects BlackHole, one-click Use BlackHole, built-in setup guide.
- **v1.4.1**: Save clip goes to the Library only. Version number + what's new.
- **v1.4.0**: Channel picker for audio interfaces with loopback (e.g. Ch 3-4).
- **v1.3.0**: Input gain slider. Apply gain (dB) in the Editor.
- **v1.2.0**: 3-Band waveforms (Rekordbox style). Zoomable Library waveforms.
- **v1.1.0**: Loopback devices listed first, sample-rate matching, bit-exact 24-bit export.
- **v1.0.0**: Renamed Bartimaeus. Name field, Library, Editor, ID3 tags, export to folder.
- **v0.3.1**: Clear error messages when capture is blocked.
- **v0.3.0**: Show/hide meters, 60 s clip buffer, recording, WAV export.
- **v0.2.0**: Full meter set: waveform, loudness history, true peak, LRA, stereo modes.
- **v0.1.0**: First version: levels, spectrum, spectrogram, scope, stereo.


## Privacy
Nothing leaves your computer. Recordings, the library, projects and settings are stored in your browser (IndexedDB / localStorage). There is no server, no analytics and no network access.

## License
**GPL-3.0**: see [LICENSE](LICENSE). You may use, study, change and share Bartimaeus. If you share a changed version, it must stay open source under the same license.
