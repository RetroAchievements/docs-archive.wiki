### This page is very much WIP ###

[//]: # (Hey televandalist, please do not add a page to the `_Sidebar` if it's still a work-in-progress. Thanks! )



# What is ROM Linking?

ROM linking is the process of attaching a specific ROM's md5 hash to a game entry in the database. When loading a ROM that is currently in the database, the game will start up and the achievements will load. When attempting to load a ROM that contains an md5 not present in the database, users will be presented with the following prompt:

![](https://i.lensdump.com/i/AGKFx2.png)

It is important to remember that even though the md5 is not recognized by the emulator's RA Toolkit, it does not necessarily mean that the associated game is absent from the database. This guide will show you how to thoroughly check to see if a game is in the database, how to deal with various issues that may occur, and most of all: help keep the database clean and organized for _everyone_.

# Adding a Game to the Database

1. When you want to add a game to the database, it is important to remember that just because you have not seen a game on the site, it does not mean that it is not there. There are multiple ways to check for a game's presence on the site:

   - **Use the Site Search Function**
      - ![](https://i.lensdump.com/i/W8GLJH.png)
      - The search function is located in the upper-right section of any given page on the retroachievement website, just below your login status. 

   - **Try to Load the Rom** 
      - If the prompt shown above pops up, then go through the drop-down list. 
         - Be sure to check for alternate titles. _Example: Crusader of Centry (USA) is also known as Soleil in Europe and Shin Sōseiki Ragnacënty in Japan)_ 
         - Check for article placement. _Example: if you do not see "The Legend of Zelda", be sure to check for "Legend of Zelda, The"_


   - **Use the Achievement Inspector** 
      - This is very similar to the method above, except that it is not necessary to run an unknown ROM and you will have access to all known console IDs and all of their linked game entries. 
      - [The Achievement Inspector](http://retroachievements.org/achievementinspector.php) is visible on the website for those who have developer status.  

   - **Ask a Database Manager**
      - `(todo: add info, see if directly listing specific users is allowed)`

2. If the game is nowhere to be seen on the site or drop-down list, the next step is to check and see if there is an available `~Z~` entry. See [Explanation of `~Z~` Entries](https://github.com/RetroAchievements/docs/wiki/ROM-Linking#explanation-of-zentries). 

   * If there is a `~Z~` tag available: 
   - `(todo:add info)`

   * If there is NOT a `~Z~` tag available:
   - `(todo:add info)`

   * [Example video for seeing if a game is in the database and linking the ROM to a `~Z~` entry](https://youtu.be/Pvvmieg3X2w)

# Explanation of `~Z~`Entries
The `~Z~` tag started as an effort to push all of the database's improper game entries to the bottom of the drop-down lists so they would be 'out-of-sight-out-of-mind' for when developers wanted to link a game. However, after discovering just how many of these entries there were, it was decided that it would be much healthier for the site if those entries were reassigned to become legitimate entries.

## What Constitutes a 'Bad/Improper Entry'?` 
The following have been unlinked and renamed with `~Z~` tags:
* Duplicates - Often they are misspellings, regional variants that do not warrant their own entry (see [ROM Selection](https://github.com/RetroAchievements/docs/wiki/Working-with-the-right-ROM#rom-selection)), and/or have additional characters that seem to only be there because the original entry's name was in use.
* [Bad Rom], [Wrong Rom], etc. entries - Occasionally, mistakes are made in linking and an additional page is created by mistake. Some developers will mark these as such, but not include a `~Z~` tag.
* Examples of Reassignments:
![](https://i.lensdump.com/i/AG7GlF.png)

## What Do the Different`~Z~` Letter Codes Mean?
Below is a table that explains what each letter code means and the order in which they should be used for reassignments:

Code            | Example              | Meaning                           | Tier |
----------------|----------------------|-----------------------------------|------|
No Letter Code  | `~Z~ No Hash 001`    | Entry is completely blank         | 1    |
Letter Code: WC | `~Z~ No Hash WC 001` | Entry has wall comments           | 2    |
Letter Code: FP | `~Z~ No Hash FP 001` | Entry has a Forum Post            | 3    |
Letter Code: CN | `~Z~ No Hash CN 001` | Entry has Code Notes              | 4    |
Letter Code: UN | `~Z~ No Hash UN 001` | Entry has Unofficial Achievements | 5    | 


_Notes: These letter codes only apply to `~Z~` entries. Also, higher tiers may include traits of lower tiers_
1. __No Letter Code__ - These should be priority when looking for a page to reassign. They are completely blank and nothing will be affected.
2. __Letter Code: WC__ - These should only be used if there are no entries without a letter code. They have at least one wall comment on the game page. Harmless, but may confuse the poster once the page is reassigned. Contacting the poster and letting them know should handle any issues that may arise.
3. __Letter Code: FP__ - These have are game pages that have a forum post. Like wall comments, additional comments after a reassignment may confuse the poster. It is best to let admin know that the forum post needs to be edited to reflect the game page reassignment, or deleted completely so a fresh one can be made.
4. __Letter Code: CN__ - These entries have code notes associated to them. You will most likely not need to reassign a page under these codes. Code Notes are slowly, but surely, being transferred to the correct pages. After this happens, the page is renamed to fit one of the lower three tiers.
5. __Letter Code: UN__ - These entries have unofficial achievements associated with them. There are only a few of these in the database and should be avoided for now. If they are all that is left in a console's `~Z~` list, then it is best to just make a new entry and leave these be. 

# Troubleshooting
- `"The hash is linked to the wrong game on the site."`
- `"I tried to link the ROM to an existing entry, but it created a new entry instead."`
- `"I found a page that should not be there, what should I do?"`

# hash-link-log on Discord
- When linking or unlinking a hash from the database, it is very helpful to make note of it in the `#hash-link-log` channel on the Discord server. 
- How to format a hash addition or removal to the database:
   - ![](https://i.lensdump.com/i/AGOdzo.png)
- [Example Video](https://youtu.be/qcPLRZLznE8)
   

=== Tables with complex headers ===

Tables with more complex headers than before now sort correctly. For example:

{| class="wikitable sortable"
|-
! rowspan=2 | name
! colspan=2 | data columns
! rowspan=2 | another column
|-
! data
! more data
|-
| cats
| 273
| 53
| 1
|-
| dogs
| 65
| 8,492
| 2
|-
| mice
| 1,649
| 548
| 3
|}
