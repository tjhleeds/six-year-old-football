# six-year-old-football

A simple 3D football game that works on a phone, in portrait with one thumb. Inspired by a back-garden kickabout with two little nets that turned into a farce of moving each other's goals about.

There are three versions:

- `index.html`: **real-time 1 v 1 against the computer kid**, with movable goals, in a back garden or on the beach (the newest one, described below).
- `turn-based.html`: the earlier turn-based 1 v 1 (plan a move each, then both play out at once, on a full-size pitch; friend or computer).
- `three-a-side.html`: the earlier 3-a-side version, where you drag players to knock the ball.

Open any file in a web browser. It needs an internet connection to load the 3D library.

## How to play (`index.html`)

You are Red (red net at the bottom) and attack the blue net at the top of the screen. Blue is the computer kid. First to 5 wins. On the start and end screens you pick **where you are playing** (the back garden or the beach, see below) and **how old the kid is** (see below), and tapping an age kicks off.

- **Press and hold** anywhere: your player runs towards your finger and follows it. Let go and they stop.
- **Tap** (a press under 0.45 s that barely moves): if the ball is within about 2.5 m of you, you kick it hard and flat towards the spot you tapped (tap the blue goal to shoot). If it is out of reach you just run to that spot.
- **Flick** (a swipe under 0.4 s and over 25 px) **to chip it**: with the ball in reach, it is lofted at 45 to 55 degrees in the direction of the swipe on the lawn. A longer, faster flick goes further (about 8 m for a short one, 25 m for a big one, bounces and roll included). A ring shows where the first bounce will land. Out of reach, a flick just runs that way. Holding and dragging for longer is still just running.
- **Run into the ball** to dribble it.
- **Grab goal** button (bottom of the screen, appears when you are close to a goal; the first time, it pulses with a hint): pick it up and push it like a trolley from behind. It keeps the way it was facing when you grab it, then swings round to the front of you and turns to face the way you are going, and you move slower while carrying. The button becomes **Drop**. Either goal can be carried, including Blue's.
- Run into Blue while it is carrying a goal to knock it out of its hands.
- **Kick-off**: "Ready... GO!" with the whistle at GO. Red kicks off the first one, afterwards whoever conceded does; a white circle in the middle shows where the other player must stay until the ball is touched (if you dither, the kid is let go after about 3 s).
- **New game** in the top bar asks "Sure?" first if a match is under way (tap again within 3 s).

## Where are we playing?

Two small chips on the start screen, "Back garden" and "The beach" (the last pick is remembered in `localStorage`). Both are the same 24 x 46 m play area with the same nets, kid, rules, cheats, Biscuit, replays and records (a record is per age, shared by both places). Each place brings its own scenery, clutter, ground, boundary and events: a `VENUES` entry in `index.html` holds the clutter list, how the ground slows things down and which events get another line, and everything that is only scenery lives in one group that is shown or hidden (the beach is built the first time it is picked). Only the garden is described in the next section; the beach has its own section after the characters.

## The garden

A sunny 24 x 46 m back garden, long and thin so it fills a portrait phone. No pitch markings: uneven mowing stripes and a few bald patches (in front of each net and in the middle).

- **Boundary**: wooden fence panels down both sides and across the top; a low brick wall and a paved patio (scenery) at the bottom. The ball bounces off them (restitution 0.5), unless it is above the fence (see Over the fence); players and goals can't pass.
- **Clutter**, solid for players and goals, and for the ball at ground level: a **shed** in the top right corner (3 m tall: a lob can drop onto its roof and slides off), a **tree** (a trunk the ball can't clear, small see-through canopy) on the left, a **flower bed** (0.45 m) along the right fence and a **paddling pool** (0.5 m) upper left. The ball flies over the low two, and a ball that comes down inside the pool rim splashes, plops and nearly stops. Gaps between clutter and fence are either wide open or too narrow for the ball.
- **Nets**: Red's net has a red frame, Blue's a blue one. They are 3.2 m high. A net only scores through the front **under the crossbar** (the posts and crossbar are solid in 3D and the ball bounces off them; the net roof is solid from above and below, so a lob over the bar lands on the roof and slides off) and counts wherever it is, including one pushed over the ball. A net pushed mouth-first against the fence or clutter can't be scored in, and a ball that hits the side or back netting from outside gets a "Wrong side of the net!" toast (at most one every 6 s). After a goal the ball and players go back to the middle but the nets stay where they are. **New game** resets everything.

## Ball height

The ball has a height, gravity (11 m/s^2, floaty), bounces (restitution 0.5, keeping 55% of its sideways speed on each bounce), rolls with ground drag only on the ground and has light drag in flight. It is still 0.8 m in radius, so it only fits under the crossbar low down. A blob shadow and the yellow ring stay on the ground under it (on the water or the flower bed when over them). Each player is a wide lower body plus a narrower head: the ball bounces off them at body height (Red 3.4 m, the kid 2.0 m), a ball dropping onto a head gets a **header** bounce (capped, so it can't launch the ball), and kicks only reach 0.9 of that, so a high ball can't be kicked. Biscuit only grabs a ball on or near the ground. The kid chases where a lob will come down.

## The characters

Red is a grown-up (cap, red shirt, number 10) and Blue is a kid (big head, blond mop, number 7), about 60% of his height. Both are built from a few three.js primitives (about 2,500 triangles for the pair), built about 1.4x (dad) and 1.6x (kid) bigger than life, like the ball, so they read on a phone, with a team-coloured disc and white ring under their feet so they stay easy to spot. Biscuit is 1.5x. Collision radii are unchanged.

They turn smoothly to face where they are running (or the ball when standing still) and are animated in code: run cycle and body bob, idle breathing, a leg swing on every kick, arms out to the net when carrying one, and a stagger when bumped or knocked off a net. After a goal the kid either jigs or runs a lap with its arms out like an aeroplane (the grown-up holds his head), or the kid sits down in a sulk or stamps its feet when conceding (more likely when 2+ behind). It also stamps for a second after a sulky line. All of this fits inside the goal banner, and with `prefers-reduced-motion` it drops the running about, hopping, sitting and stamping and keeps the basic run.

## The kid

It chases the ball, dribbles at your net and shoots when the mouth is open. It reacts a moment late, misses sometimes and runs a bit slower than you (that is the 6-year-old; see below for 4 and 8). About a quarter of its shots are chips: over you when you stand between the ball and your net, or from 15 to 20 m, landing just short so the bounce goes in, and now and then (at most once every 40 s) a daft over-ambitious chip at a side fence. Now and then (more often when you are lining up a shot within about 12 m, and more for the 4 and the 6) it says "Nope!" or "Can't score now!" and drags its own net out of the way, puts nets back, or gets cheeky: it hides your net at a hand-made spot (mouth against the shed wall, the tree, the flower bed, the paddling pool or a fence) or pushes it over the ball. It steers round the clutter, and if it gets wedged it drops what it's doing and re-plans.

## How old is the kid?

Three difficulty levels, picked with big buttons ("4: distracted, cheats a LOT", "6: the real deal", "8: quick feet, no mercy"). The last pick is remembered and lit up, and each button shows your record against that age ("Won 3, lost 1"); both live in `localStorage` (if the browser blocks it, the kid is 6 and nothing is saved). The end screen says things like "You've beaten the 6-year-old 4 times".

The whole difference is one table, `AGES`, near the top of the script (a row per age: speed, reaction time, distraction, shot aim and wildness, chip and daft-chip frequency, shooting range, how often it drags its own net out of the way, how cheeky it is, how often it makes up rules, its height, and its keeper skill). 6 is the baseline described elsewhere in this file. The 4-year-old is slow, easily distracted, sprays shots about, rarely chips, makes up rules more often, moves nets more and is a poor keeper, and is a bit smaller. The 8-year-old is fast, accurate, chips more, plays more "properly" (fewer cheeky net moves and rules) and is a better keeper and taller. Each age also has a few extra lines ("I'm FOUR!", "My turn!", "Too easy.", "Get good, Dad!").

Measured with a scripted stand-in for a decent but human-ish adult (it reacts late, dithers and fluffs some kicks), over 100 matches each, it wins about 90% against the 4, 80-85% against the 6 and 45% against the 8 (v10 measured 92 / 86 / 46 over 100 matches each; the kid's net-dodging is more eager now, which costs it more time than it saves). With the cheats in (v11, 200 matches each) the same stand-in wins 95% / 84% / 45%, against 94% / 83% / 49% without: the cheats cost it very little, because it chases the ball and so bumps the kid out of a rugby run nine times in ten and takes a free kick (a real thumb is slower to notice). At the beach (v12, 120 matches each) the same stand-in wins 92% / 93% / 63% and in the garden (150 each) 93% / 86% / 41%: the beach is a bit easier, mostly because the tide keeps the kid busy hauling nets (it is in the haul state about half the time, against 38% in the garden) and sand takes some of the sting out of its long shots and chips. Both numbers include a couple of percent of matches where the stand-in and the kid both leave a ball tucked in a far corner for the 14-minute cap, which also happens without the cheats.

## The kid cheats

A few classic six-year-old cheats, discovered in play (the start screen doesn't mention them). How often comes from `AGES.cheat` (the 4 a lot, the 6 sometimes, the 8 rarely), and they only happen in open play: never at a kick-off or free kick, during a replay or the fence stoppage, or while a made-up rule is on (a rule that comes due mid-cheat waits for it to finish). At most one at a time, with at least 16-28 s (divided by that multiplier) between them; in practice the moment has to be right too, so about one a minute for the 6. Each has a bubble, a visible tell and a counter.

- **"It's rugby now!"**: when it reaches a ball with you at least 8 m away and 11 m or more from your net, it picks the ball up (arms round it at chest height, the ball stops being a ball while it's held) and runs at your net a bit slower than usual (90%), sidestepping round you if you get close. **Bump it** and it drops it: "HANDBALL!", a whistle, and a free kick to you: the ball is set down beside you, the kid walks off to 5 m (a ring shows it) until you touch the ball, and it sulks "Not fair!". Tapping the kid's ball doesn't kick it, you have to run into the kid. If it gets to the front of your net it heaves the ball in through the mouth: "TRY!", it counts as a goal ("the kid insists"), with a replay. Hiding your net (it gives up and puts the ball down) or standing in the way (a save) also work. Biscuit can't take a held ball.
- **"Wait! My shoelace!"**: with the ball at its feet and you coming (3.5-9 m away), it stops dead and sits down to fiddle with a shoe for 1-1.5 s. If you wait or come closer, it springs up with "Tricked you!" and dribbles off faster for a second. **Take the ball** while it's down (a tackle in a time-out is fair) and it protests: "Hey! I said time out!".
- **Shirt pull**: dribble close past it and it sometimes reaches out and grabs your shirt (its arm stretches out at you): "FOUL!", and you run at half speed for 0.8 s. No counter, it's short.
- **"That was out!"**: after your goal, now and then (the 4 more, the 6 hardly, the 8 never) it claims the ball was out and runs to grab it, then admits "...okay it counts." The goal counts all the same.

## The kid talks, and makes up rules

- **Chatter**: the kid (only the kid) speaks in a comic speech bubble that follows it round the garden: cheering its goals, moaning when you score ("That doesn't count!"), crowing when it moves a net ("Your goal's going on holiday!"), crying foul when bumped, blaming the wind for a miss, announcing "Ball's in the pond!" when the ball is fetched, and the odd "Daddy, watch this!". Bubbles last under two seconds, one at a time, with a cooldown and a random chance per event. All the lines live in the `SAY` object in `index.html`, so they are easy to edit.
- **Mood**: two or more goals behind it sulks (more "Not fair!", more cheeky net moves); two or more ahead it gets cocky (more boasts, and a little jig when it scores). It plays at about the same level either way.
- **Made-up rules**: about every 30-45 s of play (the first after 20-35 s) the kid shouts "NEW RULE!" in a bubble and a yellow card just above the Grab button says which ("NEW RULE: ..."), with a draining bar for timed ones. Only one at a time, and every rule applies to both players:
  - **Next goal is DOUBLE**: the next goal scores 2, even past 5. Ends at the next goal.
  - **Next goal WINS**: only when the kid is 2+ behind and you have 3+. Whoever scores next wins the match, so the kid can talk itself out of a match it was losing anyway.
  - **Hands off the nets** (15 s): nobody can grab a goal (the button greys out) and the kid stops hauling.
  - **Kid's in goal** (12 s): it stands in front of its own net, shuffles after the ball, bats it away and sometimes lunges the wrong way. It doesn't attack. It stands 3.6 m out and guesses a side when a shot comes (mostly wrongly for the 4-year-old, less so for the 8-year-old), and steps back towards a lob and can jump for it, so neither a flat shot at a corner nor a lob is a certain goal: roughly a third of each go in against the 6-year-old, more against the 4 and fewer against the 8. Moving its net still works.
  - **Giant ball** (15 s): the ball is 1.6 times bigger (twice would not fit through the goal mouth) and rolls only about half as far.
- When a timed rule runs out the kid says so ("OK that rule's finished."). At the end of a match it has a last word ("Best of seven?!" or "I WIN! I WIN!").

## Garden events

Three things interrupt the match, all in `index.html` (the kid's new lines are in `SAY`).

- **Biscuit the dog**: a scruffy light-brown dog bursts in from the patio after 45-75 s of play, then every 60-90 s, but never while a rule card is showing (it waits at the back door). He chases the ball (faster than the kid) and trots off with it just in front of his nose, dodging away from whoever is nearest and sometimes making a run through a goal mouth. **Run into him (or kick the ball) and he drops it.** If he pushes it into a net it counts for whoever was attacking that net ("Biscuit scored for you!"). After 10-15 s he loses interest, flops on his back in a sunny spot out of the way, then trots back to the house.
- **Over the fence**: only a deliberate chip (a flick, or the kid's daft chip) whose bottom is above the fence top (1.5 m) when it reaches a side or the far fence goes over; headers and bounces rebound off the fence. Play stops for about 2 s (you can still run about; the score bar and rule card fade): the neighbour pops up at the fence, big enough to see, with a bubble ("Is this yours AGAIN?"), and lobs the ball back to open lawn near where it went out. Another inside 45 s just bounces off the fence. In bot runs it happens about once or twice a match. The patio wall at your end is never cleared.
- **Tea time**: after 4 minutes of actual play (goal banners and stoppages don't count) Mum calls "Tea's ready!" from the house and the next goal ends the match, whoever scores it. It takes over the rule card (a "next goal wins" rule already running is the same thing). Five goals first still wins as normal. **New game** and **Play again** reset all of it.

## The beach

Pick "The beach" on the start screen. The play area, nets, kid and rules are the same; the place is not.

- **Where the sea is, and why**: down the whole **left** side, so the tide advances sideways across the pitch and Red's and Blue's nets (both at x = 0) are hit equally. A sea at one end would only ever bother one net, and from the portrait camera an end is also hidden under the score bar or the Grab button. Along the right edge is a striped **windbreak** (the ball bounces off it) with towels and a beach bag, at the far end a row of **beach huts**, at the near end a low **sea wall** and a promenade where the ice-cream van parks. Buoys float along the left edge of the pitch.
- **Sand**: warm sand with ripples, footprints, shells. The ball rolls with 1.4 times the drag of grass (kicks go about 70% as far), bounces less (restitution 0.35 and 45% of its speed kept, against 0.5 and 55%) and everybody runs at 93% (both players, so the kid is as fast relative to you as in the garden).
- **The tide (the signature thing)**: the waterline starts 3.5 m inside the left edge (8.5 m left of the nets' centre line) and creeps 6.5 m across the pitch over the first 170 s of actual play (goal banners and stoppages do not count), with waves washing it in and out by up to a metre. Announcements: "The tide's coming in!" (a tenth of the way), "The sea's getting closer!" (halfway), then "Move the nets!" (the kid shouts it too) when the sea reaches the nets' edges. Every new match starts with the tide out.
  - **Wading** halves your speed (and the kid's, and Biscuit's by 30%); rings spread round whoever is in the water.
  - **The ball floats**: in the water it drags hard (4.5, against 1.2 on sand), does not bounce, and the waves push it back up the beach at about 1 m/s. It may go out to 6 m past the left edge (out of anyone's reach) but always comes back by itself: no stoppage.
  - **Nets in the sea** (not held by anybody) are pushed up the beach, about 1 m/s when wholly wet and nothing once dry, and twisted a little to face up the beach, so a net left at the water's edge is slowly crooked. Tidying puts a net at home, or a few metres up the beach (5 m from the waterline) if the sea has come up to its home spot.
  - **The kid**: when the water is within about a metre of its net it says "Move the nets!" and tidies it up the beach (at most about once every 15-22 s), and now and then, once the tide is in, it cheekily drags **your** net out into the sea, mouth first ("The sea's got your goal!").
- **Sandcastles**: three solid obstacles (low: a lob flies over). A ball hitting one at 12 m/s or more (a real kick, not a dribble), a player or Biscuit running into one at 6.5 m/s or more, or a net being rammed into one at speed, flattens it into a mound that is no longer solid, with a crumble sound and "MY CASTLE!" from the kid. The sea washes them away too ("The sea ate my castle!") when the waterline gets there. They are rebuilt for every new match. Also on the sand: a striped **umbrella** (the pole is solid, the canopy fades out when somebody is under it), a **bucket and spade** (low) and a **crab** that scuttles along the waterline.
- **Events**: Biscuit works as in the garden (slower in the water, never lies down in it). A chip over the **windbreak** brings the **man in the deckchair**, who grumbles "Watch my sandwiches!" and lobs it back (chips over the sea, the huts or the sea wall just bounce). Tea time is **ice creams**: the van drives up and plays a music-box "Greensleeves", the rule card says "ICE CREAMS: Next goal wins!" and the next goal ends the match as usual. The kid has its own beach lines (`beach` keys in `SAY`: "I'm a crab!", "A wave did that!"...), and a soft rolling wash of waves plays every few seconds.
- The ball ring is pink on the sand (yellow disappears on it).

## Instant replay

The special goals get a TV-style replay (all in `index.html`): Biscuit's, a net pushed over the ball, chips, headers, and the goal that wins the match. Ordinary goals just get the GOAL banner (1.3 s) and a kick-off. (The recorder runs all the time.) The game records the last few seconds every frame into a small ring buffer of typed arrays: the position (height included) and rotation of the ball, both goals, both characters (root and every animated limb), Biscuit and the neighbour, plus a few visible/hidden flags. After the GOAL! banner and celebration the live game freezes and the last 1.7 s before the goal (and 0.3 s after) are played back at half speed, about 4.5 s in all, from a low camera in front of the goal mouth and off to one side so the ball is seen crossing the line. The camera is picked per goal from a list of candidate spots: it must stay clear of the fence and clutter, and it is scored on how many ball positions it sees (not behind the shed, the tree trunk or a player, and through the mouth rather than a post). If nothing works, it falls back to a high angle behind the goal. It then follows the ball and slowly zooms in.

Black letterbox bars slide in, a REPLAY badge with a blinking red dot sits in the corner, and the HUD steps aside. Live sound effects are silenced; you get a whoosh going in, the net swish again as the ball goes in, and one line of commentary from the kid at the end ("Look at THAT!", or "That was offside!" when you score, or "BISCUIT!!"; the lines are in `SAY`). Tap anywhere or press the big yellow **Skip** button to skip. A match-ending goal gets a replay too, then the end screen; otherwise play goes back to kick-off as before. With `prefers-reduced-motion` the replay is shorter and the camera stays still on the goal mouth.

## Sound

All of it is synthesised with the Web Audio API (no audio files, no libraries), through a compressor so overlapping sounds don't clip, at a modest master volume. It starts on your first touch (browsers need one). The speaker button in the top bar mutes and unmutes (remembered in `localStorage` if the browser allows it; sound is on by default).

- **Ball**: a soft thump for kicks (louder for harder ones), a softer poc plus a whoosh for chips, a thud on every bounce (scaled by the impact), light taps for dribbling and headers, a wooden knock off the fence and tree, a hollow thunk off the shed, a metallic tink off the posts, a soft thud on the net and the flower bed, a plop off the paddling pool.
- **Goals**: a net rustle, then a party-horn fanfare when you score or a cheeky toot-toot-toooot when the kid does.
- **Referee**: two short whistle peeps at GO, one long peep at full time.
- **Voices**: every speech bubble comes with a babble of syllable blips, one per syllable: high and squeaky for the kid, a low grumble for the neighbour, medium and warm for Mum.
- **Other**: yaps from Biscuit when he arrives and when he nabs the ball, a rattle when a net is grabbed or dropped, a "ta-da" when a rule card appears, a dinner bell for tea time.

## Notes

- Built with [three.js](https://threejs.org/) r128, loaded from cdnjs.
- Players run through the nets; only the ball hits them.
- In the garden, the tree's canopy (and the beach umbrella's) fades out while a player or the ball is under it, so nobody disappears under the leaves.
- A ball left still against the fence, a corner or the clutter for 4 seconds (2 seconds if it is stuck up on a roof or a head) is "fetched by the kid" and put on the nearest open lawn.
