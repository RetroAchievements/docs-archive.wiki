- Do not use accented/special characters like the "é" in Pokemon, as they currently break a few things like feed if they appear on feed. They are also not visible in search without the special character.

- Choose NTSC (U) ROMs if available, because 60 FPS is a smoother experience. (E) is PAL(50 FPS), (J) is also NTSC, but is only used if it was a Japan-exclusive game.

- Do not use a ROM with a modded/custom launch screen like Mode7 and RisingSun -sometimes- have because it messes up RAM.


## Memory Digging Tips

- You can input values in the memory viewer to see if it affects the game.

- If you find an address, also search the same region surrounding it and you could find many more useful addresses.

- Even if something is visibly decreasing in-game, like health, the value isn't necessarily decreasing. It's possible for it to be increasing, so since it's uncommon for you to know for sure, you should just filter `!=` and `==`

- If you absolutely cannot reduce the results of a filter, you can try guessing some values or at least how the value is acting(`>` or `<`). For example, no health is usually "0", Stage 1 is usually value "0", Stage 2 is usually value "1" depending on the type of game.

- If the game has a demo mode (AI plays the game after you wait a while on the title screen), make sure to find the address for it and add `mode != demo` or something similar in your achievements.

- Always use 8-bit view in the Memory Viewer, just remember that when adding a 16-bit address that the address to the right comes first. Example: AB CD WX YZ in 8-bit will becomes CDAB YZWX in 16-bit.


## Achivements Creation Tips

- If the game has a demo mode (AI plays the game after you wait a while on the title screen), make sure to find the address for it and add `mode != demo` or something similar in your achievements.

- Avoid using only one condition as the achievement will most likely pop at the wrong time.

- Try to avoid achievement spam. If a game has 100 levels, do not make an achievement for each level. Do every 10 or so.

- Some emulators send some addresses in RAM a specific value when reset/reloaded. It's only for the first frame, but it can cause achievements to pop up, so you need to prepare for it. It's usually all one value like FF. You can see the value if you use Frame Advance / Next Frame while resetting the game.

- Get as creative as possible with achievements. "Beat X without using/doing Y" "Beat X in 5 seconds" "3 heart run"

- Uncheck "Show Decimal Values" in the Achievement Editor so you can enter the hex values you see in the Memory Viewer.

- There's a 100 achievement cap, 400 point cap, and a character cap for single achievements (try not to put 50+ conditions in one achievement).

- Do not make achievements requiring glitches. Exploits like using a falling goomba in SMB1 to cross a large gap, or getting infinite lives in SMB3 by bouncing off the goombas coming out of the pipe are allowed, but straight-up glitches aren't.

- 16-bit requirements do not have to be used on an even number of RAM, they can be used in-between properly, even if 16-bit view doesn't show it right. Ex: 0 1 2 3 4 5, in 16-bit it's usually viewed as 10 32 54, but if you start the address at the 1 here in your requirement, "21" will be read by the achievement, even if 16-bit view in the memory viewer isn't showing it. It also works if it's the last address in the line(starting at F, going to 0).

- Use single bits(0-7) for things that only change a single bit. In the Memory Viewer, when an address is selected, there will be "bits 0 1 2 3 4 5 6 7" above the addresses, and below those numbers will be either "0" or "1" like "0 0 0 0 0 0 0 0" if bit3 has a 1 under it, bit3=1 for that address. Single bit usage is very common for game events/unlocks/etc.. You'll want to use these in games where you can do things in different orders, dialogues, events, unlocks.. If you check for "8-bit x = 7" and someone did something different like skip something or get something extra, their 8-bit value will very likely be different because the single bits within are different and the achievement won't unlock, so in this case you check for specific bits inside the 8-bit address. Now if for example, item unlocks use all 8 bits of the 8-bit address, and you want to do "unlock all items," you can just do "8-bit x = 0xff" This may be confusing, but it's very important to understand.

[THESE ONES SHOULD BE SOMEWHERE IN "GETTING STARTED" DOC!]: #

- Alt groups (left side of editor) are used for "or" conditions. The core group is always there and must always be true with at least one alt group being completely true to get the achievement. The entire group is your "or" condition. See the forum thread for an image explanation of this.

- In the Editor, the field on the far right side is Hit Count. 0 is default, none. It means the condition must be true when the achievement pops. If you set a manual hit count, like 1, it means the condition must be true for at least 1 frame, and once that hit count is met, it doesn't need to be met again at any other time.

- `ResetIf` is much more common to use than `PauseIf` it's used to reset hit count for conditions you set a manual hit count for.

- `ResetIf` and `PauseIf` conditions only work if you set a manual hit count for a condition.

- `PauseIf` is used to pause hit count going up during a specific situation(like pausing the game). It's used when you want to keep previously earned hit count, but don't want to reset it when someone simply pauses, for example.

- `Delta` is the previous frame's value. You can do `ResetIf health < delta health` and that would mean `ResetIf health is smaller than the previous frame's health` (AKA the player lost health). Or you can just make the previous frame's value a requirement. `health delta = 1` means "the previous frame's value for health must be 1 when the achievement pops up."
