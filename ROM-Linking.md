### This page is very much WIP ###

## What is ROM Linking?

When attempting to load a ROM that contains an md5 not present in RA's database, users will be presented with the following prompt:

![](https://i.lensdump.com/i/AGKFx2.png)

It is important to remember that even though the md5 is not recognized by the emulator's RA Toolkit, it does not necessarily mean that the associated game is absent from RA's database. This guide will show you how to thoroughly check to see if a game is in the database, how to deal with various issues that may occur, and most of all: help keep the database clean and organized for _everyone_.

## Checking for a Game in the Database

When you want to add a game to the database, it is important to remember that just because you have not seen a game on the site, it does not mean that it is not there. There are multiple ways to check for a game's presence on the site:

* Use the site's search function.
`(todo: add info)`

* Try loading the ROM. 
If the prompt shown above pops up, then go through the drop-down list. Be sure to check for alternate titles (For Example: Crusader of Centry (USA) is also known as Soleil in Europe and Shin Sōseiki Ragnacënty in Japan) as well as article placement (For example: if you do not see "The Legend of Zelda", be sure to check for "Legend of Zelda, The".
`(todo: add image examples)`

* Use the Achievement Inspector
This is very similar to the method above, except that it is not necessary to run an unknown ROM and you will have access to all known console IDs and all of their linked game entries. [The Achievement Inspector](http://retroachievements.org/achievementinspector.php) is visible on the website for those who have developer status.  

* Ask a Database Manager
`(todo: add info, see if directly listing specific users is allowed)`

If the game is nowhere to be seen on the site or drop-down list, the next step is to check and see if there is an available `~Z~` entry. See [Explanation of `~Z~` Entries](https://github.com/RetroAchievements/docs/wiki/ROM-Linking#explanation-of-zentries). 

* If there is a `~Z~` tag available: `(todo:add info)`

* If there is NOT a `~Z~` tag available: `(todo:add info)`

## Explanation of `~Z~`Entries
The `~Z~` tag started as an effort to push all of the database's bad game entries to the bottom of the drop-down lists so they would be 'out-of-sight-out-of-mind' for when developers wanted to link a game. However, after discovering just how many bad entries there were, it was decided that it would be much healthier for the site if those bad entries were reassigned to become good entries. `(todo: rewrite this to sound more professional and less dum-dum)`

`What constitutes a 'bad entry'?` 

## What Do the Different`~Z~` Letter Codes Mean?
Below is a table that explains what each letter code means and why they are used.

Code            | Example              | Meaning                           | Tier |
----------------|----------------------|-----------------------------------|------|
No Letter Code  | `~Z~ No Hash 001`    | Entry is completely blank         | 1    |
     WC         | `~Z~ No Hash WC 001` | Entry has wall comments           | 2    |
     FP         | `~Z~ No Hash FP 001` | Entry has a Forum Post            | 3    |
     CN         | `~Z~ No Hash CN 001` | Entry has Code Notes              | 4    |
     UN         | `~Z~ No Hash UN 001` | Entry has Unofficial Achievements | 5    | 

`Why there are so many more ~Z~ entries for SNES than other consoles.`

Examples of Reassignments:
![](https://i.lensdump.com/i/AG7GlF.png)

## Troubleshooting
`"The hash is linked to the wrong game on the site."`

`"I tried to link the ROM to an existing entry, but it created a new entry instead."`

`"I found a page that should not be there, what should I do?"`

## hash-link-log on Discord

