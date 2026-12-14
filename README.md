# PRISM — Real-Time Audio-Reactive 3D OpenGL & Jitter Visualiser in Max/MSP

A real-time audio-to-visual performance system built in Max/MSP/Jitter, developed for *Introduction to Max* (M.Phil. in Music and Media Technologies, Trinity College Dublin).

PRISM analyses live audio from a built-in FM/subtractive synthesiser, an audio file playlist, or a live microphone, and maps extracted pitch, amplitude, transient attacks, and 11-band spectral brightness to layered 3D OpenGL geometries and a 2D polar Jitter feedback vortex. It is paired with its visual-to-audio companion system, **[KINETIC](https://github.com/Lin-xul3/kinetic-max-generative-music)**.

- **Performance Demo Video (YouTube):** https://youtu.be/u_jf6UeV5Ik

![PRISM Presentation-mode interface](assets/interface_presentation.png)

## System Architecture

![PRISM audio analysis and visual mapping pipeline](assets/system_architecture.png)

Audio travels from `[p audio_sources]` into `[p spectral_analysis]`, where fundamental pitch tracking (`[fzero~]`) and dual transient/spectral analysers (`[bonk~]`) run in parallel. Extracted control buses drive perceptual colour luminance in `[p colour_mapping]`, three layered OpenGL geometries in `[p opengl_scene]`, and a polar audio-waveform feedback matrix in `[p matrix_feedback]`.

### Main Subpatches

- **Audio Sources (`[p audio_sources]`)**: Three switchable inputs routed through `[selector~ 3]`:
  1. **Internal FM / Subtractive Synth**: playable via external MIDI (`[notein]`), on-screen `[kslider]` (C3–B5), or a 12-step pentatonic Auto-Arpeggiator (`[metro]`, `[counter]`, `[zl lookup]`) with `[poly 1 1]` voice stealing and front-panel Harmonicity Ratio, Modulation Index, and `[lores~]` cutoff controls.
  2. **Audio Playlist (`[playlist~]`)**: pre-loaded with built-in Max clips (`drumLoop.aif`, `cello-f2.aif`) and `Changshengdian.wav` (44.1 kHz 16-bit stereo excerpt from Cao Guangping's opera *Changshengdian / The Palace of Eternal Youth*, conducted by Linsen Xu at Xinghai Conservatory of Music, 2025), plus drag-and-drop support for custom audio files.
  3. **Live Microphone (`[adc~ 1]`)**: input gain control with a default-muted monitor gate to prevent acoustic feedback.
- **Spectral Analysis (`[p spectral_analysis]`)**:
  - `[fzero~ @freqmin 30 @freqmax 2000 @threshold 0.015]` extracts fundamental pitch (80–2000 Hz, log-normalised via `log(f/80) / log(25)` for equal perceptual spacing per octave) and peak amplitude with a 140 ms silence decay envelope (`[delay 140]` → `[line 0. 20]`).
  - Dual `[bonk~ @npoints 256]` instances: Instance 1 detects percussive/note attack transients with adjustable `minvel`; Instance 2 is polled at 40 Hz to output an 11-band spectrum grouped into Low (1–4), Mid (5–7), and High (8–11) bands for spectral centroid brightness and overall spectral density.
- **Colour Mapping (`[p colour_mapping]`)**: Blends normalised pitch (50%) and spectral centroid brightness (50%) with a 20% spectral density lift into perceptual Colour Luminance `B ∈ [0, 1]`, driving three selectable palettes: **Aurora** (indigo → cyan → white), **Solar** (crimson → amber → gold-white), and **Spectral RGB** (Low/Mid/High bands mapped directly to R/G/B).
- **3D OpenGL Scene (`[p opengl_scene]`)**: Three antialiased, blended `[jit.gl.gridshape]` elements inside an interactive mouse-orbit viewport (`[jit.gl.handle @auto_rotate 1]`): a lit inner core (scale ← amplitude, vertical Y height ← pitch), an orbiting wireframe shockwave torus (380 ms radius surge & spin ← `[bonk~]` attacks), and a spatial reference horizon grid.
- **2D Matrix Feedback (`[p matrix_feedback]`)**: Live audio feeds three polar `[jit.poke~]` writers (`[phasor~]`, `[poltocar~]`) inside a `[jit.rota]` + `[jit.scalebias]` decay loop (preventing whiteout), with `[bonk~]` attacks injecting temporary rotational twists.

## Repository Structure

```text
prism-max-audiovisual/
├── prism_audiovisual.maxpat           # Max/MSP/Jitter patch (opens in Presentation Mode)
├── Changshengdian.wav                 # Orchestral opera excerpt referenced by [playlist~]
├── assets/
│   ├── interface_presentation.png     # Presentation-mode UI screenshot
│   └── system_architecture.png        # Real-time analysis & visual mapping diagram
└── README.md
```

## Requirements & Running the Patch

1. **Software**: Cycling '74 **Max 8 / Max 9** (tested on Max 9.1.5).
2. **External Object**: Requires **`bonk~`** (from the `mp-objects` package; install via Max Package Manager or place `bonk~.mxo` / `bonk~.mxe64` in Max's search path). All other audio, OpenGL, and Jitter objects are built-in.
3. Keep `Changshengdian.wav` in the same folder as `prism_audiovisual.maxpat` so `[playlist~]` locates it automatically.
4. Open `prism_audiovisual.maxpat` (launches directly in **Presentation Mode**).
5. Turn **Audio ON** (`[ezdac~]`), ensure **Render** is enabled, and choose an input source (try toggling **Arp**, playing the keyboard, or launching a playlist clip). Drag inside the 3D viewport to orbit the camera.

## Known Limitations & Future Work

- `[fzero~]` targets monophonic pitched signals; on dense polyphonic mixes or unpitched percussion, fundamental estimates can jump across overtones. Combining it with `[bonk~]`'s 11-band centroid mitigates visual jitter, and replacing or augmenting it with `[sigmund~]` or FFT centroid tracking (`[pfft~]`) would further smooth colour continuity.
- Adding `[pattrstorage]` presets and OSC control would make live multi-scene transitions easier during stage performance.

---
Linsen Xu · M.Phil. in Music and Media Technologies, Trinity College Dublin
