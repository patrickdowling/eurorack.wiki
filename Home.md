Placeholder for notes on things happening here...

### Braids 1.8 Presets
Implements a basic preset load/save mechanism for Braids (v1.8); for more details, see [here](Braids-1.8-Presets)

### Panels
FPD files for panels in this [branch](https://github.com/patrickdowling/eurorack/tree/panels). Since I'm building cheap knock-offs they are intentionally "flawed" in the names but the layout should fit.

### F405 Braids Prototype 1
* First prototype for [Olimex H103](https://www.olimex.com/Products/ARM/ST/STM32-H103/) and [H405](https://www.olimex.com/Products/ARM/ST/STM32-H405/) without pots/jacks onboard.
* Runs original F103 with just some pin changes, or the F405 since the Olimexi are pin compatible enough.
* Optional support for DAC8552 for stereo (probably 48KHz max) and MCP3208 (although untested).


Work in progress to separate this into its own branch, merge to 1.8 and generally make it "complete" with panel wiring (or UI PCB).

### F405 Braids Prototype 2, codename _Plaits_
* H405 only
* Based on original PCB with pots & jacks on-board
* Uses internal ADCs for all CV inputs and pots instead of TL074,AD8534,MCP3204 chain
* Adds a switch and illuminated trigger switch
* Why? Why not :)

More details [here](Plaits)


-
And not to forget: Many thanks to Olivier Gillet for open sourcing his designs and providing an excellent base to learn and build off. Sorry for the mutilation ;)