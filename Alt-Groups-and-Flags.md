There are several tools and options available to a developer. Knowing how to properly utilize them will improve the quality of your sets. For more help regarding these, our [Discord server](https://discord.gg/TdfC3r7) is always open for assistance.

## Achievement Tools
### Groups
Achievements can have groups added to them that can act as alternative requirements to unlock an achievement. These are called *Alt Groups*.

One extremely important thing to note: For an achievement to unlock it must have it's **Core group AND at least one Alt group be true.** If there are no Alt groups present, then only the Core group's conditions need to be true.

**Tip:** Because the Core group always need to be active, typically you would put conditions there that is common among all the alternative requirements. However, one trick you can use to basically ignore needing a Core group is to give it a condition that is always true such as: 

`Mem 0x0001 = Mem 0x0001`

Since the Core group is now always true, and you can now focus on differentiating the Alt groups.

### Special Flags 
A unique property of flagged achievement conditions are that they are always considered **true** unless their comparison is met. In which case, the condition is now **false**.

* `PauseIf` - This will pause activity for all conditions in the same group. Keep in mind this will **not** pause conditions in other groups.
* `ResetIf` - This will reset the hit value of all conditions. Unlike *PauseIf*, this will reset conditions in **all groups.**


#### N64 Special Flags

When developing for **N64**, there are additional *"arithmetic flag operations"* that can be used. These flags are currently exclusive to N64. Please note, any condition with arithmetic flags are always considered **true**, regardless of their comparison values.

* `Add Source` - Will add the value of the source in the field labeled `Memory` to the next achievement condition. The total value will be used in the next achievement condition.
* `Sub Source` - Works similarly to *Add Source*, but will instead subtract the source value.
* `Add Hits` - Will add the current hit count to the next condition. The total hit value will be used in the next achievement condition.

![Add Source Example](https://i.imgur.com/7rMkSNt.png)

In this example, conditions #1 and #2 will have their values (`5` and `3` respectively) added until they reach condition #3. At that point, the value contained in the `Memory` field will be `5 + 3 + 20`, and it's new value will be `28`. Condition #3 will now be *true* and read as:
`28 > 20`