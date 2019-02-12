Achievements can have groups added to them that allow for alternative requirements to unlock an achievement. These are called *Alt Groups*,

When using *Alt groups*, for the achievement to trigger, all the conditions in the *Core group* MUST be true. And then all the conditions of ANY *Alt group* must be true. In other words, each *Alt group* uses ``OR`` logic.

## Example

In this dummy example for Contra (NES) the achievement requires, "While on stage look up or crouch." Lets look at what's in the *Core group* and in the *Alt groups*: 

![image](https://user-images.githubusercontent.com/32706333/48969080-7de44b80-efb6-11e8-88f2-92de405fe306.png)  
In the core group: ``0x18 = 5``. This checks that the player is on stage.

![image](https://user-images.githubusercontent.com/32706333/48969094-9eaca100-efb6-11e8-9f8b-4d64a7aff9b0.png)  
In ``Alt 01``: ``0xbc = 1``. This checks that the player is looking up.

![image](https://user-images.githubusercontent.com/32706333/48969096-b4ba6180-efb6-11e8-9c86-2744509fbb5b.png)  
In ``Alt 02``: ``0xbc = 2``. This checks that the player is crouching.

As long as the player is on stage. The core group is true. If the player looks up, Alt 01 is true. If the player crouches, Alt 02 is true. If core + Alt 01 OR Alt 02 are true, the achievement will trigger.

## Facts about Alt Groups

- To add or remove *Alt groups* click the ``+`` or ``-`` button in the bottom left of the achievement editor.  
![image](https://user-images.githubusercontent.com/32706333/48969436-bdf9fd00-efbb-11e8-98ab-2cc730026836.png) 

- If you want to simply test for **this** ``OR`` **that** you can leave the core group blank and add **this** in ``Alt 01``, and **that** in ``Alt 02``.

- No matter how many ``Alt groups`` an achievement has, if the Core group is true, only one Alt has to be true for the achievement to trigger.

- When using [ResetIf](#resetif) and [PauseIf](#pauseif), PauseIf only pauses the group that it's in, but ResetIf resets hit counts in all groups and prevents achievements from triggering so long as the reset is active.

- **Advanced:** An *Alt group* can have conditions that are NEVER true. When using pauses and resets in an *Alt group* it is possible to create a pausable reset. In other words, a reset that will only reset under certain (paused) conditions. Remember: the reset will affect all group, including your core group. This can be applied to multiple *Alt groups* in the same achievement. Just **make sure** that you have at least one *Alt group* that is will be true. One possible always true condition ``Value 1 = Value 1``.

