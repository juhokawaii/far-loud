# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Browser playground for the **Native Instruments Komplete Kontrol M32** controller, with no NI software installed. There is no build, package manager, linter or test suite. Each `.html` file is self-contained: markup, CSS and JS inline, no external dependencies.

- `index.html`: the M32 app (Web MIDI + WebHID + Web Audio).
- `demo-object-viewer.html`: a standalone WebGL2 demoscene-style 3D object viewer. It doesn't talk to the M32 yet; it's the baseline for the next step, presumably driving it from the controller.
- `m32-reference.md`: the protocol map (MIDI messages, HID report layouts, light control, gotchas). **Read it before touching any device I/O code.**

## Running

Open the HTML file directly from disk in **Chrome or Edge**. Safari lacks Web MIDI and WebHID, and sandboxed frames (embedded previews, hosted sandboxes) block both. So hardware features can't be tested in a preview pane, only by the user with the device plugged in. WebHID needs one user click (`requestDevice`); after that, `navigator.hid.getDevices()` reconnects on load.

## Device protocol essentials (details in m32-reference.md)

- MIDI and HID carry **different** controls, so both APIs are used together. MIDI: keys, knob turns (CC), pitch strip (pitch bend), mod strip (CC 1). HID: 21 buttons, 4-D encoder, knob touch, button lights.
- Knob CC numbers change with the device's knob page, so the app uses a CC "learn" step instead of fixed numbers.
- HID input report `0x01`: control *i* is at byte `i >> 3`, bit `i & 7`. Byte 23 is a wrapping encoder counter. Bytes 24–25 change on every report and must be ignored in change detection.
- HID output report `0x80` (21 bytes) sets button brightness 0–127 per button. **Send only `0x80`.** Other output and feature reports are undocumented; don't send them. `0xe0` (display) is unverified.
- Items marked **(unverified)** in the reference are hypotheses; keep that distinction when updating it.

## index.html architecture

One `<script>` with global state and small terse functions. The main flows:

- **Input paths converge**: MIDI (`onMsg`), HID (`onHidChange` → `decodeButtons` / `hwPress`), on-screen clicks and the computer keyboard (`PC` key map) all feed `keyOn`/`keyOff` → `noteOn`/`noteOff`, and the button handlers. Scale snap is applied in `keyOn`. The arpeggiator intercepts voice start in `noteOn`.
- **Synth params**: `P` defines each parameter (range, log scale, or discrete `steps`). `norm` holds normalized 0–1 values. `val(k)` converts to real units and `apply(k)` pushes them to Web Audio. Knobs map to param names via `knobs[i].fn`.
- **Lights**: state lives in `lit` / `flashUntil`. `syncLights()` is rAF-batched and both sends HID `0x80` and updates the on-screen replica.
- **DAW port**: if NI's service exposes a "DAW" MIDI port, `dawHello`/`dawSend` talk to it on channel 16 (`0xBF`). The `DAW` table maps command numbers to names.
- **Persistence** (`localStorage`, all wrapped in try/catch): `m32surface2` (params + knob map), `m32hidmap2` (HID mapping), `m32daw`. If you change a stored shape, bump the key suffix.
- The staff/chord display (`staffOn`/`staffOff`, `chordName`, `drawStaff`) and the setup fold (MIDI monitor, HID report viewer, mapping wizards `stepL`/`stepI`/`stepT`) are separate subsystems hooked into the same note and HID events.

## demo-object-viewer.html architecture

Raw WebGL2, no libraries. Mesh generators (`GEN` table: `gBox`, `gHull`, `gParam`, …) produce geometry through `build()`. Shaders are template strings in `SH`, compiled into `P`. Rendering uses HDR (`RGBA16F`) offscreen targets for post effects. Palettes come from a 7×7 colour `GRID`, and `derive`/`computePal` produce the uniforms. UI state persists under `localStorage` key `demo-object-viewer-v1`.

## Conventions

- Keep each page a single self-contained file. Don't add a build step or external dependencies unless asked.
- Match the existing dense, compact code style. The top-of-`<style>` comment block in the viewer records its design intent (voice, colour, type, layout).
- The project is unofficial. Don't use NI logos or branding, and don't include NI firmware or content (see the legal note in the reference).
