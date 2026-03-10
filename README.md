# vgmlib-js

Minimal Emscripten build of libvgm for VGM/VGZ playback in the browser. This repo contains the glue code and build scripts needed to produce `vgmplay-js.js` + `vgmplay-js.wasm` and a small demo (`index.html` + `game.js`).

## Contents
- `modules/libvgm` (git submodule)
- `src/vgmplay_minimal_glue.cpp`
- `files/yrw801.rom` (OPL4 sample ROM)
- `index.html` + `game.js` demo
- `build_and_export_lib.sh` build/export helper

## Prerequisites
- Emscripten SDK (`emcmake`, `emmake`, `em++` in PATH)
- Git

## Setup
```sh
cd /Volumes/EXT_SSD/AI/vgmlib-js

git submodule update --init --recursive
```

## Build
```sh
./build_and_export_lib.sh ./export
```

Artifacts are written to the destination directory:
- `vgmplay-js.js`
- `vgmplay-js.wasm`
- `vgmplay-js-glue-library.js`
- `vgmplay-audio-processor.js`
- `minizip-asm.min.js`
- `USAGE.md`

## Demo
Serve the folder with a local web server and open `index.html`:
```sh
python3 -m http.server 8080
```
Then open `http://localhost:8080/index.html`.

## Notes
- `files/yrw801.rom` is included and preloaded for OPL4 playback.
- A small libvgm patch is applied automatically from `patches/libvgm.patch` to enable per-device volume control.
