# atlas-066-stemgen-rt

**Stem balance** · Rebalance four frequency and attack groups.

![Atlas 066 Stem balance CLAP editor with Bass, Voice, Hits and Air controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [sweetspotsoundsystem/stemgen-rt](https://github.com/sweetspotsoundsystem/stemgen-rt) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Streaming 44.1 kHz real-time stem-separation plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-066-stemgen-rt/releases) page:

- **Linux (`x86_64`)**: `atlas-066-stemgen-rt-linux-x86_64.clap.tar.gz` — extract `atlas-066-stemgen-rt.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-066-stemgen-rt-macos-arm64.clap.tar.gz` — extract `atlas-066-stemgen-rt.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=66 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_066_stemgen_rt.so` to `atlas-066-stemgen-rt.clap`.
On macOS, package `target/release/libatlas_066_stemgen_rt.dylib` into `atlas-066-stemgen-rt.clap/Contents/MacOS/atlas-066-stemgen-rt`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
