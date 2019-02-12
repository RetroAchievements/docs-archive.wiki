There are several tools and options available to a developer. Knowing how to properly utilize them will improve the quality of your sets. These tools/options can be used in the Achievement Editor:

![achievement_editor](https://user-images.githubusercontent.com/8508804/33130013-0eb07d96-cf79-11e7-8f73-6d737dfe5e16.png)

For more help regarding these, our [Discord server](https://discord.gg/dq2E4hE) is always open for assistance.


## Hit Counts

In the Achievement Editor, the field on the far right side is Hit Count.
![image](https://user-images.githubusercontent.com/32706333/48969526-38774c80-efbd-11e8-98ec-9d6c16dba022.png)


The default is Zero, which means the condition must be true for the achievement to trigger.

If you set a target hit count, like 5, it means the condition must be true for at least that many frames, and once that hit count target is met, it doesn't need to be met again at any other time.

**PLEASE NOTE**: if a condition has a non-zero hit count, and reaches the number required, this condition is no longer tested. It  remains true, **UNLESS** you have a [`ResetIf`](#ResetIf), which we will discuss below.

Conditions with [`Reset If`](#ResetIf) and [`PauseIf`](#PauseIf) flags can also have hits. Follow the links for details.

### Examples

- [Using hit counts as a timer](Using-Hit-Counts-and-ResetIf)
- [Using hit counts and delta to detect a status being changed multiple times](Using-Delta-Values-and-ResetIf)


## Delta Values

A `Delta` value is the previous frame's value. **Note**: when you use `Delta` it is implicit that you are referring to an address and not a value.

Examples of how it can be used:

- Detect if the level has been increased: `level > delta level`. It means "current level  is greater than the previous frame's level".
- Detect damage: `health < delta health`. It means "current health is smaller than the previous frame's health". Or you can just make the previous frame's value a requirement. `health delta = 1` means "the previous frame's value for health must be 1 when the achievement pops up."

In the [Real Examples](Real-Examples) section there are two examples good examples:

- [Using Delta Values and ResetIf](Using-Delta-Values-and-ResetIf)
- [Simple Example of How to Avoid Load State Abusing](Simple-Example-of-How-to-Avoid-Load-State-Abusing)


## Flags

In the Achievement Editor, it's the field titled as **Flag**

![image](https://user-images.githubusercontent.com/32706333/48969671-0e268e80-efbf-11e8-9425-2a0b376de490.png)


### `ResetIf`

If the associated condition is true, **all** [hit counts](#hit-counts) in the achievement will be reset to 0. This includes hit counts in other groups (more about [groups](#groups) below).

The achievement will not trigger if one or more `ResetIf` conditions is true, even if there are no conditions with hit count targets.

You can see many examples of `ResetIf` in the [Real Examples page](Real-Examples).

#### `ResetIf` with hit counts

A `Reset If` condition with a hit count will only trigger when the hit count target is met.

**Note**: If another `ResetIf` condition is met, all conditions, including the `ResetIf` with the hit count will have their hit counts reset to 0.

It is very common to use a condition with a hit count of 1 as a start marker for an achievement, and use a `ResetIf` to cancel the achievement before the end condition is met. A common example is a damageless achievement: "From start of (level/battle), reset if damage taken, trigger at end of (level/battle)". When the start condition is true, a hit count is captured. If it's still set when the end condition is true, the achievement triggers. If the `ResetIf` condition triggers, the hit count on the start condition is set back to zero, which makes the condition false when evaluating the state when the end condition is true, and the achievement will not trigger.


### `PauseIf`

While true, the `PauseIf` pauses activity for all conditions **in the same group**. It *does not* pause conditions in other groups (more about [groups](#groups) below).

**Note**: keep in mind that *all conditions* in the sentence above includes `ResetIf` conditions! In other words **`ResetIf` won't work while a `PauseIf` is active**.

The `PauseIf` is usually used to prevent hit counts from going up during a specific situation (like pausing the game). It's used when you want to keep previously earned hit count, but don't want to increment it or reset it while something else is going on.


#### `PauseIf` with hit counts

A `PauseIf` condition with a hit count target will only trigger when the hit count target is met. Once the hit count target is met, the group **remains paused until a `ResetIf` condition in *another* group is true** or until the game is reset. A `PauseIf` without a hit count will unpause when the condition is no longer true.


### `Add Source`

**Note**: most likely this technique is not needed for simple games. So, it's not mandatory for jr-devs.

When a condition has the `Add Source` flag, the value on that memory address is added to the value of the address on the condition right below, and the comparison is made on the condition below the one with the `Add Source` flag. It may sound a bit confusing, but the example below will clarify how this works:

![Add Source Example](https://user-images.githubusercontent.com/8508804/42702176-169aaf44-869f-11e8-979c-487a040e0145.png)

In this example the value in `0x8010` will be added to the value in `0x8020` and the comparison is if this sum is greater than zero.

If the value in `0x8010` is `1` and the value in `0x8020` is `2`, the comparison will be `1 + 2 > 0`, or `3 > 0`.

**Note**:  All the comparison fields on the condition with the `Add Source` flag are ignored.

Trying to summarize the explanation in an image:

![Add Source Explained](https://user-images.githubusercontent.com/8508804/42702180-1712bca0-869f-11e8-9949-11021fa891bb.png)

**Note**: you can use the `Add Source` flag to sum more addresses, like in the example below:

![addsource1](https://user-images.githubusercontent.com/8508804/42702178-16c6d97a-869f-11e8-9c0d-84ef42ec4867.png)


### `Sub Source`

**Note**: most likely this technique is not needed for simple games. So, it's not mandatory for jr-devs.

Works similarly to `Add Source`, but the `Sub Source` flag makes the value in the memory address have a negative value.

**Note 1**: `Sub Source` is **NOT** a subtraction flag. It just makes the value be negative.

**Note 2**: The final line (without `Add Source` or `Sub Source`) is still **added** for the final comparison. 

Using that [`Add Source` usecase example](#add-source), if we replaced it with the `Sub Source` and with the same values (`value(0x8010) = 1` and `value(0x8020) = 2`), the comparison would be `-1 + 2 > 0`, or `1 > 0`.

Sub Source can also be used to track specific increases in addresses. The condition below states that the current value in address `0x00cbd6` less `30` (`0x1e` in hexadecimal) must be equal previous value of that same address. Effectively, this means that the condition is true whenever the value in address `0x00cbd6` increases by exactly 30.

![Sub Source Real Example](https://user-images.githubusercontent.com/45195781/48763632-b2d16500-ec7b-11e8-9a8e-e200eff50ea9.png)


### Checking for a negative result

If the result of your Sub Source operation is a negative number, it is possible to check for it. This is how negative numbers are represented:

- `-1` is `0xFFFFFFFF`
- `-2` is `0xFFFFFFFE`
- `-3` is `0xFFFFFFFD`
- `-4` is `0xFFFFFFFC`
- `-5` is `0xFFFFFFFB`
- `-6` is `0xFFFFFFFA`
- `-7` is `0xFFFFFFF9`
- and so on...

So, let's say you want to check if `value(0x8010) = 1` minus `value(0x8020) = 2` equals `-1`. This is how you would do it:

![Sub Source negative numbers](https://i.imgur.com/MbRcoIN.png)

This means `-2 + 1 = -1`, which is true.

**Advanced**: it is also possible to use straight negative numbers in the left section of your Sub/Add Source operations. To do so, remember to change the Type from `Mem` to `Value`, and use the values as explained above, such as `0xFFFFFFE5` for `-27`, and `0xFFFFFFE3` for `-29`, for example:

![Sub Source negative numbers 2](https://i.imgur.com/JKOnNal.png)

This means `-2 + (-27) = -29`, which is `-2 - 27 = -29`, which is true.

Take care, though, if you use a straight negative number in a Sub Source flag, it will result in a double negative, turning the number back to positive. Take a look:

![Sub Source negative numbers 3](https://i.imgur.com/KFjS0c7.png)

This means `- (-2) + (-27) = -29`, which is `2 - 27 = -29`, which is `-25 = -29`, which is false.


### `Add Hits`

**Note**: most likely this technique is not needed for simple games. So, it's not mandatory for jr-devs.

Adds the hit count for the current condition to the next achievement condition. The total hit count will be used when determining if the target hit count for the next non-`Add Hits` condition is met. If the next non-`Add Hits` condition does not have a hit target, the `Add Hits` condition has no effect on the achievement.

All fields are supported on an `Add Hits` condition. If the condition is met, the hit count for the condition is incremented (and will stop incrementing if a target hit count is specified). 

The `Add Hits` condition does not have to be true for the achievement to trigger. The next non-`Add Hits` condition does, which is affected by the `Add Hits` condition.


### Combining Flags

`ResetIf` and `PauseIf` can be applied to a condition following any number of `Add Hits`, `Add Source`, or `Sub Source` conditions. 

Going back to the [`Add Source` example](#add-source) above, if `ResetIf` were applied to condition 2, the achievement would reset because `1 + 2 > 0`.


## Alt Groups

Achievements can have groups added to them that allow for alternative requirements to unlock an achievement. These are called *Alt Groups*,

When using *Alt groups*, for the achievement to trigger, all the conditions in the *Core group* MUST be true. And then all the conditions of ANY *Alt group* must be true. In other words, each *Alt group* uses ``OR`` logic.

#### Example

In this dummy example for Contra (NES) the achievement requires, "While on stage look up or crouch." Lets look at what's in the *Core group* and in the *Alt groups*: 

![image](https://user-images.githubusercontent.com/32706333/48969080-7de44b80-efb6-11e8-88f2-92de405fe306.png)  
In the core group: ``0x18 = 5``. This checks that the player is on stage.

![image](https://user-images.githubusercontent.com/32706333/48969094-9eaca100-efb6-11e8-9f8b-4d64a7aff9b0.png)  
In ``Alt 01``: ``0xbc = 1``. This checks that the player is looking up.

![image](https://user-images.githubusercontent.com/32706333/48969096-b4ba6180-efb6-11e8-9c86-2744509fbb5b.png)  
In ``Alt 02``: ``0xbc = 2``. This checks that the player is crouching.

As long as the player is on stage. The core group is true. If the player looks up, Alt 01 is true. If the player crouches, Alt 02 is true. If core + Alt 01 OR Alt 02 are true, the achievement will trigger.

#### Facts about Alt Groups

- To add or remove *Alt groups* click the ``+`` or ``-`` button in the bottom left of the achievement editor.  
![image](https://user-images.githubusercontent.com/32706333/48969436-bdf9fd00-efbb-11e8-98ab-2cc730026836.png) 

- If you want to simply test for **this** ``OR`` **that** you can leave the core group blank and add **this** in ``Alt 01``, and **that** in ``Alt 02``.

- No matter how many ``Alt groups`` an achievement has, if the Core group is true, only one Alt has to be true for the achievement to trigger.

- When using [ResetIf](#resetif) and [PauseIf](#pauseif), PauseIf only pauses the group that it's in, but ResetIf resets hit counts in all groups and prevents achievements from triggering so long as the reset is active.

- **Advanced:** An *Alt group* can have conditions that are NEVER true. When using pauses and resets in an *Alt group* it is possible to create a pausable reset. In other words, a reset that will only reset under certain (paused) conditions. Remember: the reset will affect all group, including your core group. This can be applied to multiple *Alt groups* in the same achievement. Just **make sure** that you have at least one *Alt group* that is will be true. One possible always true condition ``Value 1 = Value 1``.


## Minimum required versions

| Feature | RA_Integration | RetroArch |
| ------- |:--------------:|:---------:|
| ResetIf HitCount | 0.073 | 1.7.4 |
| PauseIf HitCount | 0.073 | 1.7.4 |
| Leaderboard Cancel AND | 0.073 | 1.7.0 |
| Leaderboard OR | 0.073 | 1.7.4 |
| Delay achievement processing on load | 0.073 | 1.7.4? |
| Full 32-bit value support | 0.073 | 1.7.0 |