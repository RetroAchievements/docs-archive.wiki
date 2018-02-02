# Bonus Sets
_Advanced Developer Topic_

## What is a Bonus Set?
Did you think of some real challenges to punish the undertaking gladiator while you where designing a set?  Retro Achievements is encouraging and welcoming of these challenges, but we'd like to stay organized by keeping these types of achievements off the casual main-line.

## What should I include in a Bonus Set?

Sets designed to test a master's skill and provide a new challenge.  You should always follow the "Is this really different?" when deciding on Bonus Set Achievements.

- **Very challenging**: If its generally voiced an Achievement is **too difficult** for the casual player, its a prime candidate for your Bonus Set.  Keep in mind you should limit the difficulty on such a set so that a human can still get them.  Most Expert gamers are still not speed-run quality material.

- **Top Secrets or Grind Sessions**: These typically would frustrate a casual player to no end.  But a Bonus Set player would enjoy the challenge.  Examples:  "Get all characters to max level", "Max Strength, Defense, Magic on all Characters", "Hit object X number of times", "Win # of Mini-Games", "Get X rare item".

## How to I create a Bonus Set?

Currently, creating a Bonus Set is not easy.  You must apply a non-destructive hack to a copy of the original ROM file and release the IPS patch which includes the differences for people to be able to enjoy it.  Patching a ROM file with an IPS patcher is relatively easy.  A player enjoying ROM hacks for additional challenges is well-versed in the procedure.  Creating a safe non-destructive IPS patch, however, is your challenge should you choose to accept it.

### Notice
This method will change as Bonus Set becomes an integrated feature of Retro Achievements and the Retro Achievements emulators.  You can however contribute artful IPS patches and sets for the addition of this automatic feature in the meantime.

1. **Step 1** - Obtain the original game
The first step in designing your Bonus Set is picking up the original game ROM.  We cannot provide a download venue for this.  Do you have your ROM dumper handy?

2. **Step 2** - Create a copy of the original game ROM
This will be the file you will be editing to become the Bonus Set ROM

3. **Step 3** - Grab a hex editor or sprite-hacking tool.  You can skip this if you already have one.  Several games already special ROM hacking tool chains.  A lot of them are available here on github, but there's a plethora of them on ROMHacking.net that make the task easier.  You'll need to use a more generic tool for a game that doesn't have one.  The edit needs to be enough to create a new MD5sum for the ROM file.  Tools to edit your ROM can be found on [ROMHacking.net's Utilities Page](http://www.romhacking.net/utilities/). 

Here are some narrowed searches which may help:

- Sprite Hacking tools - [ROMHacking.net Filtered Search](http://www.romhacking.net/?page=utilities&category=10&platform=25&game=&author=&os=&level=&perpage=20&title=&desc=&utilsearch=Go)
- Text and texttable hex editors - [ROMHacking.net Filtered Search](http://www.romhacking.net/?page=utilities&category=13&platform=&game=&author=&os=&level=&perpage=20&title=&desc=&utilsearch=Go)

4. **Step 4** - Recommended Editing

The rule-of-thumb here is that your original memory addresses from the code notes should still be showing you the same values (meaning nothing has been changed other than a few bitmap graphics or some text on the game's Title Screen).   Difficulty Hacks are just that, hacks, and fit under an entirely new game entry (not a Bonus Set).  You are not permitted to modify the game's level layouts, mechanics, or code - without of course re-releasing it as a ROM hack first.

**IMPORTANT NOTICE:** Your edits must not hinder normal operations of the game (cause it to crash, freeze, etc.) and the original game's achievements must still work correctly.  It is your **full responsibility to test this** and immediately address issues and fix them should they arise from players.

The following types of Bonus Set hacks are Retro-Achievements approved:

- **Easy - Title screen string hacks**:  The simplest way to go is using an appropriate tool to change text on the title screen to include "Retro Achievements Bonus Set" or the words "RA BONUS" and your developer name on the website.  It is the easiest hack to perform and in most cases, the easiest for lower end systems like the NES and GameBoy.  Make sure the string is appropriately padded and does not change the size of the chunk of memory it occupies.  It is recommended that you leave the original copyright in-place.  Some games include copyright protection that will trip if the copyright string is edited in any way.

- **Intermediate - Title screen sprite hacks**:  Changing bitmaps on the Title Screen to include "Retro Achievements Bonus Set" and your developer name on the website.  This may also include adjusting the pallete to accommodate for the colors or simply using existing colors.  It is recommended that you leave the original copyright in-place.  Some games include copyright protection that will trip if this bitmap is edited in any way.

- **Advanced - Title screen sprite additions**:  If there is free space in character ROM or PRG-ROM, or in the compressed sprite data area, you are permitted to **insert** but not **append** bitmap data that refers to Retro Achievements Bonus Sets and your developer name.  **inserting** data will affect the way memory is laid out by offsetting it and invalidate the guideline that your original achievements must still function correctly.  Padded ROMs are good candidates for insert operations, as there is much available free space.  Otherwise, you will be following the **Title screen sprite hacks** guidelines. 

- **Expert only - Title Screen Assembly Hacks**:  Palette scrollers and sine wave effects are fun.  But they must leave the game's memory in a stable state before, during, and after exiting the title screen.  They must also perform appropriate garbage collection and leave the game in a state in which all of your original memory locations function correctly and no data becomes corrupt.  It is recommended that you, the advanced assembler programmer that you are, make sure your assembly hack is in **complete and working order** if you intend to do something artful to the title screen.

5. **Step 5** - Generate an IPS patch

After your game has been edited, you can use [Lunar IPS Patcher](http://www.romhacking.net/utilities/240/) to generate an IPS format-compliant IPS patch by specifying the original game ROM and your now fully-tested and working Bonus Set ROM.

6. **Step 6** - Test the IPS patch

It is a good idea to try and apply the newly generated IPS patch to your original game ROM to see if it produces the desired (and fully working) result.

7. **Step 7** - Load it in an RA Emulator, link the MD5 to the new Bonus Set

Follow the instructions for linking your new Bonus Set ROM to a new Achievement set on the website.  If your game produces an MD5 which collides with another game, you will have to make further edits to generate an MD5 which Retro Achievements loads as a new game.

8.  **Step 8** - Edit the new set's details page

Browse to your user page and your new game's page should be listed.  You can edit the game's details, screenshots, and information from the **Dev Options** panel on the new set page.

9.  **Step 9** - Create achievements for the set, announce and release!

You can now begin developing achievements for your Bonus Set.  When you are finished, announce your Bonus Set and include the working IPS Patch in the forum thread for it after pushing them to Core.  Members currently need to apply the patch to their original game ROM as you have done in testing to play the Bonus Set.  **You are not permitted to release the patched Game ROM itself.  You must release the IPS Patch ONLY to meet with guidelines on not publicly releasing copyrighted content on Retro Achievements).**