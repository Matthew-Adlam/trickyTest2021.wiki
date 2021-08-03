# Changes

These are some of the changes for this game - with some images and explanations

## Changes because of User Testing

One user found a bug with the scores, that I was not properly resetting them after each round. I fixed this change, by setting the score to 0 upon game start(which for some reason I forgot to do earlier). This bug caused the user to get ridiculously high scores that would not normally be possible, by playing the game again and again without closing the application.

Another first time user said that the intervals of the score timer were too fast(i.e. the user is not scoring enough points). I fixed this by changing the scoreTimer intervals to be higher. I go into more detail about this below in the scoreTimer intervals.

## Use of public void functions and classes to reduce clutter

reduce clutter in code

## Levels and Level Ideas

## scoreTimer intervals

The interval means that for every interval, the points the user can earn decreases. If they complete it instantly, they earn 1000 points, all the way down to 0, depending on how fast you complete the level. Originally, the intervals for the timer were as follows:

30 milliseconds for level 1, 35ms for levels 2,3 and 4, 20ms for level 5(after the text box appears), and 32ms for levels 6 and 7. 

Based on user feedback(on 27/07), I decided to make the intervals slower(higher number of milliseconds). I made levels 1,2 and 3 35ms, level 4 38ms, level 6 34ms, and level 7 28ms. I decreased the intervals for levels 6 and 7 because it is supposed to be progressively harder based on level. I also kept the level 5 interval low as the user is supposed to remember/recognize how many pink circles were on the screen, prior to the message appearing. At this point, only up to level 7 was coded.