# One Tip One Hand

Gully cricket in the browser, in one HTML file. Three streets, each with its own house rules: a back lane between laterite walls, a terrace with a water tank, and a paddy field after the harvest.

Play: https://thedigitalkaizen.github.io/gullycricket/

Bat: pick PUSH (along the ground), STROKE or LOFT (in the air), then press a shot as the ball arrives. The nine shot buttons sit where the ball goes: late cut, scoop and glance behind, cut, defend and pull square, cover drive, straight drive and on drive in front. The bar at the top shows your timing: EARLY, PERFECT or LATE. Front-foot drives suit a full ball; the cut, pull and glance suit a short one, and the wrong foot costs you. LEAVE lets it go. Tapping the ground still aims and swings. Keyboard: 1 to 9 play the shots in number-pad layout, 0 leaves, Z X C pick the power, Esc pauses.

Bowl: tap the pitch where the ball should bounce, pick Slow, Medium or Fast, and press Bowl. The computer bats, aims for the gaps and learns a ball you keep repeating; the fielders move to where it scores. Too wide or over its head is a wide. Keyboard: arrows move the mark, P changes pace, Space bowls.

Modes: Bat, Bowl, Country v Country (pick your country and the opponent from ten teams, a toss, 1, 2 or 5 overs a side; your own name goes on the scoreboard), Super Over (6 balls each, 2 wickets, a toss, ties go to another Super Over), Last over chase (a random target off 6 balls, with a win streak), Two players on one phone (one bowls, one bats, then swap), Free hit (12 balls, gold rings +5, the lane window +10, outs cost nothing) and Practice nets (no score; it tells you how early or late each swing was). Difficulty: Easy, Normal, Hard. Easy and Normal show a timing ring and a bounce mark.

Camera views (View button or V): Broadcast (a 3D TV camera behind the bowler, the default), and the original top-down Batter, TV, Wide and Close views. A TV-style scoreboard along the bottom shows both batters' runs and balls, the bowler's figures and this over. Players wear their country's colours with their name and number on the back. The pause button (or Esc) stops play, with restart, camera and sound in the menu. A catch now stays in the fielder's hands. Wickets, fours and sixes get a slow-motion replay from another angle; tap to skip.

QA notes and next ideas: [QA.md](QA.md)

The Broadcast view is a perspective camera drawn on a 2D canvas: the ground is a painted texture mapped strip by strip, houses and walls are lit boxes with sun shadows, and players are jointed figures posed in 3D. The original views use sprite stacking: every house, palm and player is a pile of flat slices drawn in code. Player names are made up; kits use colours only, no badges or logos.

## New in this version

The big ground: a full stadium with a green oval, mowing stripes, a rope, boards, stands with a crowd, floodlights and a sightscreen. Over the rope on the full is six, along the ground four.

Formats: Country v Country and the World Cup can be 1, 2 or 5 overs, T20 (20 overs, 10 wickets) or ODI (50 overs, 10 wickets).

World Cup: eight countries in two groups of four. Play your three group games, the top two go to the semi-finals, then the final and the trophy.

Running: after a shot, press RUN for a run and again for another (keyboard R); STAY stops after the current run (T). The fielders throw at the stumps, and if you are short of the crease you are run out.

Keeper and umpire: edges can carry to the keeper for caught behind, the keeper takes balls you miss, and the umpire signals four, six, out and wide.

Bowling: pick Seam, Spin (turns off the pitch), Yorker or Bouncer, and set your field with Attack, Balanced or Defend, or tap a fielder and then tap where they should stand.

Commentary and crowd: a commentary line for every ball, read aloud if you choose Commentary: voice in the pause menu; the crowd rises for fours, sixes and wickets.

Career: runs, best score, average, strike rate, fours and sixes, wickets, best bowling, economy, matches won and World Cups for your named player, on the menu.

Controls: shot buttons, or a joystick to aim with Back foot, Front foot, Special and Defend buttons (automatic when the phone is held sideways; change it under Controls in the pause menu). Graphics: auto drops the resolution on slow phones; high and fast force it.

The timing bar now matches the result: a press in the green is Perfect, left of it Early, right of it Late.
