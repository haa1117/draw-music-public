# Architecture

The editor writes to a music model; synthesis, playback and export read from it.

![System overview](../assets/diagrams/system-overview.svg)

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

## Layers

| Layer | Parts |
|---|---|
| Screens | Editor, Explore, Library, Export |
| Domain | Music model, Synth, MIDI and WAV |
| Data | sqflite, Repositories |
| Services | SoLoud audio, Firebase |

## Main flow

1. The user draws on the grid and picks colours.
2. Strokes become notes with voices.
3. Playback renders them through the sound engine.
4. The drawing is saved locally or exported.

The labels here are conceptual. They do not reproduce production identifiers.
