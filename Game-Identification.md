This page details the hashing method used for each supported system:

## NES

If the ROM starts with `NES\1a`($4E $45 $53 $1A), the first 16 bytes are ignored and the remaining file contents are hashed. If the ROM does not start with `NES\1a` ($4E $45 $53 $1A), the entire file is hashed.

## Famicom Disk System

The entire file is hashed.

__NOTE__: As saving mutates disk data, local copies of loaded images are required to ensure that their hashes do not change across sessions.

## SNES

If the size of the file is 512 bytes more than a multiple of 8K, the first 512 bytes are ignored and the remaining file contents are hashed. If the size of the file is not 512 bytes more than a multiple of 8K, the entire file is hashed.

## N64

The entire file is hashed. 

This may result in three unique hashes for each game. The z64 extension is big endian (ABCD). The n64 extension is little endian (DCBA). And the v64 extension is middle endian (BADC).

## Nintendo DS

An NDS ROM has a 0x160 byte header. In this header are pointers to icon/title information and to the boot code for both processors. The hash method combines the header, the two pieces of boot code, and the icon/title information and hashes the result.

* The icon/title information is 0xA00 bytes starting at the address stored in the header at $68
* The arm9 code address is stored at $20 in the header, and the size is stored at $2C in the header
* The arm7 code address is stored at $30 in the header, and the size is stored at $3C in the header

## GB

The entire file is hashed.

_NOTE_: RAVBA appears to 0-pad the data if the the size specified by the ROM (address $148) is larger than the file. I have yet to find a case where this occurs.

## GBC

The entire file is hashed.

_NOTE_: RAVBA appears to 0-pad the data if the the size specified by the ROM (address $148) is larger than the file. I have yet to find a case where this occurs.

## GBA

The entire file is hashed.

## VirtualBoy

The entire file is hashed.

## Pokemon Mini

The entire file is hashed.

## Master System

The entire file is hashed.

## MegaDrive (Genesis)

The entire file is hashed.

## Sega 32X

The entire file is hashed.

## Sega CD

The first 512 bytes of track 0 are hashed. This contains the volume header and ROM header.

Immediately following those 512 bytes are an arbitrary amount of code that validates the region and loads the primary executable. Without processing the code, we cannot determine what additional file(s) to hash, so this was determined to be sufficient as an alternative to hashing the entire CD.

## GameGear

The entire file is hashed.

## Atari 2600

The entire file is hashed.

## Atari 7800

The entire file is hashed.

## Atari Lynx

If the ROM starts with `LYNX\0`, the first 64 bytes are ignored and the remaining file contents are hashed. If the ROM does not start with `LYNX\0`, the entire file is hashed.

## Atari Jaguar

The entire file is hashed.

## ColecoVision

The entire file is hashed.

## NeoGeo Pocket

The entire file is hashed.

## PCEngine (TurboGrafx16)

The entire file is hashed.

## PCEngine CD

The boot code and disc title are hashed as follows:
* Read 128 bytes from sector 1 of the data track (PCE predates ISO-9660, so there's no file system to read).
* If "PC Engine CD-ROM SYSTEM" does not exist at 32 bytes into the data, discard as invalid.
* Copy the last 22 bytes of the data into a buffer. This is the disc title, and _usually_ identifies the game.
* The first three bytes of the data are a little-endian sector index for the boot code.
* The fourth byte is the number of sectors that the boot code occupies.
* The boot code is appended to the buffer (N sectors, starting at sector X)
* The buffer is hashed.

## FBA (Arcade)

The filename string without the extension (xxx.zip) is hashed. It is case-sensitive.

## PC-8001 / PC-8801

Load tape images and disk images loaded in drive 1 (program disk data) are fully hashed.

__NOTE__: As saving and other manipulations can mutate disk data, local copies of loaded images are required to ensure that their hashes do not change across sessions.

## Apple II

Disk images (both floppy and hard disks) loaded in drive 1 are fully hashed.

__NOTE__: As saving and other manipulations can mutate disk data, local copies of loaded images are required to ensure that their hashes do not change across sessions.

## PlayStation

The primary executable and its name are hashed as follows:
* The SYSTEM.CNF file is loaded and parsed. The primary executable is identified by the BOOT= line within.
* The primary executable name (and it's path) are extracted from SYSTEM.CNF and written to a buffer.
* The contents of the primary executable are appended to the buffer.
* The buffer is hashed.

## WonderSwan

The entire file is hashed.
