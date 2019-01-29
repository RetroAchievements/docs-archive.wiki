The document lays out for developers the rights, responsibilities and rules for fairplay.

**If you are not a dev check [here how to become a developer](How-to-Become-an-Achievement-Developer).**
  
**See Also**: [Users Code of Conduct](Users-Code-of-Conduct).

## Golden Rules

1. Respect your fellow developer and communicate through any issues you have civilly.
2. Make room for other developers to get a chance to work on games they like, in their own way.
3. Anyone can become a developer if they put in the effort.
4. All achievement sets are open for improvement.

## tl;dr - Developers must do the following to keep in good standing
- [State your intention](#so-the-game-is-free-for-you-to-work) to work on games in the forum.
- As soon as you have a [basic plan](#so-the-game-is-free-for-you-to-work) for what you want to do, post it on the forum.
- Keep your work free from [unwelcome concepts](#unwelcome-concepts).
- Use [protective code](#every-achievement-set-must-have) preventing potential cheating and exploits.
- For set revisions, follow the [revision policy](Achievement-Set-Revisions).
- [Resolve tickets](#handling-tickets), and leave notes each time you do.
- Once you publish a set you are giving it over to the community to be [reviewed and reworked over time](#achievementset-ownership).


## Before you Begin

If you find a game you'd like to create achievements for, find out:

### Is the game present on the database?  

*If no*, ask for it to be added on Discord **#help-me** or on our forums and some dev will add it for you (or just add it if you're already a dev). It's essential you choose the right ROM(s) to work with, see [working with the right ROM](Working-with-the-Right-ROM). If you want to work on a ROM hack, check the [achievements for ROM hacks](Achievements-for-ROM-hacks) doc first.

*If yes*, good! Now check if it already has existing achievements. 

### Does the game already have an achievements?  

*If yes*, there is an existing set, don't give up. You can still improve it (add to it, remove from it, rework it, make changes to titles and images, etc.), but you'll need to go through the [revision process](Achievement-Set-Revisions).

*If no*, look deeper. Often there are multiple entries in the database for the same game under different titles. When you know there's no existing set for the game you just need to check if there's another dev working on the game.

**Note:** Only one achievement set is allowed per game per console. This is true in cases of existing official revisions, official and unofficial fix patches, and over language versions. For details see [working with the right ROM](Working-with-the-right-ROM).


### Is another developer working on the game? (And how can you find out?) 
 
First, check the comments on the game. Then the game's official forum topic's recent posts. (You can find the link on the game's page.) You need to check to so we can avoid conflicts between multiple devs working on the same game at once without knowing about it.

*If yes*, it may be possible that the set has been abandoned (has been not worked on for ~2 months or more). Or maybe a developer is still at it. Either way, if you are interested in taking it over or joining the team you must post your desire to work on the set in the forum or in the Discord **#dev** channel, and then work it out with the existing developer. If the set is abandoned and dev doesn't answer you within a few days, you can go ahead. **Rule of Thumb**: When in doubt, consult a mod in Discord or send a message to RAdmin.

*If no*, great! You're free to work!


## So, the game is free for you to work

Before doing any work you must leave a post in the official game's forum topic:

1. declaring your interest on the game,
2. the basic plans on a set for it.

**There's no need to be a complete and detailed plan**, only a simple outline of what your intentions are (your plans will most likely evolve after researching the game's memory). Do this so the community can leave suggestions and provide feedback.

Try to be open to suggestions. If you don't agree with the feedback received, you can go ahead with your concept. But keep the following in mind:

    - You must adhere to the [Basic Achievement Design Guidelines](#basic-achievement-design-guidelines), otherwise your set won't be approved.
    - When you publish your work you are giving it over to the community to be reviewed and reworked over time.

**Once you've done this the game is "locked down" for you to work on it.** If the time comes that you're no longer working on a set, please declare it on the game's topic too.



## Basic Achievement Design Guidelines

### Unwelcome Concepts

You can (and should) be as creative as you can, but there are some concepts that are **NOT** welcome, such as:

- Achievements that require glitches (acceptable in [Bonus sets](Bonus-Sets)).
- Achievements that require two players.
- Achievements that require perfection all game (**maybe** acceptable in [Bonus Sets](Bonus-Sets)).
- Achievements for dying (simply), or playing bad without any purpose.
- Achievements with NSFW content in text or image.
- Achievements popping frequently with little effort from the player.
- Achievements obtainable with zero effort for no meaningful purpose (example: start the game as character X, collect one coin). It's acceptable if there's something fun/historical/interesting you want to address.
- Achievements that require excessive repetitive grinding, such as reaching level 99 in an RPG, for no meaningful purpose (**maybe** acceptable in [Bonus Sets](Bonus-Sets)).
- Achievements that rely entirely on randomness, especially when there are extremely low odds. However, for games where the randomness is a major aspect, it may be appropriate.
- "Secret Achievements", where the players have no indication of what they're going after. If you want to prevent spoilers give at least a clue on the Achievement Title/Description. Otherwise the players will start to search on web or mess with Achievement Editor/Memory Inspector, and in the process they can stumble across even worse spoilers.

With every rule, there's an exception. This is especially true with unwelcome concepts. All unwelcome concepts have some wiggle room. when in doubt consult with the admin team.

### Every Achievement Set MUST Have

**Protection** for situations where the players can get achievements without effort, such as:

- Demo mode;
- Ingame cheat codes;
- Battery saves;
- Passwords.

**See also**: [Achievement Templates](Achievement-Templates) and [Real Examples](Real-Examples) for some well known protection techniques.


### Every Achievement Set SHOULD Have

- At least basic [Rich Presence](Rich-Presence); 
- Game Badges for each achievement; 
- All game page information filled out, and game images uploaded.

**Note**: Rich Presence, Game page information and images, and leaderboards cannot be added until you are a full developer.


### Tools to Help you Succeed

We have a [roadmap](Set-Development-Roadmap) you can use as a guideline to create a good achievement set.  
We also have an [achievement design guide](Achievement-Design) on how to design good achievements, not the technical side but the conceptual. Creating a balanced set is one of the most difficult aspects of development, we have a [set balance guide](Difficulty-Scale-and-Balance) which will help you in thinking about how to create a set that flows.

It is preferable and recommended to work on one set at a time. But if you have more, be open for a teamwork or even delegate the set creation if another dev contacts you.

## Revisions - Working on Sets with Existing Achievements

Revisions, as in working on a set that has existing achievements typically requires community approval by presenting your plan in the forum and in the **#revision-voting** channel in Discord. Not all changes need approval. See [Achievement Set Revisions](Achievement-Set-Revisions) for details.


## Code Notes

You're free to add any code notes you discover to any set without declaring intentions to work on the game. Just be careful to not delete previous notes added by someone else.


## Handling Tickets

**After you've published a set or achievements be prepared for bug reports.**

You're expected to keep your work bug free by appropriately resolving tickets. Respond to all tickets as soon as possible, ideally within a week. This is important as the problem is fresh in the player's mind and you can use them to help discover and resolve the problem.

While resolving tickets, leave a brief summary of how you resolved the player's report. If you have an indication of false report leave a message showing what conclusions you've made, and then close the ticket. **Closing/Resolving a ticket without leaving any comments is an unwelcome attitude.**


## Achievement/Set Ownership

When you publish your work you are giving it over to the community to be reviewed and reworked over time - see [Achievement Set Revisions](Achievement-Set-Revisions). While the original developer does not own published achievements they are still the caretaker in terms of bug fixing and maintenance. If another developer revises the achievement they are the new caretaker of that achievement.


## Feedback about the Developer's Code of Conduct

Although the Developer's Code of Conduct is the result of an intense debate, it's not an immutable document. If you have suggestions for improvements, contact us on our Discord server or send a message to RAdmin.
