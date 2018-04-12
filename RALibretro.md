RALibretro is a multi-emulator that can be used to develop RetroAchievements and, of course, earn them.

The "multi-emulation" feature is only possible because it uses [libretro](https://github.com/libretro/) cores to do the actual emulation. What RALibretro does is to connect the emulation to the tools used to create RetroAchievements.


## WARNING

**RALibretro is a Work-in-Progress!!!**

Currently the development is going on this repo: [https://github.com/leiradel/RASuite](https://github.com/leiradel/RASuite)

Here's a list of known issues (feel free to report new issues if you find one): [https://github.com/leiradel/RASuite/issues](https://github.com/leiradel/RASuite/issues)


## Installation Instructions

Just download RALibretro from the [Downloads page](Downloads) and unzip it.


## Basic Usage

1. Launch RALibretro.exe
2. Click on `File` > `Load System`, and click on the system you want to emulate
3. Now go to `File` > `Load Game` and choose your ROM. **Note**: RALibretro currently doesn't accept zipped files!
4. Now you can create your cheevos or just earn some!


## Supported Systems

Here is a list of the systems supported currently:

- SNES
- NES
- Mega Drive
- Master System
- Gameboy
- Gameboy Color
- Gameboy Advance
- PC Engine
- Atari Lynx
- **Neo Geo Pocket** - new
- **Atari 2600** - new
- **Virtual Boy** - new
- **Neo Geo** (Arcade) - new. **NOTE**: you need to put the  `neogeo.zip` BIOS file on the same directory as the ROMs.

**Nintendo 64 is currently unsupported.**


## Keyboard Input

Keyboard       | a | s | z | x | d | c | f  | v  | g  | h  | Enter | Tab
---------------|:-:|:-:|:-:|:-:|:-:|:-:|:--:|:--:|:--:|:--:|:-----:|:---:
RetroPad       | Y | X | B | A | L | R | L2 | R2 | L3 | R3 | Start | Select
SNES           | Y | X | B | A | L | R |    |    |    |    | Start | Select
NES            |   |   | B | A |   |   |    |    |    |    | Start | Select
Mega Drive     | A | Y | B | C | X | Z |    |    |    |    | Start |
Master System  |   |   | B | A |   |   |    |    |    |    | Start |
GB/GBC         |   |   | B | A |   |   |    |    |    |    | Start | Select
GBA            |   |   | B | A | L | R |    |    |    |    | Start | Select
PC Engine      |   |   | II| I |   |   |    |    |    |    | Run   | Select
Atari Lynx     |   |   | B | A |Option 1 |Option 2 | | | | | Start |
Neo Geo Pocket |   |   | B | A |   |   |    |    |    |    | Start |
Atari 2600     |   |   | o |   |L difficulty b|R difficulty b|L difficulty a|R difficulty a| | |Start | Select
Neo Geo        | C | D | A | B |   |   |    |    |    |    | Start | Coin

## Keyboard Shortcuts

- **pause emulation**: `p` or `Esc`
- **advance one frame at a time**: `;` (automatically pauses emulation)
- **fast forward**: `=`
- **fast forward toggle**: `-` (minus signal)
- **Screenshot**: `PrintScreen`


### Save/Load state keys

- **Save state current slot**: `Backspace`
- **Load state current slot**: `F11`
- **Load state from slot 1, 2, .., 9, 0**: `F1`, `F2`, ..., `F9`, `F10`
- **Save state to slot  1, 2, .., 9, 10**: `shift`+`F1`, `shift`+`F2`, ..., `shift`+`F9`, `shift`+`F10`
- **Previous slot**: `shift`+`-`
- **Next slot**: `shift`+`+`
- **Switch slot**: `0`, `1`, `2`,..., `9`


## Sound issues

Some users were having problems with sound, as [reported here](https://github.com/leiradel/RASuite/issues/29). The problem was solved after updating the drivers.


## Missing Features

- feedback to the user when save/load state, pausing, etc.
- N64 support
- load zipped ROMs
- input configuration
- more issues listed here: [https://github.com/leiradel/RASuite/issues](https://github.com/leiradel/RASuite/issues)