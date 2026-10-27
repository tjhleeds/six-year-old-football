# six-year-old-football

A simple 3D football game that works on a phone, in portrait with one thumb. Inspired by a back-garden kickabout with two little nets that turned into a farce of moving each other's goals about.

There are three versions:

- `index.html`: **real-time 1 v 1 against the computer kid**, with movable goals (the newest one, described below).
- `turn-based.html`: the earlier turn-based 1 v 1 (plan a move each, then both play out at once, on a full-size pitch; friend or computer).
- `three-a-side.html`: the earlier 3-a-side version, where you drag players to knock the ball.

Open any file in a web browser. It needs an internet connection to load the 3D library.

## How to play (`index.html`)

You are Red and attack the goal at the top of the screen. Blue is the computer kid. First to 5 wins.

- **Press and hold** anywhere: your player runs towards your finger and follows it. Let go and they stop.
- **Quick tap**: if the ball is within about 2.5 m of you, you kick it hard towards the spot you tapped (tap the blue goal to shoot). If it is out of reach you just run to that spot.
- **Run into the ball** to dribble it.
- **Grab goal** button (bottom of the screen, appears when you are close to a goal): pick it up and push it like a trolley from behind. It stays in front of you, turns to face the way you are going, and you move slower while carrying. The button becomes **Drop**. Either goal can be carried, including Blue's.
- Run into Blue while it is carrying a goal to knock it out of its hands.

The pitch is a small 40 x 26 m garden pitch with a solid boundary the ball bounces off. A goal only scores through the front (posts and net are solid) and counts wherever it is, including a goal pushed over the ball. A goal pushed mouth-first against the boundary can't be scored in. After a goal the ball and players go back to the centre but the goals stay where they are. **New game** resets everything.

## The kid

It chases the ball, dribbles at your goal and shoots when your goal's mouth is open. It reacts a moment late, misses sometimes and runs a bit slower than you. Now and then it also drags its own goal out of the way of a shot, puts goals back, or gets cheeky: it parks your goal in a corner facing the fence, or pushes it over the ball.

## Notes

- Built with [three.js](https://threejs.org/) r128, loaded from cdnjs.
- Players run through the goals; only the ball hits them.
- A ball stuck outside the lines for a few seconds is put back just inside them.
