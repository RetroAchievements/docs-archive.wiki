So you want to start to develop some achievements but reading the docs is a boring task, right? If it's your case, keep in mind the following notes:

- **~~Never~~ Avoid to make achievements with only one condition as much as you can**. Otherwise it will most likely pop at the wrong time.

- If the game has a **demo mode** (AI plays the game after you wait a while on the title screen), make sure to find the address for it and add a condition so your achievements don't trigger in demo mode. You'll probably need to know how to use [PauseIf](Achievement-Logic-Features#pauseif) and [ResetIf](Achievement-Logic-Features#resetif).

- **Avoid creating achievements for just entering on a stage.** As it can be earned by a password or a stage select cheat code. Prefer to make achievements for finishing a stage, [like in this template here](Achievement-Templates#finish-level-n). Also, **do not create achievements for just starting a game or "starting a game with character X"**.

- If you wanna create an achievement for getting a specific and unique item in the game, add some conditions to make sure the player got the item where it is supposed to be obtained, [like in this template here](Achievement-Templates#collect-an-item-in-a-specific-level). Otherwise the achievement will be earnable by loading a state.

- **Avoid making too many achievements about simple things that need near to no effort**, for example picking single items which are common in the game, like coins or power ups.

- **Be creative with your achievements**. Those covering unique features and details of the game are the most welcome.

- Try spending the game as much of the time as possible, especially if it's your first attempt on developing achievements. It takes time to know the game more from the inside, and how the memory works there is the best source of ideas for individual achievements.
