# Changes

These are some of the changes for this game - with some images and explanations

## Changes because of User Testing

One user found a bug with the scores, that I was not properly resetting them after each round. I fixed this change, by setting the score to 0 upon game start(which for some reason I forgot to do earlier). This bug caused the user to get ridiculously high scores that would not normally be possible, by playing the game again and again without closing the application.

Another first time user said that the intervals of the score timer were too fast(i.e. the user is not scoring enough points). I fixed this by changing the scoreTimer intervals to be higher. I go into more detail about this below in the scoreTimer intervals, which is an important set of changes for this project.

## Use of public void functions and classes to reduce clutter

reduce clutter in code

## Levels and Level Ideas

## scoreTimer intervals(scoring)

The interval means that for every interval, the points the user can earn decreases. If they complete it instantly, they earn 1000 points, all the way down to 0, depending on how fast you complete the level. Originally, the intervals for the timer were as follows:

30 milliseconds for level 1, 35ms for levels 2,3 and 4, 20ms for level 5(after the text box appears), and 32ms for levels 6 and 7. 

Based on user feedback(on 27/07), I decided to make the intervals slower(higher number of milliseconds). I made levels 1,2 and 3 35ms, level 4 38ms, level 6 34ms, and level 7 28ms. I decreased the intervals for levels 6 and 7 because it is supposed to be progressively harder based on level. I also kept the level 5 interval low as the user is supposed to remember/recognize how many pink circles were on the screen, prior to the message appearing. At this point, only up to level 7 was coded.

## Adding different high score lists based on difficulty

Difficulty level is a huge part of this game, as it allows the user to have a harder/easier experience based on what they want. However, I did not think that it would be fair if there was a combined high score list, as users who play on Easy difficulty could top the scoreboard, as the scoring works the same throughout all difficulties. Therefore, I made different text files for each difficulty(all writing to the same listBox), and different buttons that the user can click to view the high scores for each difficulty(with my background animation):

![High Score Difficulty Screen](https://user-images.githubusercontent.com/25237716/128254037-b64c05bd-b6fa-444e-801b-6912ac1910c5.JPG)


The high scores for the selected difficulty(Easy):

![Capture1](https://user-images.githubusercontent.com/25237716/128254293-0a77d073-da46-4e9d-a82e-903c1407333b.JPG)

## In game menu strip - with shortcut keys

I made an in game menu strip, which features three things: hints(explained below), pause game function and exit game function. The pause game function pauses the game, with shortcut keys Ctrl + P(this has the same effect as going into the menu strip and clicking Pause Game), which pauses the score timer, until the user clicks OK to unpause. This can give the user a break from the game, or if they need to do anything in the middle of playing the game, they have the option to pause and come back, without score penalty. The Exit Game function exits the game, and shows the main menu(home screen), with shortcut keys Ctrl + E(this has the same effect as going into the menu strip and clicking Exit Game). A confirm dialog pops up, asking if the user wants to exit the game, and if the response is yes, the user is redirected back to the main menu(home screen). 



## Hints
