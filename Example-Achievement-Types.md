## **WARNING: EVERY GAME IS DIFFERENT!**

Here you'll see examples of some typical achievements. You can use them as inspiration to create your own achievement. But keep in mind the following:

**The memory has different behavior from game to game. EVERY GAME IS DIFFERENT!**


So do **NOT** take these examples as a rule. They are here just for educational purposes.


In these examples we use the following convention **0x_LEVEL** is the memory address with the level ID; **0x_LIFE** is the address used for the character life; **0x_TIME** for time, **0x_ITEM** for getting an item, etc...


## Finish Level N

In this example we want to award when the player finish the level `N` and goes to level `N+1`.

|ID| Special? | Memory   | Cmp | Type  | Mem/Val  | Hits | Comments
|--|----------|----------|-----|-------|----------|------|---------
|1 |          | 0x_LEVEL | =   | Value | 0x_N     | (1)  | entered level `N` at least one time
|2 |          | 0x_LEVEL | =   | Value | 0x_N+1   |      | currently at level `N+1`
|3 |          | 0x_LEVEL | >   | Delta | 0x_LEVEL |      | the level has been increased
|4 | ResetIf  | 0x_LEVEL | =   | Value | 0x_TITLE |      | reset the hit counter when back to title screen

The value **0x_TITLE** means "at game's title screen". You need to `ResetIf` going to the title screen to avoid the awarding at a wrong time.

Here is an example of game flow that could make the achievement trigger at a wrong time if it wasn't for that ReseIf:

1. start the game and reach level 2 (this make the hit counter goes to 1)
2. get a game over while on level 2
3. go back to the title screen
4. use a password for level 3

If not using the ResetIf we will have these conditions:

1. hit level 2: TRUE
2. current level = level 3: TRUE
3. level increased (from title/password screen to level 3): TRUE

And it would be enough to trigger the cheevo (at a wrong time). That's why we're using the `ResetIf` in this example.


## Finish Level N before Time reaches T

In this example we consider a game where the time decreases (e.g.: Super Mario Bros). Adapt it accordingly the time on your game has a different behavior.

We want to award if the player finishes the level `N` while time is greater than `T`.

|ID| Special? | Memory   | Cmp | Type  | Mem/Val  | Hits | Comments
|--|----------|----------|-----|-------|----------|------|---------
|1 |          | 0x_LEVEL | =   | Value | 0x_N     | (1)  | entered level `N` at least one time
|2 |          | 0x_LEVEL | =   | Value | 0x_N+1   |      | currently at level `N+1`
|3 |          | 0x_LEVEL | >   | Delta | 0x_LEVEL |      | the level has been increased
|4 | ResetIf  | 0x_LEVEL | =   | Value | 0x_TITLE |      | reset the hit counter when back to title screen
|5 |          | 0x_TIME  | >=  | Value | 0x_T     |      | time is greater than `T`

**Keep in mind that in  to knowing how the time behaves in game you also need to research how it behaves in memory.**


## Finish Level N without Dying

|ID| Special? | Memory   | Cmp | Type  | Mem/Val  | Hits | Comments
|--|----------|----------|-----|-------|----------|------|---------
|1 |          | 0x_LEVEL | =   | Value | 0x_N     | (1)  | entered level `N` at least one time
|2 |          | 0x_LEVEL | =   | Value | 0x_N+1   |      | currently at level `N+1`
|3 |          | 0x_LEVEL | >   | Delta | 0x_LEVEL |      | the level has been increased
|4 | ResetIf  | 0x_LEVEL | =   | Value | 0x_TITLE |      | reset the hit counter when back to title screen
|5 | ResetIf  | 0x_LIFE  | <   | Delta | 0x_LIFE  |      | life decreased



## Finish Level N with Item

| Special? | Memory   | Cmp | Type  | Mem/Val  | Hits | Comments
|----------|----------|-----|-------|----------|------|---------
|          | 0x_LEVEL | =   | Value | 0x000001 | (1)
|          | 0x_LEVEL | =   | Value | 0x000002
|          | 0x_LEVEL | >   | Delta | 0x_LEVEL
|          | 0x__ITEM | =   | Value | 0x000001 | (1)
| PauseIf  | 0x_LEVEL | >   | Value | 0x000002 |      | Different Level
| ResetIf  | 0x__LIFE | <   | Value | 0x000003 |      | Life decreased
| ResetIf  | 0x_LEVEL | <=  | Value | 0x000000 |      | Game Start



## Finish Level without using Weapon


| Special? | Memory   | Cmp | Type  | Mem/Val  | Hits | Comments
|----------|----------|-----|-------|----------|------|---------
|          | 0x_LEVEL | =   | Value | 0x000001 |  (1)
|          | 0x_LEVEL | =   | Value | 0x000002
|          | 0x_LEVEL | >   | Delta | 0x_LEVEL
|          | 0xHEALTH | =   | Value | 0x000000 |  (1) | Variable on dying
| PauseIf  | 0x_LEVEL | >   | Value | 0x000002 |      | Different Level
| ResetIf  | 0xWEAPON | =   | Value | 0x000010 |      | Weapon used
| ResetIf  | 0x_LEVEL | <=  | Value | 0x000000 |      | Game Start
| PauseIf  | 0x000010 | !=  | Value | 0x000020 |      | Pause until Status
| ResetIf  | 0x000030 | =   | Value | 0x000040 |      | Reset on Status
| PauseIf  | 0x000010 | !=  | Delta | 0x000020 |      | Pause until Event
| ResetIf  | 0x000030 | !=  | Value | 0x000040 |      | Reset of Event/    

