# MUSICZONE

**A deterministic, browser-based pop music studio.** Compose, arrange, synthesize, visualize and master full pop tracks in real time, with no samples, plugins or build step.

Single-file app built with vanilla JS, Tailwind CSS and the Web Audio API.

---

## Quick Start

1. **Open** `index_4.html` in any modern browser (Chrome, Edge, Firefox, Safari), or serve it locally:
   ```bash
   npx serve .
   ```
2. **Pick** a sub-genre, key, structure and lead instrument.
3. **Press `SPACE`** (or click **PLAY**) to audition.
4. **Export** a 16-bit stereo `.wav`, or **Save Archive** to recall the exact track later via its seed.

---

## Features at a Glance

| Area | What you get |
|---|---|
| **Composition** | 5 pop sub-genres, structured song forms, call-and-response hook generator |
| **Sound** | 14 synthesized lead instruments, no external audio files |
| **Mastering** | Plate reverb, ping-pong delay, sidechain ducking, saturation, compressor/limiter |
| **Control** | Live stem toggles, seekable waveform, deterministic seed |
| **Output** | Faster-than-realtime offline `.wav` render, JSON note export |
| **Persistence** | Local preset archive with filtering |
| **UI** | Alabaster (light) and Obsidian (dark) Swiss-grid themes |

---

## Composition Engine

### Song structures

| Length | Layout |
|---|---|
| 8 bars | Hook |
| 16 bars | Verse + Chorus |
| 32 bars | Radio Edit |

Sections: **Verse**, **Pre-Chorus** (snare builds and noise risers) and **Chorus** (high-energy drop).

### Sub-genres

| Genre | BPM | Mode | Signature elements |
|---|---|---|---|
| **Radio Pop** | 108 | Major | Syncopated clean/muted guitars, 808 bass slides, I–V–vi–IV and vi–IV–I–V progressions |
| **Dance Pop** | 122 | Minor | Four-on-the-floor kick, offbeat pumping synth bass, funky octave guitar stabs, formant vocal chops |
| **Indie Pop** | 114 | Major | Bright 8th-note jangly guitars, root-fifth-octave basslines, Neo-Soul keys |
| **Tropical Pop** | 102 | Major | Dembow/island percussion, upstroke guitar skanks, marimba plucks |
| **Hyper Pop** | 136 | Mixolydian | Driving power chords, gliding hyper-leads, heavy sidechain pumping |

### Hook generator

Builds singable top-lines from rhythmic motif repetition, chord-tone snapping and chorus octave lifts.

---

## Instruments

Built from Karplus-Strong string modeling, FM synthesis, formant filtering and multi-oscillator detuning.

| Family | Instruments |
|---|---|
| **Guitars & strings** | Modern Electric Guitar, Ambient Clean Guitar, Steel Acoustic Guitar, Ethereal Concert Harp |
| **Keys & mallets** | Grand Concert Piano, Neo-Soul Electric Piano (Rhodes), Tropical Marimba Pluck, FM Glass Bell |
| **Synths & vocal** | Formant Vocal Chop, Detuned Supersaw Lead, Hyperpop Glide Lead |
| **Orchestral & winds** | Cinematic String Ensemble, Pop Horn & Brass, Airy Pop Flute |

---

## Mastering Chain

Stereo plate reverb → dotted-eighth ping-pong delay → kick-triggered sidechain ducking → `tanh` saturation → master compressor/limiter

---

## Studio Controls

- **Stem toggles:** mute or unmute Pop Drums, Rhythm Guitar and Synth Arp during playback.
- **Waveform canvas:** high-DPI, with hover time-preview (SEEK) and click-to-scrub.
- **WAV export:** rendered with `OfflineAudioContext`, faster than realtime, 16-bit stereo.
- **Seed and archive:** saves mood, key, bars, BPM, variation, instrument and seed. Filter saved tracks, or copy the full note-event JSON to the clipboard.
- **Themes:** instant Alabaster / Obsidian toggle.

> The same seed and parameters always produce the same track.

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI | HTML5, Vanilla JS (ES6+), Tailwind CSS (CDN), Inter and JetBrains Mono |
| Audio | Web Audio API: `AudioContext`, `OfflineAudioContext` |
| Graphics | Canvas 2D |
| Storage | `localStorage`: `mz_pop_lib_v1` (library), `mz_minimal_theme` (theme) |

## Project Structure

```
├── index_4.html          # Entire app: UI, composer, DSP engine, WAV exporter
└── MUSICZONE_README.md   # Documentation
```

---

## Optional: Cloud Sync with Supabase

To sync archives and playlists across devices instead of using `localStorage`, connect the studio to Supabase via `@supabase/supabase-js` with this normalized schema:

| Table | Purpose |
|---|---|
| `profiles` | User identity |
| `saved_tracks` | Archived track parameters and seeds |
| `playlists` | User playlists |
| `playlist_tracks` | Join table linking playlists to tracks |
