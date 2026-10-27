# six-year-old-football

A simple 3D football game that works on a phone, in portrait with one thumb. Inspired by a back-garden kickabout with two little nets that turned into a farce of moving each other's goals about.

There are three versions:

- `index.html`: **real-time 1 v 1 against the computer kid**, with movable goals, in a back garden (the newest one, described below).
- `turn-based.html`: the earlier turn-based 1 v 1 (plan a move each, then both play out at once, on a full-size pitch; friend or computer).
- `three-a-side.html`: the earlier 3-a-side version, where you drag players to knock the ball.

Open any file in a web browser. It needs an internet connection to load the 3D library.

## How to play (`index.html`)

You are Red (red net at the bottom) and attack the blue net at the top of the screen. Blue is the computer kid. First to 5 wins.

- **Press and hold** anywhere: your player runs towards your finger and follows it. Let go and they stop.
- **Quick tap**: if the ball is within about 2.5 m of you, you kick it hard towards the spot you tapped (tap the blue goal to shoot). If it is out of reach you just run to that spot.
- **Run into the ball** to dribble it.
- **Grab goal** button (bottom of the screen, appears when you are close to a goal): pick it up and push it like a trolley from behind. It stays in front of you, turns to face the way you are going, and you move slower while carrying. The button becomes **Drop**. Either goal can be carried, including Blue's.
- Run into Blue while it is carrying a goal to knock it out of its hands.

## The garden

A sunny 24 x 46 m back garden, long and thin so it fills a portrait phone. No pitch markings: uneven mowing stripes and a few bald patches (in front of each net and in the middle).

- **Boundary**: wooden fence panels down both sides and across the top; a low brick wall and a paved patio (scenery) at the bottom. The ball bounces off them (restitution 0.5); players and goals can't pass.
- **Clutter**, also solid for the ball, players and goals: a **shed** in the top right corner, a **tree** (round trunk, small see-through canopy) on the left, a **flower bed** along the right fence, and a **paddling pool** upper left. Gaps between clutter and fence are either wide open or too narrow for the ball.
- **Nets**: Red's net has a red frame, Blue's a blue one. A net only scores through the front (posts and net are solid) and counts wherever it is, including one pushed over the ball. A net pushed mouth-first against the fence or clutter can't be scored in. After a goal the ball and players go back to the middle but the nets stay where they are. **New game** resets everything.

## The kid

It chases the ball, dribbles at your net and shoots when the mouth is open. It reacts a moment late, misses sometimes and runs a bit slower than you. Now and then it also drags its own net out of the way of a shot, puts nets back, or gets cheeky: it hides your net at a hand-made spot (mouth against the shed wall, the tree, the flower bed, the paddling pool or a fence) or pushes it over the ball. It steers round the clutter, and if it gets wedged it drops what it's doing and re-plans.

## Notes

- Built with [three.js](https://threejs.org/) r128, loaded from cdnjs.
- Players run through the nets; only the ball hits them.
- A ball left still against the fence, a corner or the clutter for 4 seconds is "fetched by the kid" and put on the nearest open lawn.
