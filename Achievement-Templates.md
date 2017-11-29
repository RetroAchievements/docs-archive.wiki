## **WARNING: EVERY GAME IS DIFFERENT!**

Here you'll see examples of some typical achievements. You can use them as inspiration to create your own achievement. But keep in mind the following:

**The memory has different behavior from game to game. EVERY GAME IS DIFFERENT!**


So do **NOT** take these examples as a rule. They are here just for educational purposes.


In these examples we use the following convention **0xLEVEL** is the memory address with the level ID; **0xLIFE** is the address used for the character life; **0xTIME** for time, **0xITEM** for getting an item, etc...


## Finish Level N

In this example we want to award when the player finish the level `N` and goes to level `N+1`.

ID | Special? | Memory   | Cmp | Type  | Mem/Val | Hits
---|----------|----------|-----|-------|---------|-----
 1 |          | 0xLEVEL  | =   | Value | N       | (1)
 2 |          | 0xLEVEL  | =   | Value | N+1     |
 3 |          | 0xLEVEL  | >   | Delta | 0xLEVEL |
 4 | ResetIf  | 0xLEVEL  | =   | Value | TITLE   |

**Conditions**

1. on level `N` at least one time
2. currently at level `N+1`
3. the level has been increased
4. reset the hit counter when back to title screen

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

ID | Special? | Memory   | Cmp | Type  | Mem/Val | Hits
---|----------|----------|-----|-------|---------|-----
 1 |          | 0xLEVEL  | =   | Value | N       | (1)
 2 |          | 0xLEVEL  | =   | Value | N+1     |
 3 |          | 0xLEVEL  | >   | Delta | 0xLEVEL |
 4 | ResetIf  | 0xLEVEL  | =   | Value | TITLE   |
 5 |          | 0xTIME   | >=  | Value | T       |

**Conditions**

Conditions 1-4 are the same as [Finish Level N](#finish-level-n) template.

5. time is greater than `T`

**Keep in mind that besides knowing how the time behaves in game you also need to research how it behaves in memory.**


## Finish Level N without Dying

ID | Special? | Memory   | Cmp | Type  | Mem/Val | Hits
---|----------|----------|-----|-------|---------|-----
 1 |          | 0xLEVEL  | =   | Value | N       | (1)
 2 |          | 0xLEVEL  | =   | Value | N+1     |
 3 |          | 0xLEVEL  | >   | Delta | 0xLEVEL |
 4 | ResetIf  | 0xLEVEL  | =   | Value | TITLE   |
 5 | ResetIf  | 0xLIFE   | <   | Delta | 0xLIFE  |

**Conditions**

Conditions 1-4 are the same as [Finish Level N](#finish-level-n) template.

5. reset hit cout if life decreased



## Finish Level N with Item

ID | Special? | Memory   | Cmp | Type  | Mem/Val | Hits
---|----------|----------|-----|-------|---------|-----
 1 |          | 0xLEVEL  | =   | Value | N       | (1)
 2 |          | 0xLEVEL  | =   | Value | N+1     |
 3 |          | 0xLEVEL  | >   | Delta | 0xLEVEL |
 4 | ResetIf  | 0xLEVEL  | =   | Value | TITLE   |
 5 |          | 0xITEM   | =   | Value | TRUE    |

**Conditions**

Conditions 1-4 are the same as [Finish Level N](#finish-level-n) template.

5. the player have the item



## Finish Level N without using Weapon

ID | Special? | Memory   | Cmp | Type  | Mem/Val | Hits
---|----------|----------|-----|-------|---------|-----
 1 |          | 0xLEVEL  | =   | Value | N       | (1)
 2 |          | 0xLEVEL  | =   | Value | N+1     |
 3 |          | 0xLEVEL  | >   | Delta | 0xLEVEL |
 4 | ResetIf  | 0xLEVEL  | =   | Value | TITLE   |
 5 | ResetIf  | 0xWEAPON | =   | Value | TRUE    |

**Conditions**

Conditions 1-4 are the same as [Finish Level N](#finish-level-n) template.

5. reset hit count if the weapon was used


## Battery Save Protected Collect Item

Here's a way to check if an item is collected in the level it is supposed to be collected. It avoids awarding an "get item X" by loading a savestate where the item was already collected.

ID | Special? | Memory   | Cmp | Type  | Mem/Val      | Hits
---|----------|----------|-----|-------|--------------|-----
 1 |          | 0xITEM   | =   | Value | FALSE        | (1)
 2 | ResetIf  | 0xLEVEL  | !=  | Value | collect level|
 3 |          | 0xITEM   | =   | Value | TRUE         |


**Conditions**

1. do not have the item at least once
2. reset hit counter if in a level different than the one where the item must be obtained
3. have the item

Conditions 1 and 2 together mean "arrived the level without the item". And then the condition 3 checks if the player has the item.

Even if the player loads a savestate and goes to the required level they will not be able to add hits to condition 1, thus they can't get it except in normal gameplay.  

It does not necessarily have to be level id. There are other ways to approach this problem, for example a unique Mem/Val that only occur on collection. Etc.