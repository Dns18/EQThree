# EQ3 – 3-Band Equalizer Plugin

A 3-band equalizer audio plugin written in C++ with the [JUCE](https://juce.com/) framework.

I built it as my BSc thesis project in Computer Science at the University of Debrecen, Faculty of Informatics (2026).

## About

EQ3 runs inside a digital audio workstation (DAW) and shapes the sound of a track in three separate frequency bands. I make music myself, so I wanted to understand how an equalizer works from the inside: the filter maths, the real-time audio processing and the user interface.

## Features

- Three equalizer bands, each with its own controls
- Biquad (second-order IIR) filters
- Custom graphical interface with a separate panel for each band

## How it works

| Part | Role |
|---|---|
| `EQ3AudioProcessor` | Receives audio from the DAW and passes it through the bands |
| `EQBand.h` | The biquad filter used by each band |
| `PluginEditor` | The plugin window |
| `BandPanel` | The controls of a single band |

Each biquad filter calculates its output from the current input sample, the two previous inputs and the two previous outputs:

```
y[n] = b0·x[n] + b1·x[n-1] + b2·x[n-2] - a1·y[n-1] - a2·y[n-2]
```

The coefficients (`a`, `b`) determine which frequencies are boosted or cut.

## Build

Requirements: JUCE and a C++ compiler.

**Projucer**

1. Open the `.jucer` file in Projucer.
2. Select your exporter and click *Save and Open in IDE*.
3. Build the project in Release mode.

**CMake**

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Then copy the built plugin to your plugin folder and rescan plugins in your DAW.

## Tech stack

C++ · JUCE · Digital signal processing

## Author

**Dénes Győri** – [@Dns18](https://github.com/Dns18)
