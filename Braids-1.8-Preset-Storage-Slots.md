What is it? A basic save/load mechanism with 10 slots. The normal save behaviour is unchanged, so there's kind of 11 slots.

- It _should_ be compatible with v1.8 without corrupting anything or requiring-recalibration
- The .WAV file can be installed as a regular firmware update using the procedure outlined in [the manual.](http://mutable-instruments.net/modules/braids/manual)
- But there's still a risk of boo-boos and it's possible to overwrite the calibration, so you're installing at your own risk. If the module does get bricked, you'll need a JTAG or serial adapter.

Current release: [here](https://github.com/patrickdowling/eurorack/releases/tag/braids_presets_p180)

Source code lives in this branch: [braids_presets](https://github.com/patrickdowling/eurorack/tree/braids_presets)

Latest .WAV file available [here](https://github.com/patrickdowling/eurorack/releases/download/braids_presets_p180/braids_p180.wav.zip)

After installation, the version number shows up as `p180`.

## SAVE
Entering the menu by pressing the encoder, the `WAVE` entry has been replaced by the obvious `SAVE` (pioneered by Tim for Bees-in-the-Trees). Pressing the encoder saves the current settings normally, i.e. makes it the startup state. A long-press however brings up the list of storage slots `> 01` through `> 10`. Choose one and press the encoder to save the current setup to the selected slot, but without changing the startup state. Long-pressing saves to the selected slot _and_ the startup state. Choose `EXIT` to abort without saving.

Note that the entire current setup is saved, including calibration data (which becomes important during loading).

## LOAD
There's a new menu entry called `LOAD`. Press the encoder to see a list of slots to load from:
- `< 01` to `< 10` are the user slots
- `DFLT` contains the default settings that a freshly baked Braids comes with
- `SAVD` loads with default startup state (useful to recover the last state in case of editing mishaps)
- `EXIT` exits without loading anything. 

The storage slots are initially filled with the default Braids settings (`CSAW` etc.)

Now the interesting part:
- Pressing the encoder loads the settings from the selected slot, but preserves the current calibration settings (even if you choose `DFLT`)
- Long-pressing the encoder loads the settings and **overwrites** the current calibration with the saved settings (or the default calibration values if you chose `DFLT`).

Note: Loading from a slot does not make it the new start-up state, you have to save this again explicitly.


## Random Notes
- Once settings are loaded, any changes made will be lost if the module is powered off, so they have to be saved. They can be saved either to a slot, or made the startup state. The UI remembers the last used storage slot so that's at least a helper.
- The slots can't be renamed, but it's a UI restriction currently (there's space for a 4 character name). Since all settings are stored though, you can enter a marquee text to identify it.


## Implementation Notes

- Doesn't try to optimize space use much, simply stores a struct containing 10 slots with the entire Braids settings. It's probably possible to compact the storage (e.g. by not saving the marquee text) but meh, Good Enough (tm)
- Since keeping this in RAM would require and additional ~1K of memory (10x 96 bytes), the presets are instead kept only in flash and accessed via a const pointer
- This means the nice Save/Load mechanism provided by `stmlib/system/page_storage.h` weren't immediately useable. A similar mechanism (`braids/preset_storage.h`) was implemented that uses 4x1K flash pages in a round-robin manner to provide some minimal wear-levelling. The data is also magic-numbered and checksummed.
- After loading a preset, it's checked for validity and if in doubt, falls back on the default values
- The 4K of presets are located before the normal settings in flash; this should be OK since the v1.8 executable with the new stuff comes in at ~100K. There's 112K available for the application and 100K + 4K (presets) + 4K (settings) < 112K
- At least 2 pages are required since it has to copy the data when saving

Flash layout:

| Address | Length | Content |
| --- | --- | --- |
| 0x08000000| 16k | bootloader |
| 0x08004000| 112k | application: `make -f braids/makefile size` => 101148 = 98k |
| 0x08020000 - 4x1024| 4k | `Storage<0x8020000, 4>` for settings (0x20000 = 128k) |
| 0x08020000 - 4x1024 - 4x1024 | 4k | `PresetStorage::FLASH_STORAGE_BASE` |
