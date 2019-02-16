In the Game Boy Advance library there's a Christmas platformer game called [Santa Claus Jr. Advance](http://retroachievements.org/Game/7152). There's two things worth noting about this game here:

* You can collect candy canes in the stages, and when you collect 100 of these, you earn an extra life.
* This game is divided into 11 worlds, and each world is divided into 3 stages. In 8 of these 11 worlds there's a bonus stage, where you can access it via a hidden little portal anywhere in that world.

Each of these bonus stages are a short platform section with plenty of candy canes and a strict time constraint. You're only able to collect every candy cane in these bonus stages if you play them very well. It was natural, then, to create achievements to collect every candy cane in these bonus stages.

These achievements were supposed to be quite simple code-wise. We would only need these two addresses:

* `0x80dc`: Candy Canes counter.
* `0x809c`: Stage ID (any regular or bonus stage have their own unique ID).

So the structure of the achievement was simply supposed to be this:

![](https://i.imgur.com/Ti3Mtkn.png)

Which translates into "check if the candy canes counter changed 99 times in the bonus stage".

There was a problem, though: sometimes the player can collect 2 candy canes in the same frame (which happens quite often). This means in these situations our hit counter would only increase by 1 when in fact 2 candy canes were collected. Unfortunately, this ruins the entire achievement.

So, how could we deal with this exception? Look: before we were only checking if the candy canes counter changed in any way because we thought the only possible change was when it was increased by 1, right? Now, though, we know it can also increase by 2. So, we will keep the code as it is, but we'll add an extra check, and, if it was indeed increased by 2, we will add an extra hit to our 99 candy canes hit counter.

And, in practical terms, how we do this? Easy: above the previous code we use the Sub Source flag to check if the current candy canes value **minus** its delta is equal to 2, and, if it is, we add an extra hit to our 99 candy canes hit counter. Code-wise it look like this:

![](https://i.imgur.com/ufPTDF3.png)

ADD LINK TO THE CHEEVO, CHEEVO NAME, GAME NAME (CONSOLE NAME).


**Addresses**

- `0x00`: Code Note 0
- `0x01`: Code Note 1


![](https://link_para_screenshot_do_achievement_editorCore)
![](https://link_para_screenshot_do_achievement_editorAlt1)
![](https://link_para_screenshot_do_achievement_editorAlt2)
![](https://link_para_screenshot_do_achievement_editorAlt3)

A MORE DETAILED EXPLANATION, LIKE THE ONE YOU TOLD ME IN THE #portugues CHANNEL
