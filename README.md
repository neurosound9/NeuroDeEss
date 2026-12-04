# NeuroDeEss

A split-band de-esser (VST3) that does not color the sound: the audio path only subtracts a controlled band. Free, non-commercial, part of the Neuro plugin family.

![NeuroDeEss](NeuroDeEss-screenshot.png)

## Features

- Dynamic bell cut with an exact 0 dB center: the rest of the spectrum is not touched, and with no reduction the output is bit-identical to the input.
- **FREQUENCY** 2 to 16 kHz, **Q** 0.3 to 5, **THRESHOLD**, **RATIO**, **KNEE**, **ATTACK**, **RELEASE** and **RANGE** (maximum reduction up to 24 dB).
- **LISTEN** plays the detector band so you can set frequency and Q by ear.
- **LOOKAHEAD** OFF / 1 / 2 / 3 ms, reported to the host.
- Live graph of the maximum and current cut, 6-second gain-reduction history, drag the graph to change the frequency.
- Resizable window. There is also a small hidden surprise.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroDeEss-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroDeEss.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
