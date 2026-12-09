# Komplete Kontrol M32 — browser control reference

Unofficial notes for driving a **stock Native Instruments Komplete Kontrol M32** from a web page, with **no NI software installed**. It covers keys, knobs, strips, all buttons, the 4-D encoder, knob touch and button lights, using Web MIDI and WebHID in Chrome or Edge.

Found by observing one unit (macOS, Chrome, December 2026). Not affiliated with or endorsed by Native Instruments. Lines marked **(unverified)** are hypotheses.

---

## Device

| | |
|---|---|
| USB IDs | vendor `0x17cc`, product `0x1860` |
| Keys | 32, velocity-sensitive, default range **F3–C6 (MIDI 53–84)** |
| Knobs | 8 endless, touch-sensitive |
| Strips | 2 touch strips (pitch, mod) |
| Encoder | 4-D: turn, push, tilt up/down/left/right |
| Buttons | 21, each with a white backlight (brightness only, no colour) |
| Display | 128×32 OLED |

## What goes where

| Over MIDI | Over USB HID |
|---|---|
| Keys + velocity | 21 buttons |
| Knob turning (CC) | 4-D encoder (turn, push, tilts) |
| Pitch and mod strips | Knob touch |
| Sustain pedal | Button lights (output) |
| | Display (output, unverified) |

Knob turning is **not** in the HID data, and touch is **not** in MIDI. Use both APIs together.

---

## MIDI (Web MIDI)

- Port name: `KOMPLETE KONTROL M32`. Messages arrive on channel 1.
- **Keys:** note on/off. The hardware octave buttons shift the notes the device sends.
- **Knobs:** CC messages. CC numbers change with the four knob pages (Page ◀ ▶ on the device), so use a "learn" step rather than fixed numbers.
- **Pitch strip:** pitch bend.
- **Mod strip:** CC 1. CC 117 was also seen once, source unconfirmed.
- **Pedal:** CC 64 expected (not tested).
- **DAW port:** a second "DAW" MIDI port exists only while NI's background service runs. It isn't needed for anything here.

## USB HID (WebHID)

```js
const [dev] = await navigator.hid.requestDevice({ filters: [{ vendorId: 0x17cc }] });
await dev.open();
```

One collection, usage page `0xff01`. Reports offered:

| Direction | ID | Size | Meaning |
|---|---|---|---|
| in | `0x01` | 37 B | Buttons, encoder, touch (below) |
| in | `0x40` | 30 B | Unknown, not explored |
| out | `0x80` | 21 B | Button lights |
| out | `0xe0` | 264 B | Display (unverified) |
| out | `0xf4` | 32 B | Unknown — don't send |
| out | `0xa0` | 2 B | Unknown — don't send |
| feature | `0xd0`, `0xd8`, `0xd9` (32 B), `0xf8` (10 B) | | Unknown |

Byte offsets below count from the start of `event.data`, which excludes the report ID.

### Input report `0x01`: one bit per control

Control *i* is at **byte `i >> 3`, bit `i & 7`**. 1 = pressed or touched.

| i | Control | i | Control |
|---|---|---|---|
| 0 | Button 0 (Shift) | 17 | Button 17 (top-right, middle) |
| 1 | Button 1 | 18 | Button 18 (top-right, right) |
| 2 | Button 2 | 19 | Octave − |
| 3 | Button 3 | 20 | Octave + |
| 4 | Button 4 | 21 | Encoder tilt up (away from you) |
| 5 | Button 5 | 22 | Encoder tilt left |
| 6 | Button 6 | 23 | Encoder tilt right |
| 7 | Button 7 | 24 | Encoder tilt down (towards you) |
| 8 | Button 8 | 25 | Knob 1 touched |
| 9 | Button 9 | 26 | Knob 2 touched |
| 10 | Button 10 | 27 | Knob 3 touched |
| 11 | Button 11 | 28 | Knob 4 touched |
| 12 | Under display, 1st | 29 | Knob 5 touched |
| 13 | Under display, 2nd | 30 | Knob 6 touched |
| 14 | Page ◀ | 31 | Knob 7 touched |
| 15 | Page ▶ | 32 | Knob 8 touched |
| 16 | Top-right, left | 33 | Encoder push |

**Button numbering:** buttons 0–11 are the left block of four rows × three columns, read left to right, top to bottom, starting with Shift. The positions are verified; we didn't check the printed labels, so match names to your unit's own labels.

Other bytes:

| Byte | Content |
|---|---|
| 23 | Encoder turn counter, 8-bit, wraps. `d = ((new - old + 128) & 255) - 128`; the sign gives the direction. |
| 24–25 | Changes in every report whatever you do (copied again in 30–31). Ignore it. |
| 5–6, 19–20 | Constant values (999 and 839 on this unit). Unknown; not strips or knobs. |

Reports arrive only when something changes. Keep the first one as a baseline and compare each new report with the previous one.

```js
let prev = null;
dev.oninputreport = e => {
  if (e.reportId !== 0x01) return;
  const b = new Uint8Array(e.data.buffer);
  if (prev) {
    for (let i = 0; i < 34; i++) {
      const by = i >> 3, m = 1 << (i & 7);
      const was = prev[by] & m, now = b[by] & m;
      if (!was && now) console.log('down', i);
      if (was && !now) console.log('up', i);
    }
    const d = ((b[23] - prev[23] + 128) & 255) - 128;
    if (d) console.log('encoder', d > 0 ? 'cw' : 'ccw');
  }
  prev = b;
};
```

### Output report `0x80`: button lights

21 bytes. **Byte *k* is the brightness of button *k*** (same numbering as above), 0–127. White only.

```js
const lights = new Uint8Array(21);
lights[9] = 127;              // one button full on
lights[7] = 30;               // another dimmed
await dev.sendReport(0x80, lights);
```

No setup message is needed; the lights respond straight away.

### Output report `0xe0`: display (unverified)

Likely the same scheme as NI's Maschine Mikro MK2:
- an 8-byte header saying where to draw, then 256 bytes of pixels
- each byte is 8 vertical pixels, and a row is 128 bytes
- 256 bytes = 128×16, so the 128×32 screen takes two reports, top half and bottom half

The header layout hasn't been tested.

---

## Gotchas

- **Run the page as a local file or from your own site.** Sandboxed frames (embedded previews, many hosted sandboxes) block Web MIDI and WebHID. Safari supports neither.
- **WebHID needs a user click once** (`requestDevice`). After that, `navigator.hid.getDevices()` reconnects on page load.
- **Bytes 24–25 will fool simple "what changed?" detectors.** Leave them out when auto-mapping controls.
- **If the knobs stop sending MIDI,** unplug and replug the M32.
- **Only send `0x80`** (and `0xe0` once its layout is known). The other output and feature reports are undocumented.

## Legal note

This was found by observing the device's normal USB traffic, without decompiling or extracting firmware, to make independent software work with it. That kind of interoperability work is generally permitted, for example under EU Directive 2009/24/EC, Article 5(3). Don't redistribute NI firmware or sound content, and don't use NI logos or branding in ways that suggest endorsement. This is not legal advice.
