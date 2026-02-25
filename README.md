# Harmonic-Tension-Engine

A browser-based drone instrument built from **8 detuned sine pairs** (16 free-running sine oscillators total).

It is designed for creating evolving sine textures, harmonic drones, beating patterns, and chorus-like motion with a very small feature set and a very predictable signal path.

## Demo

Live demo:  
**https://www.unusable.ai/harmonic-tenstion-engine/** 

---

## Features

### Core sound engine
- **8 independent sine pairs**
- **16 total sine oscillators**
- **Free-running oscillators** for organic phase interaction
- Per-pair **amplitude sliders**

### Detuning / beating
- Global detune amount in **cents** (±)
- Covers:
  - subtle beating
  - obvious beating
  - chorus-ish weirdness

### Musical layout
- **Scale quantization**
- **Key selection**
- **Base note** (leftmost pair)
- **Spread** (rightmost target note range)
- Intermediate pairs are distributed across the selected scale

### Per-pair controls
- **Amplitude modulation** (sine LFO)
- **AM rate** (slow modulation range)
- **Note offset** (semitones)

### FX / mix
- **Hall-ish reverb**
  - Dry/Wet
  - Size
  - Decay
- **Stereo width**
- **Master volume**

### Performance helpers
- **Randomize amplitudes**
- **Zero amplitudes**
- **Slew** (fade time for randomize/zero actions)

### Presets
- **Local preset storage** via `localStorage`
- Save / Load / Delete
- Import / Export JSON preset files

### MIDI (receive only, optional)
- **MIDI Note On** → controls base note (optional)
- **MIDI CCs** → control amplitude sliders (default CC70–CC77, configurable start CC)

---

## Why this exists

This instrument explores a simple idea:

> Two sine waves tuned slightly apart create beating.  
> A bunch of those pairs, distributed across a scale, creates a controllable drone texture.

No wavetable engine, no samples, no backend, no preset database service, no unnecessary architecture. Just Web Audio, math, and too many sliders.

---

## Tech stack

- **Single HTML file**
- **Web Audio API**
- **Optional Web MIDI API**
- No build step
- No backend
- No dependencies

---

## Running locally

Because browsers require a user gesture for audio:

1. Open the page in a browser
2. Click **Start Audio**
3. Start moving controls or best of all click the randomize with some seconds slew rate

You can run it by:
- opening the HTML file directly, or
- serving it from any static server

---

## MIDI support notes (important)

Web MIDI support depends on browser + platform.

### Usually works best
- Chromium-based browsers on desktop (Chrome / Edge)

### May vary / limited
- Safari / iPadOS (depends on version and permissions)
- Some mobile browsers

If Web MIDI is not supported, the synth still works normally without MIDI.

---

## Preset storage notes

Presets use browser `localStorage`.

That means presets are:
- stored **per browser**
- stored **per site origin**
- removable if site data is cleared
- sometimes restricted in private/incognito browsing

If you want portable backups, use **Export JSON**.

---

## Control summary

### Global
- Beat amount (detune in cents)
- Scale
- Key
- Base note
- Spread
- Master volume
- Stereo width
- Reverb dry/wet
- Reverb size
- Reverb decay

### Per pair (8x)
- Amplitude
- Amplitude modulation amount
- AM rate
- Note offset

### Utilities
- Randomize amplitudes
- Zero amplitudes
- Slew (for randomize/zero transitions)

---

## Audio behavior notes

- The amplitude sliders show **0–100%** in the UI
- Internally they are capped at **50% DSP gain** to reduce clipping risk when stacking many pairs
- AM (Amplitude Modulation) control is **direct / unslewed**
- Randomize/Zero slew affects **only the main amplitude slider transitions**

---

## License

MIT License © [Rasmus Nyåker]

---

## Credits

Built by [Rasmus Nyåker / unusable.ai].

If you use it in music, installations, or weird sound experiments, that is the correct use of this tool.
