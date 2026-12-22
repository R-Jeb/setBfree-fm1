# Organ types

B3 ORGAN has two organ types. The type is set in the web editor (Tone and Reverb page, Extended parameters), by SysEx or by NRPN, and it is
kept with the settings. **Default** is setBfree's own model, unchanged since the first release. **Vintage B3** is voiced after recordings of a
Synchronus 91 (58 recapped, 65 factory) and a Hammond SK1 (B1 type, B3 tonewheel set and Jim Alfredson's C2-54 set), with the Leslie bypassed,
the equalizer flat, vibrato/chorus, reverb, overdrive and percussion off.

Everything below applies to the type **Vintage B3** only. With the type Default and crosstalk 100 % the output is bit-identical to the
release before (checked on the host build).

## What Vintage B3 changes

### 1. Harmonics of the wheels

A real tonewheel is not a pure sine. Each wheel gets its 2nd and 3rd harmonic (2 f and 3 f), at a level that falls with the wheel's
frequency, measured as the level of the harmonic against the fundamental on both organs:

| Wheel (Hz) | 33 | 65 | 131 | 262 | 523 | 1046 |
|---|---:|---:|---:|---:|---:|---:|
| 2nd harmonic (dB) | -6 | -12.5 | -22.7 | -34 | -43 | -52 |
| 3rd harmonic (dB) | -22 | -26 | -41.7 | -46 | -52 | -58 |

Levels between the points are interpolated on a log-frequency scale. The harmonic of a wheel w is played through the same drawbar, key and
tapering as the wheel (so it follows the drawbar), at the level above. A harmonic weaker than -60 dB is left out and so is one that would
fall beyond wheel 91. In the engine the harmonic is the wheel 12 (2 f) or 19 (3 f) semitones higher, with the tilt of the main wheel
(so its level against the fundamental stays as measured).

### 2. Tilt: a level for every wheel

setBfree's wheels are all equally loud. The recordings fall by about 3 dB per octave from 400 Hz up. Every wheel has its own gain
(`TILT_Q` in `organ_contrib.h`, from `tools/gen_contrib.py`), relative to the wheel at 262 Hz (the 8' of the middle C):

| Hz | 33 | 65 | 98 | 131 | 196 | 262 | 392 | 523 | 785 | 1046 | 1570 | 2093 | 3140 | 4186 | 5233 | 6000 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| dB | +2 | +3.5 | +2 | +1.5 | 0 | 0 | -2 | -3.5 | -4 | -4.5 | -6 | -6.5 | -8 | -11 | -11 | -12 |

This is the curve that matched the Synchronus 91 58 recapped to about 2 dB rms on single notes (partial levels, C3 to C5, registrations
with several drawbars). The SK1 asks for about half of it above 1 kHz and the 65 factory for a little more. Since the equalizer stays
free for room correction, the tilt is in the engine, not in the equalizer.

Every wheel of the table (every sixth wheel; wheel 1 is the lowest, 32.7 Hz, wheel 13 is C2 at 65.4 Hz, the 8' of the lowest key):

| Wheel | Hz | Note | Tilt (dB) | 2nd harmonic (dB) | 3rd harmonic (dB) |
|---:|---:|:---|---:|---:|---:|
| 1 | 32.7 | C1 | +2.0 | -6.0 | -22.0 |
| 7 | 46.2 | F#1 | +2.8 | -9.2 | -24.0 |
| 13 | 65.4 | C2 | +3.5 | -12.5 | -26.0 |
| 19 | 92.5 | F#2 | +2.2 | -17.6 | -33.9 |
| 25 | 130.8 | C3 | +1.5 | -22.7 | -41.7 |
| 31 | 185.0 | F#3 | +0.2 | -28.4 | -43.9 |
| 37 | 261.6 | C4 | +0.0 | -34.0 | -46.0 |
| 43 | 370.0 | F#4 | -1.7 | -38.5 | -49.0 |
| 49 | 523.2 | C5 | -3.5 | -43.0 | -52.0 |
| 55 | 739.9 | F#5 | -3.9 | -47.5 | -55.0 |
| 61 | 1046.4 | C6 | -4.5 | -52.0 | -58.0 |
| 67 | 1479.8 | F#6 | -5.8 | -56.5 | – |
| 73 | 2092.8 | C7 | -6.5 | – | – |
| 79 | 2959.7 | F#7 | -7.8 | – | – |
| 85 | 4185.6 | C8 | -11.0 | – | – |
| 91 | 5919.3 | F#8 | -11.9 | – | – |
| 91 | 5919.3 | F#8 | -11.9 | – | – |

### 3. Crosstalk: an extended parameter

setBfree's crosstalk (its leakage) is the sum of three models, compiled together in the contribution table: tonewheels in the same compartment, the
terminal strip and the wiring. Every key and drawbar sounds its main wheel and, weaker, a few neighbours. The **Crosstalk** slider
scales all of them together:

- 100 %: setBfree's own crosstalk (the Default type's).
- 0 %: only the main wheel sounds.
- up to 200 %.

Choosing the organ type sets it: Default 100 %, Vintage B3 0 %. In the recordings the single-note crosstalk (energy outside the harmonic
series, 8' alone, in dB below the whole) was: Synchronus 91 -32 to -42, SK1 -26 to -34, setBfree -29 to -32, Vintage B3 with 0 % -31 to -44.
So the Synchronus 91 sits near 0 %, the SK1 somewhere near 30 to 60 %. On the keyboard: the GLO menu (GLOBE on the SMK-37), VOICE, sets the type with its crosstalk. Settings: NRPN 3/3 (in %), SysEx `7D 42 33 08 [type] [leakage/2] [swell floor 0..127]` (answered `48` with the same three).

### 4. Drawbar law: 3 dB per step

setBfree's drawbars are linear (position 4 is -6 dB against 8). The SK1 and the Synchronus 91 step by 3 dB, as a Hammond's drawbars do
(position 4 is -12 dB). Measured on 008400000: the 4' partial against the 8' is -14.0 dB (Synchronus 91 58), -11.7 dB (SK1), setBfree -9 dB.

| Position | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Level (linear, 128 = 8) | 128 | 91 | 64 | 45 | 32 | 26 | 19 | 14 |
| dB | 0 | -3 | -6 | -9 | -12 | -13.8 | -16.6 | -19.2 |

Positions 4 to 8 are exact 3 dB steps; 1 to 3 are a little higher (the 3 dB steps would give 23, 16 and 11), because the Synchronus 91 is
2 to 3 dB above them there, the SK1 0 to 1 dB. Registrations with all drawbars on 8 are not changed by it. It applies to both manuals and
the pedal drawbars; percussion is not affected.

### 5. Key compression: a quarter of setBfree's

setBfree lowers the level when several keys are down (-1.2 dB for two keys, -2.0 dB for three). The recordings show it much weaker:
a chord C4 E4 G4 against the single C4 gets louder by (3 uncorrelated notes would give 4.8 dB):

| Registration | Vintage B3 (before / now) | Synchronus 91 58 | SK1 B1 |
|---|---|---|---|
| 8' alone | +1.7 / +3.3 | +3.4 | +4.4 |
| 888000000 | +2.5 / +4.1 | +4.5 | +5.1 |
| 888888888 | +3.0 / +4.6 | +4.5 | +4.8 |

The type takes a quarter of setBfree's compression: `kt = kc + (4096 - kc) * 3/4` in the engine.

## Not changed

- Which wheel the 16' of the lowest keys uses: the same wheel as the 8' (65.4 Hz on C2) in setBfree, the SK1 and the Synchronus 91
  (measured), so the lowest wheels (33 to 62 Hz) only sound on the pedals.
- Percussion, vibrato, key click, reverb, Leslie, overdrive and the equalizer.
- The top octave: C6 on the 1' and 1 1/3' drawbars is quiet and sounds an octave lower, as on the Synchronus 91 and the SK1 (heard on the unit,
  not measured again).

## Known differences left

- 888888888 as a chord: the highest partials (above 2 kHz, the 1' drawbar) are 3 to 4 dB brighter than on the Synchronus 91 58 and
  4 to 7 dB brighter than on the 65 factory. A single 1' drawbar matches, so it is a loading effect of the full set on the real
  organ. Not modelled (a recording of the Hammond SK1 shows none of it). Listening tests find the chord close to the SK1 (C2-54 set).
- The measured levels come from one unit each of the Synchronus 91 and the SK1. Real tonewheel generators scatter by about 9 dB at
  2 kHz from organ to organ (the measured data of 30 B3/C3 of the "Kon's TG data" collection), so this is a voicing, not the truth.

## Measuring method

Recordings (44.1 kHz) of the registrations 800000000 to 876543211 (20 drawbar sets, five single notes C2 to C6 and the chord C4 E4 G4
each, 2.5 s apart, 18.5 s per set); sustained 0.4 to 1.6 s windows; levels at the partial frequencies (peak of a Hann-windowed FFT,
+/-1.5 %), level matched on the partials between 150 and 700 Hz. The FM-1 sound is the same as the host simulation
(`tests/run_host.sh`), so changes were checked there first.

## Using the type in setBfree on a Raspberry Pi

`data/vintage-b3.cfg` (made by `tools/gen_setbfree_cfg.py` from the same tables) sets the harmonics (`osc.harmonic.w<n>.f2/.f3`),
the tilt (`osc.eqv.<n>`) and crosstalk 0 % (the four crosstalk values) in setBfree. The drawbar law and the key compression are
compiled into setBfree and are not in it. Use it with `setBfree -c vintage-b3.cfg`. The tilt is relative to flat wheels and
`osc.eqv` cannot be above 1.0, so the whole organ is 6 dB quieter than with the default config.
