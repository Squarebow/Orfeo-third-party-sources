# Orfeo third-party sources

The source code of the libraries shipped in Orfeo's Windows downloads, kept here so
it stays available from the same place as the app. Every archive is the unmodified
upstream source. Orfeo doesn't change any of these libraries.

Orfeo itself: https://github.com/Squarebow/Orfeo. Licenses and notices are in its
`THIRD_PARTY_LICENSES.md`, and in the app under Settings, Licenses.

| Archive | Shipped as | License |
|---|---|---|
| `fluidsynth-2.6.4.tar.gz` | `libfluidsynth-3.dll` (after Orfeo 2.0) | LGPL-2.1-or-later |
| `gcem-1.18-012ae73.tar.gz` | inside `libfluidsynth-3.dll` 2.6.4 | Apache-2.0 |
| `signalsmith-basics-012d2be.tar.gz` | inside `libfluidsynth-3.dll` 2.6.4 | MIT |
| `signalsmith-linear-0.3.1.tar.gz` | inside `libfluidsynth-3.dll` 2.6.4 | MIT |
| `signalsmith-dsp-1.7.1.tar.gz` | inside `libfluidsynth-3.dll` 2.6.4 | MIT |
| `signalsmith-hilbert-1.0.0.tar.gz` | inside `libfluidsynth-3.dll` 2.6.4 | 0BSD |
| `fluidsynth-2.5.7.tar.gz` | `libfluidsynth-3.dll` (up to Orfeo 2.0) | LGPL-2.1-or-later |
| `glib-2.26.1.tar.bz2` | `libglib-2.0-0.dll`, `libgobject-2.0-0.dll`, `libgthread-2.0-0.dll` (up to Orfeo 2.0) | LGPL-2.1-or-later |
| `gettext-0.18.1.1.tar.gz` | `libintl-8.dll` (up to Orfeo 2.0) | LGPL-2.1-or-later |
| `libsndfile-1.2.2.tar.xz` | `sndfile.dll` | LGPL-2.1-or-later |
| `mpg123-1.31.3.tar.bz2` | inside `sndfile.dll` | LGPL-2.1 |
| `lame-3.100.tar.gz` | inside `sndfile.dll`, and in the MP3 export | LGPL-2.0-or-later |
| `flac-1.4.2.tar.xz` | inside `sndfile.dll` | BSD-3-Clause |
| `opus-1.4.tar.gz` | inside `sndfile.dll` | BSD-3-Clause |
| `libvorbis-1.3.7.tar.xz` | inside `sndfile.dll` | BSD-3-Clause |
| `libogg-1.3.5.tar.xz` | inside `sndfile.dll` | BSD-3-Clause |
| `SDL3-3.2.10.tar.gz` | `SDL3.dll` | Zlib |
| `wasm-media-encoders-0.7.0.tar.gz` | MP3 export (LAME in WebAssembly) | MIT, with LAME under LGPL-2.0-or-later |

## How the libraries were built

The DLLs come unmodified from FluidSynth's official Windows packages:
[`fluidsynth-v2.6.4-win10-x64-cpp11.zip`](https://github.com/FluidSynth/fluidsynth/releases/tag/v2.6.4)
after Orfeo 2.0, and
[`fluidsynth-v2.5.7-win10-x64-glib.zip`](https://github.com/FluidSynth/fluidsynth/releases/tag/v2.5.7)
up to Orfeo 2.0. `sndfile.dll` and `SDL3.dll` are the same files in both.
Orfeo didn't compile them. `sndfile.dll` was built with vcpkg, which applies its own
small build patches: see https://github.com/microsoft/vcpkg/tree/master/ports.

The versions were read from the DLLs. libogg's isn't recorded there: 1.3.5 is the
version vcpkg provided alongside these libraries. gettext's runtime reports 0.18.1,
published as 0.18.1.1.

## Replacing a library

Put your own build, with the same file name, in `resources/native/fluidsynth/` of a
GitHub download of Orfeo. The Microsoft Store copy's folder is read-only.

`SHA256SUMS` lists a checksum for every archive.
