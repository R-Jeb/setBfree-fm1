# B3 ORGAN 0.8: a second organ type, "Vintage B3"

The big change in 0.8 is a second voicing for the tone generator. The organ sounds as before until you choose it.

**Organ type** (web editor, Tone and Reverb, Extended parameters):

- **Default** is setBfree's own sound and does not change. Checked on the host build: with Crosstalk at 100 % the output is bit-identical to 0.7.4.
- **Vintage B3** is voiced after recordings of a Synchronus 91 (58 recapped, 65 factory) and a Hammond SK1 (B1 type). The Leslie was bypassed and the equalizer flat. It changes five things:
  - **Harmonics:** every tonewheel has its 2nd and 3rd harmonic, from -6/-22 dB at 33 Hz down to -52/-58 dB at 1 kHz.
  - **Tilt:** every wheel has its own level, so the high wheels roll off by about 3 dB per octave (+3.5 dB at 65 Hz, 0 dB at 262 Hz, -6.5 dB at 2 kHz, -12 dB at 6 kHz). The equalizer stays free for room correction.
  - **Drawbars:** they step by 3 dB, as on a Hammond (position 4 is now -12 dB, it was -6 dB). Registrations with all drawbars on 8 do not change.
  - **Key compression:** a quarter of setBfree's key compression. A chord of three keys now gets about 4.6 dB louder (Synchronus 91 4.5 dB, SK1 4.8 dB).
  - **Crosstalk:** the default is 0 % (see below).

**Crosstalk** (new slider, 0 to 200 %):

- It scales setBfree's compartment, terminal strip and wiring crosstalk together. 100 % is setBfree's own.
- Choosing the type sets it: Default 100 %, Vintage B3 0 %.
- About 30 to 60 % is closer to the SK1. Up to about 65 % adds some of the dirt of an old tone generator.
- Set by the editor, by NRPN 3/3 (value in %) or by SysEx `7D 42 33 08`.

**For setBfree on a Raspberry Pi:** `data/vintage-b3.cfg` has the same harmonics, tilt and crosstalk 0 % as a setBfree configuration (`setBfree -c vintage-b3.cfg`). The drawbar law and the key compression are compiled into setBfree and cannot be set in a cfg. The cfg has not been tested on a Pi yet.

**Documented:** [docs/ORGAN_TYPES.md](docs/ORGAN_TYPES.md) lists every change with the numbers and the measuring method, and also the known remaining difference: a full 888888888 chord has its highest partials above 2 kHz about 3 to 4 dB brighter than on the Synchronus 91.

Your settings and your own programs 112 to 127 stay through the update. A setting saved before this version keeps the Default type. The new settings are stored in bytes that were unused until now.

Install: on [r-jeb.github.io/setBfree-fm1](https://r-jeb.github.io/setBfree-fm1/) in Chrome or Edge, or `b3organ-0.8.fwsc` with the FM-1 Firmware Hub. The SMK-37 files are in the release assets. 0.7.4 stays available under Releases.
Please report what sounds different from 0.7.4, and what you hear with Vintage B3 on your own organ.
