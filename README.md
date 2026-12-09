# M32 Web

A browser playground for the **Native Instruments Komplete Kontrol M32**: no NI software and no install, just one HTML file. It's a starting point for building your own things on top of the controller.

## What it does

- Reads keys, knobs and touch strips over **Web MIDI**.
- Reads all 21 buttons, the 4-D encoder and knob touch over **WebHID**, and drives the button lights.
- Shows an on-screen replica of the device that mirrors the hardware. The layout is roughly right, not exact, and some button labels are approximate.
- Draws a live grand staff of the notes you play, with chord names.
- Includes a small synth with presets, a metronome, tap tempo, an arpeggiator and scale snap.
- Has setup tools in a fold at the bottom: knob CC learning, a MIDI monitor and a USB report viewer.

## Run it

1. Plug in the M32.
2. Open `index.html` in **Chrome or Edge**, straight from disk, and allow MIDI when asked.
3. Click **Enable sound**, then **Connect buttons & lights** and pick the M32 once.

Safari has neither Web MIDI nor WebHID. Sandboxed frames, such as embedded previews, block both, so run the file directly.

## Files

| File | |
|---|---|
| `index.html` | The whole app: markup, styles and script in one file |
| `m32-reference.md` | Control map: MIDI messages, HID report layouts, light control, gotchas |

## Note

Unofficial and not affiliated with Native Instruments. The protocol details come from observing a stock unit; see the reference for what is verified and what is not.
