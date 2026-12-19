# One Tip One Hand

Gully cricket in the browser, in one HTML file. Three streets, each with its own house rules: a back lane between laterite walls, a terrace with a water tank, and a paddy field after the harvest.

Play: https://thedigitalkaizen.github.io/gullycricket/

Bat: pick PUSH (along the ground), STROKE or LOFT (in the air), then press a shot as the ball arrives. The nine shot buttons sit where the ball goes: late cut, scoop and glance behind, cut, defend and pull square, cover drive, straight drive and on drive in front. The bar at the top shows your timing: EARLY, PERFECT or LATE. Front-foot drives suit a full ball; the cut, pull and glance suit a short one, and the wrong foot costs you. LEAVE lets it go. Tapping the ground still aims and swings. Keyboard: 1 to 9 play the shots in number-pad layout, 0 leaves, Z X C pick the power, Esc pauses.

Bowl: tap the pitch where the ball should bounce, pick Slow, Medium or Fast, and press Bowl. The computer bats, aims for the gaps and learns a ball you keep repeating; the fielders move to where it scores. Too wide or over its head is a wide. Keyboard: arrows move the mark, P changes pace, Space bowls.

Modes: Bat, Bowl, Country v Country (pick your country and the opponent from ten teams, a toss, 1, 2 or 5 overs a side; your own name goes on the scoreboard), Super Over (6 balls each, 2 wickets, a toss, ties go to another Super Over), Last over chase (a random target off 6 balls, with a win streak), Two players on one phone (one bowls, one bats, then swap), Free hit (12 balls, gold rings +5, the lane window +10, outs cost nothing) and Practice nets (no score; it tells you how early or late each swing was). Difficulty: Easy, Normal, Hard. Easy and Normal show a timing ring and a bounce mark.

Camera views (View button or V): Broadcast (a 3D TV camera behind the bowler, the default), and the original top-down Batter, TV, Wide and Close views. A TV-style scoreboard along the bottom shows both batters' runs and balls, the bowler's figures and this over. Players wear their country's colours with their name and number on the back. The pause button (or Esc) stops play, with restart, camera and sound in the menu. A catch now stays in the fielder's hands. Wickets, fours and sixes get a slow-motion replay from another angle; tap to skip.

QA notes and next ideas: [QA.md](QA.md)

The Broadcast view is a perspective camera drawn on a 2D canvas: the ground is a painted texture mapped strip by strip, houses and walls are lit boxes with sun shadows, and players are jointed figures posed in 3D. The original views use sprite stacking: every house, palm and player is a pile of flat slices drawn in code. Player names are made up; kits use colours only, no badges or logos.
