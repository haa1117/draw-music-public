<div align="center">

<img src="assets/branding/app-icon.webp" alt="Draw To Music: Drawing Sounds icon" width="110" />

# Draw To Music: Drawing Sounds

**Draw on a grid and hear the drawing played back: every colour is a different sound.**

**Android**<br/>
Flutter · Dart · SoLoud · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/screenshots/draw-music-sketch.webp" width="230" alt="Store graphic of a drawing on the music grid" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/draw-music-colour-sounds.webp" width="230" alt="Store graphic showing the sound picker" />
<br/><sub>Google Play listing artwork.</sub>

</div>

---

## Get the App

<p>
  <a href="https://play.google.com/store/apps/details?id=co.fwglobal.drawmusic"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Draw To Music](https://futurewatch.co/contact?type=product&ref=draw-music) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | A drawing canvas that plays as music |
| **Platform** | Android |
| **Sounds** | 12, from one synthesis engine |
| **Storage** | On-device library |
| **Tests** | 30 Dart test files |

## Product Showcase

Screenshots are the graphics from the app's Google Play listing.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/draw-music-sketch.webp" width="200" alt="Store graphic of a drawing on the music grid"/><br/><sub><b>Sketch</b><br/>Lines become notes</sub></td>
    <td align="center"><img src="assets/screenshots/draw-music-colour-sounds.webp" width="200" alt="Store graphic showing the sound picker"/><br/><sub><b>Colour sounds</b><br/>One sound per colour</sub></td>
    <td align="center"><img src="assets/screenshots/draw-music-export.webp" width="200" alt="Store graphic of playback and export"/><br/><sub><b>Play and export</b><br/>Keep the result</sub></td>
    <td align="center"><img src="assets/screenshots/draw-music-templates.webp" width="200" alt="Store graphic of drawing templates"/><br/><sub><b>Templates</b><br/>Starting points</sub></td>
  </tr>
</table>

## Key Features

- **Drawing as composition.** Position and colour decide what plays.
- **Playback controls.** Play, stop, loop and tempo.
- **Templates and explore.** Ready-made drawings to start from.
- **Library.** Saved drawings stay on the device.
- **Export.** Take the music out of the app.

## Engineering Highlights

### Turning strokes into musical events
- **Problem:** free drawing is continuous; music needs discrete notes and timing.
- **Approach:** a domain layer maps the grid to notes and voices, independent of the canvas widgets.
- **Outcome:** the same drawing always plays the same way.

### Writing audio files without a heavy library
- **Problem:** exporting needs standard files that other apps can open.
- **Approach:** small purpose-built writers produce Standard MIDI File (format 1) and PCM16 WAV data, with a mixdown step.
- **Outcome:** export works offline with no conversion service.

### Responsive playback
- **Problem:** a drawing app feels broken if sound lags the line.
- **Approach:** sounds are synthesised into a shared sound bank and played through the SoLoud engine.
- **Outcome:** low-latency playback while drawing.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Draw To Music: Drawing Sounds system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Editor"]
        N0_1["Explore"]
        N0_2["Library"]
        N0_3["Export"]
    end
    subgraph L1["Domain"]
        N1_0["Music model"]
        N1_1["Synth"]
        N1_2["MIDI and WAV"]
    end
    subgraph L2["Data"]
        N2_0["sqflite"]
        N2_1["Repositories"]
    end
    subgraph L3["Services"]
        N3_0["SoLoud audio"]
        N3_1["Firebase"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | flutter_riverpod |
| Audio | flutter_soloud, custom synth |
| Storage | sqflite |
| Services | Firebase (App Check, Remote Config), ad mediation |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
