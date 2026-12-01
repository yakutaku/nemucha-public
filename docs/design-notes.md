# Nemucha design notes

A summary of the main product, sound and interface decisions behind Nemucha 1.0.0, and the places where Nemucha departs from the sunshower audio design rules.

## Identity and formats

- VST3 and AU, universal (arm64 and x86_64), macOS 12 or later.
- The AU is an effect. Bypass is the host's job, so Nemucha has no bypass of its own.
- The name hosts see is "Nemucha"; the panel carries the model number, NM-01.

## Controls

- Two controls only, and nothing else a host can automate.
- **Mood:** 0–100%, default 50%. Vertical or horizontal drag, Shift for fine drag, the scroll wheel, arrow keys, double-click to reset to 50%. It glides over 30 ms.
- **Chaos:** an on/off switch. The button travels down when it's on and the LED lights; off, the LED is a hollow ring.
- The default Mood is 50%, the same as BigCity's knob.

## Sound

- The order is: stutter, then drive. One trigger serves both channels, so the stereo image stays intact.
- The stutter keeps a one-second history buffer. Every 30 ms Nemucha rolls for a loop; after a loop ends it waits 90 ms before rolling again. A loop copies the most recent 50, 80, 125, 180 or 250 ms and repeats it for 250–1150 ms, with the dry signal muted. Loops aren't tempo-synced, and each instance has its own random seed.
- Loops don't click: a 4 ms crossfade between dry and loop, and a seam crossfade that blends a few extra milliseconds of history into the loop's head, so repeats join without a level dip. Reads at variable rates use cubic Hermite interpolation.
- The cheap sampler: every loop is sample-and-held to about 22 kHz at capture, with no anti-aliasing filter. That aliasing is on purpose; aliasing in the drive is a bug. 30% of loops play an octave or a fifth up, at a fixed rate.
- With Chaos, loops are 12–122 ms, held for 300–1700 ms, and decimated by a factor of 3 to 5; 35% of them play reversed. Loops that aren't pitched up speed up or slow down a little on every repeat and turn around when they get too fast or too slow. The loop chance is 2.2 times higher.
- The drive: high-pass 90 Hz, gain 1 + 30 · Mood³, an asymmetric tanh, a DC block at 30 Hz, peaks of +4 dB at 800 Hz and +2.5 dB at 2.6 kHz, a 5.2 kHz low-pass, makeup gain and a soft clip at −0.3 dBFS.
- The tanh runs at 2x oversampling with first-order antiderivative antialiasing, which reports 4 samples of latency to the host. 4x was tried and rejected by ear: it took the aliasing on a 10 kHz sine at Mood 100% from −40 to −70 dB, but that aliasing wasn't audible on real material, it suits the lo-fi character, and 4x doubled the audio CPU.
- **Loudness:** a 21-step makeup table over Mood, fitted offline (BS.1770-4) on recorded guitar and pink noise at −14 LUFS. At every step the average over that audio, Chaos off and on, is within 0.1 dB of the input, and each mode on its own is within 0.6 dB.
- **Listening changes in 1.0:** beta testers found the effect too intense even at low settings and wanted a way to dial in the low-pass, without a second knob. Measuring showed the fixed tone filters did the most at low Mood. Now, below Mood 55% the tone filters move toward flat (high-pass 20 Hz, no peaks, low-pass 20 kHz at Mood 0), and the loop chance falls off faster, so Mood 30% plays about 6 loops a minute instead of 12. From 55% up the sound is bit-identical to the beta. Both changes together were picked by ear from A/B renders, over the tone change on its own. With Chaos on at low Mood, the open low-pass lets more of the decimation's aliasing through than in the beta.

## The LCD

- A 32 × 22 cell grid with visible off cells, drawn into a cached image and scaled up by whole pixels with no smoothing, so the pixels stay sharp.
- The creature steps every 80 ms (12.5 fps). Asleep, it checks every 250 ms and draws nothing; with the editor hidden it stops.
- The creature falls asleep when the input stays below −60 dBFS for 2 s, even if a loop is still playing (by then every loop replays silence).
- Awake, it has three faces by Mood: calm below 33%, restless, and furious from 66%. Calm blinks every 3.2 s.
- While a loop plays it glitches: rows jitter by one cell; with Chaos, by two, with scattered noise pixels in the Chaos color.
- While a pitched-up loop plays it sings: the eyes become ^ ^, the mouth opens to an O, a pixel note floats up beside the head and the body bobs smoothly.
- With Chaos on, the creature takes its evolved form. Switching Chaos plays a 700 ms flicker between the two forms.
- Every state shows for at least 300 ms, so a short loop still reads; Chaos changes show at once. The screen never flashes or inverts as a whole.

## Performance

- The goal is under 1% of one core per instance on an M1, at 48 kHz with a 64-sample buffer.
- The antiderivative antialiasing runs in single precision, a block at a time through Apple's vector math library, in a form that doesn't lose precision on small steps.
- After a second of exact silence the drive resets once and skips its work until sound returns.
- The tone filters recalculate only while Mood moves; at a fixed Mood they run the same loop as before 1.0.
- The audio thread talks to the editor through lock-free atomics only. The knob and button redraw only when their value changes.
- The release binaries are about a third smaller after dead-code stripping, leaving out unused codecs and recompressing the panel image.

## Accessibility and input

- VoiceOver reads Mood as a slider with a percentage ("Mood, 50%") and Chaos as a toggle. The LCD is hidden from VoiceOver, because Mood and Chaos carry what it shows.
- Tab moves from Mood to Chaos. A 2 pt focus ring shows only when focus came from the keyboard; a click doesn't take focus.
- Hover and press darken the knob cap and the button dome with a transparent overlay of the ink color.
- Reduce Motion is read live: the blink, the Chaos flicker and the singing bob stop. A playing loop still shows, as one fixed row offset, because it carries information.
- The Chaos flicker is 3 changes in 700 ms, under 3 flashes a second, and only the creature's accent cells change.
- The cursor is an up-down arrow over the knob and a pointing hand over the Chaos button.

## Where Nemucha departs from the family design rules

Each exception was approved for Nemucha, with its reason.

| # | Rule | Nemucha's exception and reason |
|---|---|---|
| D1 | Sentence case for text | The labels MOOD, CHAOS and NM-01 are uppercase, the family exception for control and header labels on the plugin body: hardware convention, and each label is one or two words. They're about 12:1 against their plates. |
| D2 | Graphics needed to read a state reach 3:1 contrast | The Chaos accent cells on the LCD are 2.80:1 against the top of the screen (3.17:1 at the bottom). They're the evolved creature's decoration; Chaos also shows as the button's travel and the LED, so nothing depends on seeing them. |

The LED was an exception in the beta, when off and on differed only by color at 2.47:1. Off is now a hollow ring, so the two states differ by shape, and the exception is closed.
