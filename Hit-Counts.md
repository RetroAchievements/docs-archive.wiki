In the Achievement Editor, the field on the far right side is Hit Count.
![image](https://user-images.githubusercontent.com/32706333/48969526-38774c80-efbd-11e8-98ec-9d6c16dba022.png)


The default is Zero, which means the condition must be true for the achievement to trigger.

If you set a target hit count, like 5, it means the condition must be true for at least that many frames, and once that hit count target is met, it doesn't need to be met again at any other time.

**PLEASE NOTE**: if a condition has a non-zero hit count, and reaches the number required, this condition is no longer tested. It  remains true, **UNLESS** you have a [`ResetIf`](ResetIf-Flag), which we will discuss below.

Conditions with [`Reset If`](ResetIf-Flag) and [`PauseIf`](PauseIf-Flag) flags can also have hits. Follow the links for details.

In the [Real Examples](Real-Examples) section there are two examples good examples:

- [Using Hit Counts as a Timer](Using-Hit-Counts-as-a-Timer)
- [Using Delta Values and Hit Counts to Detect an Increment](Using-Delta-Values-and-Hit-Counts-to-Detect-an-Increment)
- [Simple Example of How to Avoid Load State Abusing](Simple-Example-of-How-to-Avoid-Load-State-Abusing)
