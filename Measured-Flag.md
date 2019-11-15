`Measured` marks a condition for tracking progress. It adds a progress bar to the achievement overlay to inform the user how close they are to completing an achievement. As the user expects an achievement to trigger when the progress bar is full, it is expected that any other conditions in the achievement should be true most of the time.

If placed on a condition with a required [HitCount](Hit-Counts), the target value is the required HitCount and the current value is the current HitCount. [`AddHits`](AddHits-Flag) can be used.

If placed on a condition without a HitCount, the target value is the constant on the right side of the condition and the current value is the evaluation of the left side of the condition. [`AddSource`](AddSource-Flag) and [`SubSource`](SubSource-Flag) can be used.

If multiple conditions are marked as `Measured` and have the same target value, the current value will be the maximum of all the `Measured` conditions.

If multiple conditions are marked as `Measured` and have different target values, a Parse Error -22 will occur.

Note that progress for Measured values is reported at the time of examination and may actually go down depending on the current value (Hit Count could be reset, or comparison value decreases).
