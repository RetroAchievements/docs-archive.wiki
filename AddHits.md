**Note**: most likely this technique is not needed for simple games. So, it's not mandatory for jr-devs.

The `AddHits` can be chosen in the Flag column of the Achievement Editor

Adds the hit count for the current condition to the next achievement condition. The total hit count will be used when determining if the target hit count for the next non-`Add Hits` condition is met. If the next non-`Add Hits` condition does not have a hit target, the `Add Hits` condition has no effect on the achievement.

All fields are supported on an `Add Hits` condition. If the condition is met, the hit count for the condition is incremented (and will stop incrementing if a target hit count is specified). 

The `Add Hits` condition does not have to be true for the achievement to trigger. The next non-`Add Hits` condition does, which is affected by the `Add Hits` condition.
