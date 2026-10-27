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

## The characters

Red is a grown-up (cap, red shirt, number 10) and Blue is a kid (big head, blond mop, number 7), about 60% of his height. Both are built from a few three.js primitives (about 2,500 triangles for the pair), built about 1.4x (dad) and 1.6x (kid) bigger than life, like the ball, so they read on a phone, with a team-coloured disc and white ring under their feet so they stay easy to spot. Biscuit is 1.5x. Collision radii are unchanged.

They turn smoothly to face where they are running (or the ball when standing still) and are animated in code: run cycle and body bob, idle breathing, a leg swing on every kick, arms out to the net when carrying one, and a stagger when bumped or knocked off a net. After a goal the kid either jigs or runs a lap with its arms out like an aeroplane (the grown-up holds his head), or the kid sits down in a sulk or stamps its feet when conceding (more likely when 2+ behind). It also stamps for a second after a sulky line. All of this fits inside the goal banner, and with `prefers-reduced-motion` it drops the running about, hopping, sitting and stamping and keeps the basic run.

## The kid

It chases the ball, dribbles at your net and shoots when the mouth is open. It reacts a moment late, misses sometimes and runs a bit slower than you. Now and then it also drags its own net out of the way of a shot, puts nets back, or gets cheeky: it hides your net at a hand-made spot (mouth against the shed wall, the tree, the flower bed, the paddling pool or a fence) or pushes it over the ball. It steers round the clutter, and if it gets wedged it drops what it's doing and re-plans.

## The kid talks, and makes up rules

- **Chatter**: the kid (only the kid) speaks in a comic speech bubble that follows it round the garden: cheering its goals, moaning when you score ("That doesn't count!"), crowing when it moves a net ("Your goal's going on holiday!"), crying foul when bumped, blaming the wind for a miss, announcing "Ball's in the pond!" when the ball is fetched, and the odd "Daddy, watch this!". Bubbles last under two seconds, one at a time, with a cooldown and a random chance per event. All the lines live in the `SAY` object in `index.html`, so they are easy to edit.
- **Mood**: two or more goals behind it sulks (more "Not fair!", more cheeky net moves); two or more ahead it gets cocky (more boasts, and a little jig when it scores). It plays at about the same level either way.
- **Made-up rules**: about every 30-45 s of play (the first after 20-35 s) the kid announces a rule in a bubble and a yellow card under the score ("NEW RULE: ..."), with a draining bar for timed ones. Only one at a time, and every rule applies to both players:
  - **Next goal is DOUBLE**: the next goal scores 2, even past 5. Ends at the next goal.
  - **Next goal WINS**: only when the kid is 2+ behind and you have 3+. Whoever scores next wins the match, so the kid can talk itself out of a match it was losing anyway.
  - **Hands off the nets** (15 s): nobody can grab a goal (the button greys out) and the kid stops hauling.
  - **Kid's in goal** (12 s): it stands in front of its own net, shuffles after the ball, bats it away and sometimes lunges the wrong way. It doesn't attack. It is a little slower on its feet than it was, so roughly a quarter to a third of decent shots go in. Try shooting at the corners, or move its net.
  - **Giant ball** (15 s): the ball is 1.6 times bigger (twice would not fit through the goal mouth) and rolls only about half as far.
- When a timed rule runs out the kid says so ("OK that rule's finished."). At the end of a match it has a last word ("Best of seven?!" or "I WIN! I WIN!").

## Garden events

Three things interrupt the match, all in `index.html` (the kid's new lines are in `SAY`).

- **Biscuit the dog**: a scruffy light-brown dog bursts in from the patio after 45-75 s of play, then every 60-90 s, but never while a rule card is showing (it waits at the back door). He chases the ball (faster than the kid) and trots off with it just in front of his nose, dodging away from whoever is nearest and sometimes making a run through a goal mouth. **Run into him (or kick the ball) and he drops it.** If he pushes it into a net it counts for whoever was attacking that net ("Biscuit scored for you!"). After 10-15 s he loses interest, flops on his back in a sunny spot out of the way, then trots back to the house.
- **Over the fence**: a hard hit (over 18 m/s, roughly a kick from within eight metres) on a side or the far fence flies over the top about 40% of the time, so a normal match sees it once or twice. Play stops for about 3 s: the neighbour pops up behind the fence ("Is this yours AGAIN?") and lobs the ball back to open lawn near where it went out. It happens at most once every 30 s.
- **Tea time**: after 4 minutes of actual play (goal banners and stoppages don't count) Mum calls "Tea's ready!" from the house and the next goal ends the match, whoever scores it. It takes over the rule card (a "next goal wins" rule already running is the same thing). Five goals first still wins as normal. **New game** and **Play again** reset all of it.

## Instant replay

Every goal gets a TV-style replay (all in `index.html`). The game records the last few seconds every frame into a small ring buffer of typed arrays: the position and rotation of the ball, both goals, both characters (root and every animated limb), Biscuit and the neighbour, plus a few visible/hidden flags. After the GOAL! banner and celebration the live game freezes and the last 2.5 s before the goal (and 0.4 s after) are played back at half speed from a low camera, in front of the goal mouth and off to one side so the ball is seen crossing the line. The camera is picked per goal from a list of candidate spots: it must stay clear of the fence and clutter, and it is scored on how many ball positions it sees (not behind the shed, the tree trunk or a player, and through the mouth rather than a post). If nothing works, it falls back to a high angle behind the goal. It then follows the ball and slowly zooms in.

Black letterbox bars slide in, a REPLAY badge with a blinking red dot sits in the corner, and the HUD steps aside. Live sound effects are silenced; you get a whoosh going in, the net swish again as the ball goes in, and one line of commentary from the kid at the end ("Look at THAT!", or "That was offside!" when you score, or "BISCUIT!!"; the lines are in `SAY`). Tap anywhere or press **Skip** to skip. A match-ending goal gets a replay too, then the end screen; otherwise play goes back to kick-off as before. With `prefers-reduced-motion` the replay is shorter and the camera stays still on the goal mouth.

## Sound

All of it is synthesised with the Web Audio API (no audio files, no libraries), through a compressor so overlapping sounds don't clip, at a modest master volume. It starts on your first touch (browsers need one). The speaker button in the top bar mutes and unmutes (remembered in `localStorage` if the browser allows it; sound is on by default).

- **Ball**: a soft thump for kicks (louder for harder ones), light taps for dribbling, a wooden knock off the fence and tree, a hollow thunk off the shed, a metallic tink off the posts, a soft thud on the net and the flower bed, a plop off the paddling pool.
- **Goals**: a net rustle, then a party-horn fanfare when you score or a cheeky toot-toot-toooot when the kid does.
- **Referee**: two short whistle peeps at kick-off and after each goal, one long peep at full time.
- **Voices**: every speech bubble comes with a babble of syllable blips, one per syllable: high and squeaky for the kid, a low grumble for the neighbour, medium and warm for Mum.
- **Other**: yaps from Biscuit when he arrives and when he nabs the ball, a rattle when a net is grabbed or dropped, a "ta-da" when a rule card appears, a dinner bell for tea time.

## Notes

- Built with [three.js](https://threejs.org/) r128, loaded from cdnjs.
- Players run through the nets; only the ball hits them.
- A ball left still against the fence, a corner or the clutter for 4 seconds is "fetched by the kid" and put on the nearest open lawn.
