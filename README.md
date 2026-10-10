# six-year-old-football

A simple 3D football game that works on a phone. It shows a full-size pitch with all the markings, two goals and a ball.

## How to play

Open `index.html` in a web browser. It needs an internet connection to load the 3D library.

Red plays Blue, 3 players a side, on one phone. Choose at the start whether Blue is a friend or the computer.

Each turn:

1. **Red** drags from any of their players to where they should run. The arrow shows where the player will stop if nothing gets in the way. Drag again to change it, or drag back onto the player to cancel. Press **Done**.
2. **Blue** does the same. With a friend, a "no peeking" screen comes up first and Red's arrows are hidden. With the computer, Blue's moves are chosen straight away.
3. Both teams' moves happen at the same time. Players knock the ball and each other.

Get the ball into the other team's goal to score. Red attacks the goal at the top of the screen. **New game** resets the score.

## Notes

- The pitch, goals and markings are real size (105 × 68 m pitch, 7.32 × 2.44 m goals).
- The ball is drawn much bigger than a real ball (2 m across) so it's easy to see and grab on a small screen.
- The ball doesn't hit the goals yet. It passes through the posts and net.
- The ball can go off the pitch, but it stops a player's width short of the edge of the grass so there's always room to get behind it.
- The computer sends its player nearest the ball running through it, and moves its keeper across to line up with the ball.
- Built with [three.js](https://threejs.org/) r128, loaded from cdnjs.
