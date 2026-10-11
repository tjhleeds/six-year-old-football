# six-year-old-football

A simple 3D football game that works on a phone. It shows a full-size pitch with all the markings, two goals and a ball.

There are two versions:

- `index.html`: **1 v 1 with movable goals** (the newer one, described below).
- `three-a-side.html`: the earlier 3-a-side version, where you drag players to knock the ball.

Open either file in a web browser. It needs an internet connection to load the 3D library.

## How to play (1 v 1)

Red plays Blue, one player each, on one phone. Choose at the start whether Blue is a friend or the computer.

Each turn, Red then Blue chooses one thing for their player to do:

- **Tap the grass**: run there.
- **Tap the ball**: run to it and shoot at the other team's goal. Every shot is the same strength: enough to score from the centre spot, not from your own end. Each shot aims at a random spot between the posts, never straight at the middle every time.
- **Drag a goal** (either one): run to it and drag it to where you let go. A faded goal shows where it will end up.
- **Press and hold a goal**: run to it and turn it round on the spot. It keeps turning for as long as you hold.
- While your finger is on a goal, a round badge just above it shows which way the goal will face (the yellow arrow points out of the mouth).
- A quick tap near a goal just runs there, or shoots if you tapped the ball.

Tap again to change your mind, then press **Done**. With a friend, a "no peeking" screen comes up before Blue's go. Then both players' moves happen at the same time.

Get the ball into the other team's goal to score. Red attacks the goal at the top of the screen. It counts wherever the goal is at that moment, so a goal can be dragged out of the way of a shot, or dragged over the ball. The ball must go in through the front: the posts and net are solid, so a shot from behind bounces off. After a goal, the ball and players go back to the centre but the goals stay where they are. **New game** resets everything.

## Notes

- The pitch, goals and markings are real size (105 × 68 m pitch, 7.32 × 2.44 m goals). On a phone the goals are small, so a finger anywhere within about 70 pixels of one grabs it.
- The ball is drawn much bigger than a real ball (2 m across) so it's easy to see on a small screen.
- Players run through the goals; only the ball hits them.
- From almost level with the goal line the mouth is narrower than the (big) ball, so a shot from there hits the post.
- The computer always goes for the ball and shoots. It never moves goals.
- Built with [three.js](https://threejs.org/) r128, loaded from cdnjs.
