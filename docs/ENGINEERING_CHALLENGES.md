# Engineering Challenges

## 1. Turning strokes into musical events

**Problem:** free drawing is continuous; music needs discrete notes and timing.

**Approach:** a domain layer maps the grid to notes and voices, independent of the canvas widgets.

**Trade-off:** the grid limits precision in exchange for predictable results.

**Outcome:** the same drawing always plays the same way.

## 2. Writing audio files without a heavy library

**Problem:** exporting needs standard files that other apps can open.

**Approach:** small purpose-built writers produce Standard MIDI File (format 1) and PCM16 WAV data, with a mixdown step.

**Trade-off:** only the formats that are needed are supported.

**Outcome:** export works offline with no conversion service.

## 3. Responsive playback

**Problem:** a drawing app feels broken if sound lags the line.

**Approach:** sounds are synthesised into a shared sound bank and played through the SoLoud engine.

**Trade-off:** synthesised voices rather than large sampled instruments.

**Outcome:** low-latency playback while drawing.
