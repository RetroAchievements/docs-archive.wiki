In this example you'll see how to circumvent the problem of a counter incrementing twice in the same frame by combining [SubSource](SubSource-Flag) and [AddHits](AddHits-Flag).

In the Game Boy Advance library there's a Christmas platformer game called [Santa Claus Jr. Advance](http://retroachievements.org/Game/7152). There are some achievements for collecting all 99 candy canes in each one of the bonus stages.

These achievements were supposed to be quite simple, like this:

ID | Special? | Memory   | Cmp | Type  | Mem/Val | Hits
---|----------|----------|-----|-------|---------|-----
 1 |          | 0xCANDIES| !=  | Delta | 0xCANDIES| (99)
 2 | ResetIf  | 0xSTAGE  | !=  | Value | 0xBONUS |

Which translates into "check if the candy canes counter changed 99 times in the bonus stage".

**Note**: we're using `0xCANDIES != Delta 0xCANDIES` (using `!=`, and not `>`) cause when the player has 99 candies and collect one more, the counter goes to zero.

However, there is an aspect in this game (and many others) where the if the player collect 2 candy canes simultaneously the counter is increased by 2 in the same frame. Unfortunately it happens more frequently than expected. When it happens the hit counter is increased by one while the candy counter is increased by two. Which, obviously, ruins the logic used above.

In order to circumvent this issue we have to use the technique about [using SubSource to count specific increments](SubSource-Flag#using-subsource-to-count-specific-increments) combined with the [`AddHits` flag](AddHits-Flag).

Let's take a look at the achievement logic and then we'll see the explanation:

**Addresses**

* `0x80dc`: Candy Canes counter.
* `0x809c`: Stage ID.

So the structure of the achievement was simply supposed to be like this:

![](https://i.imgur.com/ufPTDF3.png)

**Conditions**

1. Together with condition 2, is a trick used to check if `0xCANDIES - Delta 0xCANDIES = 2`. In other words, the candy counter was incremented by two.

2. Used together with condition 1 (as explained above) and 3. As explained in [its respective page](AddHits-Flag), when the `AddHits` condition is true, the hit counter in the next condition is incremented. Therefore, in our example here, when condition 2 is true, the hitcounter in condition 3 is incremented.

3. Count when the candy counter changes.

4. Reset the counter if not in the Bonus stage.

All these conditions could be translated as "while in the bonus stage, trigger the achievement if the candy counter changes 99 times, and if the candy counter is incremented by 2 in the same frame, count an extra change in the candy counter."
