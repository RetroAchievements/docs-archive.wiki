WIP Page. Probably going to separate these into the following:
- Content Guidelines: Game Entries
- Content Guidelines: Achievement Sets
- Content Guidelines: Hacks
- Content Guidelines: Subsets
- Content Guidelines: Leaderboards & Rich Presence
- Content Guidelines: Hubs

## Content Guidelines
- [Achievement Set Requirements](#achievement-set-requirements)
- [Recommended but Not Required](#recommended-but-not-required)
- [Unwelcome Concepts](#unwelcome-concepts)

### Achievement Set Requirements
- Content covering up to completion so long as the game can be beaten. Whether it be defeating the final boss, completing a first loop, or completing all puzzles, achievement sets that do not cover at least beating the game are deemed unfinished and therefore subject to demotion. **Arcade-style games where the focus is on high scores (such as Pac-Man and Crystal Castles) are exempt from this rule.**
- All game page information filled out and game images uploaded. The only exception being box art if the game does not actually have one.
- Badges for each achievement (they don't need to be distinct from each other, just don't leave them blank).
- Protection for situations where the players can get achievements without effort, such as:
  - Demo mode;
  - In-game cheat codes;
  - Battery saves;
  - Passwords.

**See also**: [Achievement Templates](Achievement-Templates) and [Real Examples](Real-Examples) for some well known protection techniques.

### Recommended but not required

- Basic [Rich Presence](Rich-Presence) (only available for full-devs).
- Leaderboards for scores and time challenges.
- Missable achievements flagged, especially for RPGs and long games. 
    - Use `[m]` in the end of achievement's title to flag it as missable.
- An achievement guide. Guides can be created and posted [here](https://github.com/RetroAchievements/guides/wiki). 
- For games with text-triggered achievements (especially RPGs) it's recommend to find an event flag instead of hooking onto text or text ID. Text presentation varies between regional versions making multi-region support difficult.

### Unwelcome Concepts

You can (and should) be as creative as you can, but there are some concepts that are **NOT** welcome for achievements, such as:

1. Require Glitches/Bugs<sup>1</sup> (acceptable in [Bonus sets](Bonus-Sets)). 
2. Require two players (acceptable in "Multi" sets).
3. Require perfection all game (**maybe** acceptable in [Bonus Sets](Bonus-Sets)).
4. Dying (simply), or playing bad without any purpose (acceptable for extra content like special cutscene).
5. NSFW content in text or image.
6. Achievements popping frequently with little effort from the player (including multiple achievements for doing the same task, such as one for beating a boss and another one for getting the item left by the boss, etc.)
7. Achievements obtainable with zero effort for no meaningful purpose (example: start the game as character X, collect one coin, watch a video). It's acceptable if there's something fun/historical/interesting you want to address.
8. Require excessive repetitive grinding, such as reaching level 99 in an RPG, for no meaningful purpose (**maybe** acceptable in [Bonus Sets](Bonus-Sets)).
9. Rely entirely on randomness, especially when there are extremely low odds. However, for games where the randomness is a major aspect, it may be appropriate.
10. "Secret Achievements", where the players have no indication of what they're going after. If you want to prevent spoilers give at least a clue on the Achievement Title/Description. Otherwise the players will start to search on web or mess with Achievement Editor/Memory Inspector, and in the process they can stumble across even worse spoilers.
11. Sets for games that lack gameplay (videos, music visualizers, jukeboxes, etc.) won't be accepted without explicit approval. Approval will be handled via a vote by the Dev-Compliance team on the Discord server, and requires implementation of sufficiently creative concepts. Book sets are still allowed, but must be worth 0 points. Example: SporyTike's GBA Video Series was presented with the idea to include a leaderboard quiz at the end of each episode. This unique plan involved gameplay past pressing start and was approved.
12. Sets for compilations featuring games that share the same console as the compilation. An example of this is 6-Pak for Genesis/Mega Drive, which contains six Genesis/Mega Drive games.
13. Prototypes/Beta sets if there is no discernible unique content from the main game. (This is just an extension of the demo rule).

<sup>1</sup> Glitches/Bugs are errors within a game's code which often cause unintended behavior. Examples are memory overflow, incorrectly loaded levels, and clipping into objects.

**Note**: With every rule, there are exceptions. This is especially true with unwelcome concepts. All unwelcome concepts have some wiggle room, so when in doubt, consult with the admin team.
