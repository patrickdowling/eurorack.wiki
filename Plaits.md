# Accelerated Braids, Take 2: Plaits
Since the first prototype seemed somewhat successful, but had some issues, a second attempt was in order. It initially didn't seem feasible to re-use the original board and squeeze in the headers for the Olimex, but by re-designing the input circuitry it all fit. This version is now F405 only.

Schematics, PCB and code are in the [stm32h405_braids branch](https://github.com/patrickdowling/eurorack/tree/stm32h405_braids). The build process is mostly unchanged.


## Hardware Basics
- Pots & jacks now compatible with the original panel, display position unchanged.
- Still mostly 0805 components, except a few that slipped through and the display resistors (space reasons)
- CV inputs and pots now use internal ADC channels. The CV inputs run through a 6004 for scaling to 3v3 (more on that later), the pots use the 3v3A supply from the Olimex.
- The DAC/audio path is re-used 1:1 from Braids
- Power for the Olimex is derived from +12v via Lm1117-5v
- The decimal points in the displays are addressable
- There's a switch added under the display (tentatively used for mode switching)
- The obligatory illuminated trigger button was added

## Known Issues
- The LM1117 gets "quite warm" with the displays on full brightness. I've been using brighter red ones that work well enough on the lowest setting, but obviously the 100R resistors can be increased 
- On the first PCBs, the audio jack is .6mm off. It still fits behind a panel
- ADC channels seem noisy

## General Notes
### V/Oct and Pitch
The V/oct input (in general pitch handling) works differently now since it is no longer analog. This can be compensated to some degree in hardware, but the gain in the opamp and mix with -10V reference is of course fixed. The values on the silkscreen should give a useable range of 0 - 10V.

|R32 (ref)|R33 (CV)|R38 FB|CV Range|
|---|---|---|---|
|100K | 100K | 33K | 0 - 10V (silkscreen)|
|180K | 100K | 47K | -1.5 - 5.5V|
|124K | 100K | 33K | -2 - 8V (?)|
|150K | 100K | 33K | -3.3 - 6.6V (?)|

![CV gain resistors](https://github.com/patrickdowling/eurorack/wiki/plaits_cv_gain.png)

_TODO: values, alternatives, pic_

### ADC inputs
Since the inputs were found to be quite noisy (enough to make the quantizer wobble), the following measures/workarounds were implemented
- The 4 CVs are scanned continuously at 16KHz, and 4 samples are averaged when rendering a block ([cv_adc.cc](https://github.com/patrickdowling/eurorack/blob/stm32h405_braids/braids/drivers/cv_adc.cc))
- Pot inputs are smoothed in software and scanned at a lower rate on a second ADC channel ([pots_adc.cc](https://github.com/patrickdowling/eurorack/blob/stm32h405_braids/braids/drivers/pots_adc.cc))
- Values inverted/offset in software

## Software
- The project now only builds for H405, although there are still a few remnants that are #ifdef'ed
- Re-wrote the input/CV handling to use a [CvScaler](https://github.com/patrickdowling/eurorack/blob/stm32h405_braids/braids/cv_scaler.cc) analog to most MI modules. This imitates the default controls using software attenuvertion (float)
- Calibration doesn't work yet, but all the pots still function
- Settings and calibration utilize the new [chunked storage in stmlib](https://github.com/pichenettes/stmlib/blob/master/system/sector_storage.h#L93)
- Merged Braids 1.8 code
- DAC SPI is driven by DMA instead of `NOP` timing (experimental)
- The UI has a few more "debug" type screens to show raw ADC values, etc.
- Drivers for switches, LEDs and the decimal points are implemented


## Work in Progress
- Since the pots are now software-assignable, a mode was implemented that allows control of all envelope settings directly (Attack, Decay, VCA, Timbre, FM, Color). The switch turns this mode on and off, and the pots "snap" to the previous value, i.e. you have to move the pot past the previous value to make it catch
- Polyphony tests
- Update via JTAG only at the moment, bootloader not yet ported

## To do...
- Calibration
- Measure current consumption and figure out better power supply
- ADC channels seem noisy, investigate
- Separate analog/digital supplies (maybe separate display supply)