# Technical Case Study

## Context

Draw To Music lets people make something musical without knowing notation.

## Goal

Make drawing and hearing feel like one action.

## Approach

Keep the music model, synthesis and file formats in plain Dart, and keep the canvas as a view on top.

## Key decisions

- **Turning strokes into musical events.** a domain layer maps the grid to notes and voices, independent of the canvas widgets.
- **Writing audio files without a heavy library.** small purpose-built writers produce Standard MIDI File (format 1) and PCM16 WAV data, with a mixdown step.
- **Responsive playback.** sounds are synthesised into a shared sound bank and played through the SoLoud engine.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | flutter_riverpod |
| Audio | flutter_soloud, custom synth |
| Storage | sqflite |
| Services | Firebase (App Check, Remote Config), ad mediation |
