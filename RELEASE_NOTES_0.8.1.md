# B3 ORGAN 0.8.1: swell floor and the GLO menu

A small release on 0.8, with thanks to bjbuller for the pull request (#85). The sound is unchanged: the renders of the test scripts are bit-identical to 0.8.

**Swell floor** (web editor, Manuals page, Level card: *Heel down*):

- Since 0.7.1 a closed swell pedal still plays at about -20 dB, as a real B3's does. That stays the default.
- New: *Silent*, as setBfree itself, for swells and fades from nothing.
- Set in the editor, by NRPN 3/4 (13 = -20 dB, 0 = silence) or by SysEx `7D 42 33 08` (an optional third byte). Kept with the settings, and in the editor's backup and restore.

**GLO menu** (GLO on the FM-1, GLOBE on the SMK-37), to set both without a computer:

- **VOICE:** Default or Vintage B3 (the crosstalk follows the type, 100 % or 0 %, as the editor sets it).
- **EXP PEDAL:** -20 dB or Silent.
- GLO opens the menu on VOICE (GLO blinks), GLO again goes to EXP PEDAL, and once more closes it. ALGORITHM sets the row (SMK-37: K6, or the < > buttons). Any other button, or 5 s idle, closes it. EDIT and SAVE stay free.

Settings from 0.8 load as before (the swell floor stays at -20 dB). Your own programs 112 to 127 are kept.

Install: on [r-jeb.github.io/setBfree-fm1](https://r-jeb.github.io/setBfree-fm1/) in Chrome or Edge, or `b3organ-0.8.1.fwsc` with the FM-1 Firmware Hub. The SMK-37 files are in the release assets.
Please report what you hear and how the menu feels on your unit.
