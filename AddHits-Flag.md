**Note**: most likely this technique is not needed for simple games. So, it's not mandatory for jr-devs.

The `AddHits` can be chosen in the Flag column of the Achievement Editor

When a condition with the `AddHits` flag is true, the hit counter of the next non-`AddHits` condition is incremented.

If the next non-`AddHits` condition does not have a hit target, the `AddHits` condition has no effect on the achievement.

The `AddHits` condition does not have to be true for the achievement to trigger, but the next non-`AddHits` condition does, which is affected by the `AddHits` condition.
