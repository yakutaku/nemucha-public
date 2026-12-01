# Nemucha

Nemucha (model NM-01) is a stutter and overdrive plugin for macOS, VST3 and AU, by sunshower audio. It catches pieces of your playing and sings them back like a cheap 90s sampler running through a cranked amp.

One knob, Mood, sets how often it stutters, how hard it drives and how much of the amp's tone comes in. One button, Chaos, makes the loops last longer and sound crunchier: some play backwards, all are decimated, and the ones that aren't pitched up drift in pitch as they repeat. A pixel creature on the LCD shows what the sound is doing: calm, restless or furious with Mood, glitching while a loop plays, singing when a loop is pitched up, asleep when the input goes quiet, and evolved while Chaos is on.

1.0.0 · VST3 and AU · Apple silicon and Intel · macOS 12 or later

Get it on Gumroad: https://sunshoweraudio.gumroad.com/l/nemucha

<img src="images/editor-2x.png" width="800" alt="The Nemucha editor at the default Mood of 50%: the LCD shows the creature's restless face, next to the Mood knob and the Chaos button">

## What Mood changes

Chaos multiplies the stutter chance by 2.2. The makeup gain follows Mood too, so the level stays close to the input's.

| | Mood 0 | Mood 50% (default) | Mood 100% |
|---|---|---|---|
| Stutter chance, per 30 ms roll | 0 | 1.3% | 4.5% |
| Drive gain into the tanh | 1x (0 dB) | 4.75x (+13.5 dB) | 31x (+29.8 dB) |
| Tone | Flat: high-pass 20 Hz, no peaks, low-pass 20 kHz | High-pass 79 Hz, +3.6 dB at 800 Hz and +2.3 dB at 2.6 kHz, low-pass 5.9 kHz | High-pass 90 Hz, +4 dB at 800 Hz and +2.5 dB at 2.6 kHz, low-pass 5.2 kHz (from 55% up) |

## CPU

Target: under 1% of one core per instance at 48 kHz / 64 samples on an M1, for the audio.

Last benchmark: 2026-11-30, an M4 Max (not an M1). Audio is one instance processing 20 s of a guitar recording as fast as it can, at 48 kHz in 128-sample blocks, after a warm-up run, three runs. UI is the whole plugin process with the editor open, minus the same process with a blank window of the same size, while it plays through CoreAudio at 48 kHz / 128 samples.

| Measurement | Result |
|---|---|
| Audio, Mood 100% and Chaos on (worst case) | 0.222–0.238% |
| Audio, default settings | 0.234–0.237% |
| Audio, silence | 0.012–0.015% |
| UI, editor open while playing | 1.7–2.4% (five of six runs; one read 3.8%) |
| UI, editor open with no input | 1.2–2.4% |

A beta tester ran Nemucha on 9 tracks on an M3 with no CPU issues.

## How it's built

- Native C++20 with JUCE 9, CMake. No web view.
- Stutter: a one-second history, loops joined by a 4 ms crossfade and a seam crossfade so they don't click, and cubic Hermite reads at variable rates. Every loop is sample-and-held to about 22 kHz with no anti-aliasing filter, on purpose.
- Drive: an asymmetric tanh at 2x oversampling with first-order antiderivative antialiasing, so the drive itself doesn't alias. Below Mood 55% the tone filters move toward flat; while Mood moves they're recalculated every 32 samples and ramp a sample at a time in between, so a knob sweep doesn't zipper.
- Loudness calibrated offline (BS.1770-4) at 21 Mood steps, Chaos off and on.
- Nothing allocates, locks or logs on the audio thread. After a second of silence the drive stops processing until sound returns. The LCD is a 32 × 22 cell grid drawn into a cached image; only the LCD repaints, at 12.5 fps, and nothing is drawn while the creature sleeps.
- Unit tests for the output (no NaNs or denormals, under the ceiling on hostile input), buffer sizes 1–4096 (bit-identical and allocation-free), sample rates 44.1–192 kHz, loop seams, Mood sweeps, saved state and the creature's states, plus a null test and CPU benchmarks.
- Every commit passes pluginval at strictness 10 on the VST3 and AU, and auval.
- Signed with a Developer ID and notarized by Apple.
- Designed in Figma; the plugin's colors and sizes come from design tokens. VoiceOver reads Mood as a percentage and Chaos as a toggle, Tab moves between them, and Reduce Motion stops the decorative motion.

More: [design notes](docs/design-notes.md).
