# **TO BE DONE**

This page details how the memory of each supported system is mapped.


## NES


## Famicom Disk System


## SNES


## N64


## GB


## GBC


## GBA


## VirtualBoy


## Master System

Source: http://www.codeslinger.co.uk/pages/projects/mastersystem/memory.html

*TODO*: find a more reliable source.

| Offset   | Length   | Description |
| -------- | -------- | ----------- |
| 0x0C000  | 0x02000  | RAM         |


## MegaDrive (Genesis)


## GameGear


## Atari 2600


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