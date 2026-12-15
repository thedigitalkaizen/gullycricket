# QA pass, 15 Dec 2026

Tested at phone size (375 × 812) and on desktop, with simulated players.

## Fixed in this pass

| # | Problem found | What was wrong | Fix |
|---|---|---|---|
| 1 | Getting bowled again and again | A tap to aim also swung the bat. Aiming as the ball left the bowler's hand meant swinging far too early. | Taps well before the ball arrives now only aim. Tested: 40 of 40 balls hit, none bowled. |
| 2 | Everything too small on phones | Pixels were drawn at 2× on a phone, so players were about 20 px tall. | Now 4×, and the camera sits closer to the batter. |
| 3 | Ball almost invisible | A 3-pixel dark dot on brown ground. | A bright 5-pixel ball with an outline and a trail. |
| 4 | No idea when to swing | No cue at all. | A timing ring closes onto the batter and turns green at the right moment. A red mark shows where the ball will bounce (Easy and Normal). |
| 5 | One difficulty only | — | Easy, Normal and Hard. Easy is the default: slower bowling, a bigger timing window, narrower stumps. |
| 6 | No way to practise | — | Practice nets: no score or wickets, and it tells you how many milliseconds early or late each swing was. |
| 7 | Empty dark area at the bottom of the screen | The ground texture ended. | Filled with the street's own ground colour. |
| 8 | Title covered the pitch | The banner sat in the middle of the play area. | Moved higher and made smaller. |
| 9 | Tip text under the Loft button | Centred text overlapped the button. | Tip sits on the left, clear of the buttons. |
| 10 | Players blended into the ground | No outline. | Dark outline round every player. |
| 11 | Flat, no impact | No feedback on a hit or a wicket. | Hit-stop, screen shake, sparks on the bat, dust on every bounce, flying bricks when bowled, fielders jump on a wicket, phone vibration. |
| 12 | No mute | — | Sound / Muted button in the top bar. |
| 13 | Empty stars looked earned | ☆ in gold read as filled. | Unearned stars are dimmed. |

## Worth doing next, most useful first

1. **Test on a real Android phone.** Touch delay varies by phone. If swings still feel late, add a "timing offset" setting.
2. ~~Bowler and batter animation~~ Done 15 Dec: run-up, gather, release, follow-through; stance, backlift, swing, running between the bricks, cheering; fielders crouch, run, catch and cheer.
3. ~~Slow-motion replay~~ Done 15 Dec, along with camera views (Batter, TV, Wide, Close) and Super Over mode.
4. **Running between the bricks.** Show the batter actually running the runs that are scored.
5. **Sound of the place.** Kids shouting "catch it!", a scooter horn in the lane, crows on the terrace, frogs in the paddy.
6. **Shot preview by risk.** Colour the aim line red when it points at a wall or the canal.
7. **First-ball tutorial** in slow motion with arrows, instead of a line of text.
8. **Daily challenge.** One fixed street, target and seed a day, with a streak.
9. **Installable app (PWA):** home-screen icon and offline play.
10. **Name your gully team.** Pick shirt colours and names for the kids.
