Here is a short overview of the **Memory Inspector** and its features. This tool can be found on “RetroAachievements” tab on any emulator integrated with RA.

![memoryinspector](https://user-images.githubusercontent.com/8508804/38765605-c3faaba8-3f9b-11e8-91af-379c460d9883.jpg)

**1. Reset to:** the dialog using any of the reset types. For most things 8-bit test would be appropriate. 

**2. Filter Values:** usually filter for either == last known value or != last known value. If you know the exact value you expect something to be, you can use Given Value, or if you're convinced that a value should have increased, you could try greater than or less than. 

**3. Filter!** With every press of this button, you are filtering out values that do not match in memory between the last test and now. 

**4. Results window:** after filtering you'll see in the results window exactly what happened, how many values you've got and how many are left. 
- Search results previously had a limit of 500 that would be displayed. This limit has been removed, and **all** results will be displayed after filtering. 
- Search results now show live value changes, so you can more easily identify usable addresses. 
- Search results are now highlighted depending on their criteria. For addresses that don't fit the search filter, they will be highlighted in red. _(This can be disabled if preferred)_ 
- A simple search history has been added. You can now move backwards or forwards through your previous filtered searches. Keep in mind if you start a new search (such as "New 8-bit Test"), your history will be cleared. 
- You can also manually exclude any selected addresses from the search. Use Ctrl or Shift to multi-select.

![memoryinspector-filter jpg](https://user-images.githubusercontent.com/8508804/38765608-c43a724c-3f9b-11e8-8ae4-676cc273fb92.png)

**5. Watching:** any properly formed value in this area will be watched in the 'watch mem' window. For Mega Drive this must be '0x' (that's zero, then letter x), followed by four hexadecimal digits. On SNES this will be 6 hexadecimal digits. 

**6. Watch window:** Any watched variable and the variables around it will be shown in this window. The 16-byte chunk that closely matches the watch variable will be highlighted with two angle brackets. 

**7. Code Notes!** Once you've found a memory address you want to make a note of, ensure the value is entered into the 'Watching' dropdown box. Next you can write a short description in the textbox next to it, and click Add Note. This will send the memory address and your description to the database, so it can be shared with all developers who work on this game. Click the dropdown arrow to view what memory addresses have been found so far, and you will be shown the description in the box next to it, to tell you what this memory address is for. Try and keep your descriptions simple and clear, so they can be easily understood. To rename a note, select it in the drop-down menu, update the description, and click 'Add Note'. A dialog will prompt you to overwrite the existing note - check that it is a good change, and click OK. If you wish to remove a note, select it in the dropdown menu, and click 'Remove'.

**8.Memory Bookmarks:** This can be accessed from the Memory Inspector. With this, you can view multiple designated addresses at once instead of having to shuffle around in the Inspector. The bookmarks can be renamed by double-clicking their description. If you double-click on the address, you can move straight to that point in the Mem Inspector. Bookmarked addresses will show in the Memory Inspector as green. From here you can also Freeze any bookmarks. This is helpful for things like health or consumables. Frozen values can be manipulated directly from the inspector. Keep in mind, freezing occurs **1 frame after gameplay.** This means even when frozen, the value will change for atleast one frame before returning to the frozen value. These will always be displayed as yellow. In the future, I'd like to keep on improving this. Resizable window, Exporting/Importing Bookmarks and Real Time On-Screen Display are things I already have in mind.

![memoryinspector-bookmark jpg](https://user-images.githubusercontent.com/8508804/38765606-c41abac4-3f9b-11e8-91a9-65a28a0dc05b.png)

