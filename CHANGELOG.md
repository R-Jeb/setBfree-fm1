# Changelog

All notable changes to B3 ORGAN (setBfree-fm1), per release. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the full notes of each release are on the
[Releases](https://github.com/R-Jeb/setBfree-fm1/releases) page. Since 0.5, settings and your own programs are kept
through every update.

## [0.8.1] - 2026-12-22

The swell's floor and a menu on the keyboard, by bjbuller (#85). Everything else sounds as in 0.8.

### Added
- Swell floor (web editor, Manuals, Level: *Heel down*; NRPN 3/4, SysEx `7D 42 33 08`, third byte; the GLO menu): how quiet
  the swell is with the pedal closed. *-20 dB* as a B3 (the default, unchanged and bit-identical) or *Silent* as setBfree's own.
  Kept with the settings.
- The GLO menu (GLO on the FM-1, GLOBE on the SMK-37), so both can be set on the keyboard without the editor: *VOICE* the
  organ type (the crosstalk follows it, 100 % / 0 %, as the editor sets it) and *EXP PEDAL* the swell floor. GLO steps the rows,
  ALGORITHM (SMK-37: K6 or < >) sets them, shown on the bottom line as the save window.

## [0.8.0] - 2026-12-19

A second organ type. The organ sounds as before until Vintage B3 is chosen.

### Added
- Organ type (web editor, Tone and Reverb, Extended parameters; NRPN 3/2, SysEx `7D 42 33 08`): *Default* is unchanged and bit-identical
  to 0.7.4; *Vintage B3* is voiced after a Synchronus 91 and a Hammond SK1: the 2nd and 3rd harmonic of every wheel (-6/-22 dB at 33 Hz
  down to -52/-58 dB at 1 kHz), a level per wheel (+3.5 dB at 65 Hz, 0 dB at 262 Hz, -6.5 dB at 2 kHz, -12 dB at 6 kHz), a Hammond's
  3 dB drawbar steps (position 4 is -12 dB, was -6 dB) and a quarter of setBfree's key compression.
- Crosstalk (extended parameter, NRPN 3/3, SysEx `7D 42 33 08`): the crosstalk between wheels, 0 to 200 %, 100 % is setBfree's own.
  *Default* starts at 100 %, *Vintage B3* at 0 %.
- `data/vintage-b3.cfg`: the harmonics, tilt and crosstalk of the new type as a setBfree configuration for a Raspberry Pi
  (`tools/gen_setbfree_cfg.py`).
- docs/ORGAN_TYPES.md: what each type changes, with the numbers and the measuring method.

## [0.7.4] - 2026-12-03

### Fixed
- SMK-37: the mod wheel sent a stream of CC 1 values at rest and did not reach 0 or 127 on some units
  ([#70](https://github.com/R-Jeb/setBfree-fm1/issues/70)). Its reading is now smoothed with a little hysteresis, its
  travel is learned from the smoothed value only, and the last few counts at each end are held as the end. The same
  reading switches the Leslie. The report came from the first SMK-37 Pro running B3 ORGAN.

## [0.7.3] - 2026-11-30

### Changed
- SMK-37: a pad held moves its drawbar twice as fast: a step every 1/8 s, 0 to 8 in about 1 s (was 1/4 s and 2 s).

## [0.7.2] - 2026-11-28

Layout and features; the sound engine is unchanged.

### Added
- SMK-37: MIDI out on channel 1, over USB and the TRS jack: the keys with velocity and octave, the pitch wheel and the
  mod wheel (CC 1). Confirmed on an SMK-37 Elite over USB and the TRS jack after the release (#57).
- FM-1 and SMK-37: save on the unit. SAVE (FM-1) or SEQ REC (SMK-37), PRESETS or `<` `>` picks a program 112-127,
  SAVE / SEQ REC again stores it.
- FM-1 and SMK-37: the upper and lower pages show the equalizer's bass, middle and treble next to the pedal's drawbars.

### Changed
- SMK-37: buttons laid out for playing live, the same on every screen: KNOB BANK / FADER BANK vibrato upper / lower;
  ARP, NOTE REPEAT, SCALE, CHORD percussion on, soft, fast, 3rd; BT the Leslie (stop, slow, fast); PATCH the pad bank;
  PARA the manual the keys play (the pedal two octaves lower); FX overdrive.
- SMK-37: pads without velocity: a tap is one step, held a step every 1/4 s.

## [0.7.1] - 2026-11-27

First test on a real SMK-37 Elite ([#57](https://github.com/R-Jeb/setBfree-fm1/issues/57)).

### Changed
- FM-1 and SMK-37: the swell's minimum is about 10 % (-20 dB) instead of silence, as on a B3 or an SK1.
- SMK-37: a pad hit hard moves the drawbar all the way in or out (replaced in 0.7.2).

### Fixed
- SMK-37: the expression pedal ran backwards; its range now adapts to the pedal.

## [0.7] - 2026-11-26

### Added
- Experimental builds for the M-Vave SMK-37 Pro, Elite and MKE-P37: the pads as drawbars, faders for the 1', the
  equalizer and the pedal, the mod wheel as the Leslie. Offered as release files only.

### Changed
- The packages are built and signed by the Firmware Hub's shared workflow (`gh attestation verify`).
- Web editor and web pages in one style; the equalizer's levels as vertical sliders.
- The FM-1 firmware itself is byte for byte the same as 0.6.1.

## [0.6.1] - 2026-11-22

### Fixed
- The dim INFO digits were drawn over the drawbars (0 looked like 2).
- The sustain pedal (CC 64) toggles the Leslie once per press, also with pedals that send values in between.
- Web editor: Stop in the MIDI file player no longer leaves a note hanging.

## [0.6] - 2026-11-20

### Added
- Output equalizer: bass shelf, middle peak and treble shelf, +-9 dB each; levels on the FM-1's pedal page,
  levels and frequencies in the web editor.
- Web editor: a MIDI file player on the Monitor page.

### Changed
- Overdrive calibrated against setBfree on a Raspberry Pi: drive 12 now sounds like setBfree's default; range 0-20.
  Settings, your own programs and editor backups from earlier releases are converted once.

## [0.5.1] - 2026-11-17

### Added
- A logo after switching on, which also serves as a screen saver.
- The install shows its progress on the FM-1's screen.
- The installer site: install from Chrome or Edge, with every control explained.

### Fixed
- The lower and pedal pages show the footage numbers under their drawbars again.
- The load moved from the pedal page to page 4; a first start has setBfree's drive 12.

## [0.5] - 2026-11-16

### Added
- The web editor: reads and writes the FM-1 over USB-MIDI.
- Your own programs 112-127 with names of up to 12 letters.
- Overdrive character (setBfree's `overdrive.character`).
- Extended Leslie parameters (setBfree's `whirl.*`), tuning 430-450 Hz, key click level.

## [0.4] - 2026-11-14

### Added
- Two processor cores: the tonewheels split between them, bit for bit the same sound; the audio block from about
  6000 to about 4000 us.
- A limiter against clipping (by gain, not a static clip).
- Page 4: test values (load per stage, limiter, peaks, MIDI errors).

### Changed
- KNOB 3 / CC 93 is a drive (0-16, setBfree's `overdrive.inputgain`) instead of character steps.

### Fixed
- Leslie: no more broadband noise while the horn turns (delays in 1/256 sample).
- DIN MIDI in (TRS jack): no more hanging or lost notes after some minutes.

## [0.3] - 2026-11-11

### Added
- Three manuals (upper, lower, pedal) on MIDI channels 1, 2, 3, with three pages; REC puts the keys on a manual.
- A load and MIDI indicator.
- Support for the newer UC25HQ80 flash chip.

### Changed
- Reverb in doubling steps on KNOB 4; the controls rearranged.

## [0.2] - 2026-11-05

### Added
- Overdrive is setBfree's preamp model, measured against a Raspberry Pi.
- Battery indicator.
- Package identity FM-1_953 for the FM-1 Firmware Hub.

### Changed
- The percussion's key click as setBfree's.
- Lower load while many keys are held.

## [0.1] - 2026-11-05

### Added
- A Hammond B3 tonewheel organ for the M-VAVE FM-1: 91 tonewheels, nine drawbars, key click, vibrato and chorus
  V1-C3, percussion, overdrive, reverb, Leslie with horn and drum, all 110 setBfree programs. Integer arithmetic only,
  compared with setBfree on a Raspberry Pi.

[0.7.4]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.7.4
[0.7.3]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.7.3
[0.7.2]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.7.2
[0.7.1]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.7.1
[0.7]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.7
[0.6.1]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.6.1
[0.6]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.6
[0.5.1]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.5.1
[0.5]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.5
[0.4]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.4
[0.3]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.3
[0.2]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.2
[0.1]: https://github.com/R-Jeb/setBfree-fm1/releases/tag/v0.1
