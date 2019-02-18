# Work in Progress

This page details how the memory of each supported system is mapped.


## NES

Memory map obtained from https://wiki.nesdev.com/w/index.php/CPU_memory_map

| Offset | Length   | Description | used by RA
|--------|----------|-------------|:-----------:
| $0000  | $800     | 2KB internal RAM    | ✔
| $0800  | $800     | Mirror of $000-$7FF | ✔
| $1000  | $800     | Mirror of $000-$7FF | ✔
| $1800  | $800     | Mirror of $000-$7FF | ✔
| $2000	 | 8        | NES PPU registers   |
| $2008  | $1FF8    | Mirrors of $2000-2007 (repeats every 8 bytes) |
| $4000  | $20      | Registers (Mostly APU) |
| $4020  | $1FD     | Cartridge Expansion ROM |
| $6000  | $200     | SRAM |
| $8000  | $4000    | PRG-ROM |
| $C000  | $400     | PRG-ROM |


## Famicom Disk System



## SNES

https://en.wikibooks.org/wiki/Super_NES_Programming/SNES_memory_map


## N64

https://en.wikibooks.org/wiki/N64_Programming/Memory_mapping


## GB

http://gameboy.mongenel.com/dmg/asmmemmap.html


## GBC


## GBA

https://www.coranac.com/tonc/text/hardware.htm#sec-memory


## VirtualBoy


## Master System

Source: http://www.codeslinger.co.uk/pages/projects/mastersystem/memory.html

*TODO*: find a more reliable source.

| Offset   | Length   | Description |
| -------- | -------- | ----------- |
| 0x0C000  | 0x02000  | RAM         |


## MegaDrive (Genesis)

https://en.wikibooks.org/wiki/Genesis_Programming
https://wiki.megadrive.org/index.php?title=Main_68k_memory_map
see also Jamiras comment here: https://github.com/RetroAchievements/RALibretro/issues/47#issuecomment-455374796


## GameGear


## Atari 2600

Memory map obtained from http://www.randomterrain.com/atari-2600-memories-tutorial-andrew-davie-05.html#summary

| Address Range | Description | Used by RA
|---------------|-------------|:----------:
| $0000 - $007F | TIA registers |
| $0080 - $00FF | RAM         | ✔
| $0200 - $02FF | RIOT registers |
| $1000 - $1FFF | ROM |


## Atari 7800


## Atari Lynx


## ColecoVision


## NeoGeo Pocket


## PCEngine (TurboGrafx16)


## PCEngine CD


## Arcade


## PC-8001 / PC-8801

The memory map is based on the PC-8801 layout<sup>[1](http://www.maroon.dti.ne.jp/youkan/pc88/memmap.html)</sup>, but excludes graphics VRAM and extended RAM.

### PC-8801

| Bank | Offset   | Length   | Description |
| ---- | -------- | -------- | ----------- |
| 0    | 0x00000  | 0x10000  | Main RAM    |
| 1    | 0x10000  | 0x1000   | Text VRAM   |

Text VRAM is also known as high-speed RAM, and is used as a main RAM area in some titles.

### PC-8001

The entire memory space<sup>[2](http://www.cyross.com/pc8801wiki/index.php/PC-8001%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA%E3%83%A1%E3%83%A2%E3%83%AA%E3%83%9E%E3%83%83%E3%83%97)</sup> is mapped in the PC-8801 main RAM bank, but only RAM is exposed, so most of the mapped space will remain uninitialized.

| Offset   | Length   | Description |
| -------- | -------- | ----------- |
| 0x08000  | 0x08000  | RAM         |

## Apple II

The memory map consists of both main and auxiliary RAM banks<sup>[3](http://apple2.guidero.us/doku.php/mg_notes/general/mem_map)</sup>. Rather than mapping the CPU-accessible memory space, which can flicker at high frequencies, the RAM banks are mapped consecutively.

Auxiliary RAM is only available on systems with 128KB of RAM (Apple IIe and up), so it will remain uninitialized on 64KB systems or when running titles that are not designed to make use of auxiliary RAM.

| Bank | Offset   | Length   | Description   |
| ---- | -------- | -------- | ------------- |
| 0    | 0x00000  | 0x10000  | Main RAM      |
| 1    | 0x10000  | 0x10000  | Auxiliary RAM |