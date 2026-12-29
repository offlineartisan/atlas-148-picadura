# atlas-148-picadura

**Acid grid** · Program acid bass with accents, locks and slides.

![Atlas 148 Acid grid CLAP editor with Seed, Octaves, Slide and Accent controls](docs/screenshot.png)

[More in Drums and beats](https://github.com/offlineartisan/gedk-atlas#drums-and-beats) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [piducancore/picadura](https://github.com/piducancore/picadura) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 64-step generative acid-line MIDI sequencer in Rust with `TRUCE` + Slint UI

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-148-picadura/releases) page:

- **Linux (`x86_64`)**: `atlas-148-picadura-linux-x86_64.clap.tar.gz` — extract `atlas-148-picadura.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-148-picadura-macos-arm64.clap.tar.gz` — extract `atlas-148-picadura.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=148 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_148_picadura.so` to `atlas-148-picadura.clap`.
On macOS, package `target/release/libatlas_148_picadura.dylib` into `atlas-148-picadura.clap/Contents/MacOS/atlas-148-picadura`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
