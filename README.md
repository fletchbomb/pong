# Pong With Lasers · Build 19

[Play on GitHub Pages](https://fletchbomb.github.io/pong/) or open index.html in a browser. Solo runs and exhibitions work offline.

[Open the pilot workshop](https://fletchbomb.github.io/pong/workshop.html) to compare equipment, colors and opening builds without spending run coins.

## Title screen

Drag below the center line to aim. Tap above it to shoot the logo from the paddle’s current position. The molten cuts weld back together. On a keyboard use the arrows and Space. Enter opens the exhibition picker.

**New Run** offers Jett, Boiler, Glitter and Spider. Tap a portrait to go to the opening shop. Back returns to the portraits and keeps your purchases while you switch between them. Choosing New Run from the title starts fresh.

**Play**, **Multiplayer** and the private invite flow offer all five pilots. Tap the portrait to start the exhibition, search for a player or enter the private room. On a keyboard use the arrows and Enter. Back cancels the selection. Rematches keep the same pilots.

The title starts with Pongbot 2000 and remembers the pilot from the last match started in this browser when local storage is available. Browsing or canceling a queue leaves the portrait unchanged. Tap the bottom-left portrait and choose a pilot to read the Move Codex. It lists every upgrade, its cost and the rules for each rank. Browsing leaves your build alone.

During play, tap your portrait to pause and see **Current Build**. Only your purchased upgrades appear, with their ranks and rules. Back resumes play. If you opened Current Build while paused, Back returns to Pause. In every mode **Forfeit** sits under Resume. Forfeiting a solo duel ends the run.

**Pongbot 2000** has a standard paddle and base laser. He has no shop upgrades or innate abilities. Every normal brick works, including Repair, Guard, Grow and queued laser pickups. Each point restores both paddles. Choose **Play** then **Pongbot 2000** to face Jett. For a stock mirror match, both players can choose him in Multiplayer.

The opening sting plays once per page load, on the first interaction if autoplay is blocked. The Sound button on the pause menu mutes it. Reduce Motion in device settings simplifies score celebrations.

## How to play

You control cyan at the bottom. Drag below the center line to move. Tap above it with your other thumb to fire. A keyboard also works with A and D or the arrows to move, Space to shoot and Escape to pause.

- Aim with the point of impact. The farther from center you hit, the wider the return. Slide with the puck to drive it faster on this flight or swipe against it to cut back across the court. A glancing hit can kick sideways and still go past.
- Every point starts with one puck and four bricks. Only Split adds a puck. Missing the last puck or losing every pixel costs the point. Both paddles reset, and queued lasers carry over to the next point.
- A return claims the puck for your side. Green bricks and lasers go to the pilot who breaks them. A neutral puck only changes the court or itself.
- Laser charge takes 4.5 seconds. From four bars to just under ten, firing gives you a thin two-pixel cut and restarts the charge. Your gray special stays queued. At ten bars the next laser flashes white and takes on its own color. The oldest special fires first. The standard laser cuts six pixels at full charge.
- Tap Pause to browse Bricks, Weapons and Pucks. In multiplayer, either player can pause or resume the shared game. Forfeit awards the match to the opponent.

## Jett’s racing wing

Jett has a painted lightning bolt, a straight contact rail and a swept underside. In both solo runs, Jett’s center is 12 pixels deep and the tips are only five. A Fireball can open a playable gap through a wing in one hit. Catch it near the center if you can. Repair restores the original profile. Grow adds 12 shallow columns at each end and preserves existing cuts.

Play and Multiplayer keep the same rectangular metal for everyone. Steel backing fills the area below the wing in those modes. The puck rim shows the last hitter, blue for you and red for your opponent. The neutral serve is cream. Jett’s puck has a diagonal stripe. A Mine keeps its own symbol.

## Pilot workshop

Open [the workshop](https://fletchbomb.github.io/pong/workshop.html). Choose a pilot and tap parts to cycle ranks. Switch between blue and red, compare Base and Full Kit, or try either opening build for up to 240 coins. Full Kit equips one of everything. Expand the guide for each upgrade, then see how the build grows after two wins. Nothing you do here spends run coins.

Jett, Boiler, Glitter and Spider use the game renderer and scripted flights. Boiler shows the remaining mass in pixels. Use Damage to compare a center cut with a burned wing. Use Puck Speed to check the Sonic Boom threshold. Overload has three ranks and Sonic Boom has two. Each keeps the same art at every rank. The rank indicators and damage readout change.

Gleek remains a concept. Only New Run uses character upgrades. Play and Multiplayer use equal equipment and standard paddle geometry.

## Spider Run

Choose **New Run → Spider**. Start with 240 coins and earn 100 for each of the first two wins. Face Pongbot 2000, Pulse Jett and Heavy Boiler in first-to-two duels. The contact edge is flat. The legs taper at the back, so a hit can cut through a thin section sooner.

| Paddle upgrade | Coins per rank | Rules |
|---|---:|---|
| Sticky | 60 | Hold one return for up to 1 / 2 seconds. Drag below center to move and aim, then tap above center or press Space to release. The dotted line shows the launch direction. A timeout or a hole under your grip releases the puck. Other pucks bounce normally. |
| Web Line | 70 | A rail spider weaves a shallow diagonal every 10 / 7 seconds. Once bright, the line turns one opponent-owned incoming puck back, then breaks. |
| Silk | 40 | Bridge the widest interior gap for one return. After a save, the next strand takes 6 / 3 seconds. Repairs close the gap. |
| Trip Laser | 60 | Fire marks a lane for 3 seconds. The first puck to cross it triggers a beam, 12 columns at full charge or 2 early. Another mark replaces it. A held puck takes priority over firing. Full charge still spends queued weapons first. |

| Puck upgrade | Coins per rank | Rules |
|---|---:|---|
| Wall Latch | 60 | On the first bank of a return, a spider holds the puck for 0.45 seconds. It tracks the opposite paddle until launch. The puck leaves at its original speed. Bricks can still interrupt the shot. |
| Web Puck | 50 | Slow the other paddle to half speed for 1 / 2 seconds on impact. Another hit refreshes the timer. Guard blocks the web. |

**Ambush** costs 230 coins. Mark a lane with Trip Laser before Sticky catches a return. Aim through the mark and toward a side wall. Wall Latch aims the bank and Web Puck slows the next defense. **Safety Net** costs 220 coins. Use Sticky and Web Puck while Silk and Web Line cover two different approaches. In the workshop, tap **Damage** to see Silk span a hole.

## Glitter Run

Take 240 coins into three first-to-two duels against Pongbot 2000, Pulse Jett and Heavy Boiler. Earn 100 coins per win before the next duel. Glitter’s striking edge stays flat. The stepped back edge determines how much metal each column can lose. The colored static has no effect on collisions.

| Upgrade | Coins per rank | Ranks | Rule |
| --- | ---: | ---: | --- |
| Phantom | 60 | 3 | A translucent paddle follows your movement at midcourt. It appears after 12, 10 or 8 seconds of live play, returns one incoming puck and recharges. Lasers pass through. |
| Side Door | 70 | 1 | Move through either rail. The part that crosses comes out the other side, with damage intact. |
| Glitch Spin | 40 | 2 | Swipe as you return the puck. It bends toward your swipe, then weaves from side to side. Faster swipes and higher ranks increase the bend. |
| Scrambler | 60 | 1 | Replaces your standard laser. Cut two columns at full charge or one early. The first hit shuffles enemy damage once. Guard blocks it. Queued weapons fire first at full charge. |
| Marionette | 50 | 3 | Move to steer the last puck you returned. Higher ranks pull harder. The next wall or paddle contact or ordinary brick bounce breaks control. Returning another puck transfers control to it. |
| Trap Door | 40 | 3 | Each side-wall hit has a 25%, 33% or 50% chance to send your puck through the opposite rail. |
| Phase | 30 | 1 | Every return, including Phantom saves, travels through all bricks. Each brick breaks and applies its effect without a bounce. Marionette keeps steering through them. |

The first four upgrades attach to the paddle. Marionette, Trap Door and Phase affect your puck. Glitch Spin uses Jett’s 150 ms swipe window. With Marionette, movement steers the main path and Glitch Spin weaves around it. Only the original puck stays guided after a Phase split.

**Puppeteer** spends 230 coins on Phantom, Glitch Spin, Marionette II and Phase. Swipe to start the weave, then guide the puck through a row of bricks. Collect each effect without interrupting your aim. **Vanishing Act** spends 170 on Side Door, Scrambler and Trap Door. Cross the rail for a clear laser shot, then play for a bank.

## Boiler Run

Tap **New Run**, then **Boiler**. Spend 240 coins, win two points against Pongbot 2000 and get 100 more coins. Beat Pulse Jett for another 100 before the final duel against Impact Jett. Unspent coins, bought upgrades and unused pickups carry to the next duel. Each point starts with fresh metal.

Boiler moves at 90% of Jett’s base speed. Every surviving pixel counts as mass. The gold strip marks the middle 16 columns. Landing a return there activates any center upgrades you own.

| Part | Coins per rank | Ranks | Effect |
|---|---:|---:|---|
| Boiler Plate | 40 | 3 | Add one rear row of metal. The front stays flat. |
| Steam Power | 40 | 3 | Recharge 20% faster per rank while stopped. |
| Rivets | 100 | 1 | Center returns patch up to 12 missing pixels, nearest the middle first. |
| Drill Laser | 200 | 1 | At full charge, stay still for half a second to widen the beam from four columns to 14 at base mass. Movement ends the burn. Pickups fire first. |
| Dead Weight | 50 | 3 | More mass on return and higher ranks make deeper dents. Guard blocks the hit. |
| Wrecking Ball | 30 | 1 | Center returns double puck diameter until the next paddle return. Dead Weight makes a wider dent. The bigger puck also bridges wider holes. |
| Green Magnet | 60 | 1 | Curve toward nearby Repair, Guard and Grow bricks. The pull stops after a green pickup. |

**Heavy** starts with Boiler Plate II, Dead Weight II and Wrecking Ball for 210. For **Drill + Steam**, spend all 240 on Drill Laser and Steam Power. Pulse Jett has Paddle Speed I, Return Charge III and Pulse Rifle. Impact Jett has Overload II, Sonic Boom I and Pierce.

## Jett Run

Choose **New Run**, then **Jett** for three first-to-two duels. Jett faces Pongbot 2000, the Miner (Mine serves), and the Foreman (Twin each serve and faster tracking). The last two opponents share Boiler’s art. Tap Duel without buying anything for the baseline matchup.

Start with 240 coins. Tap any row to preview it with your existing gear. **Buy** installs one rank at the displayed price. Filled squares show ranks and MAX means fully equipped. Tap the **Duel** strip to play. On a keyboard, use Up or Down to select, Space to buy, Enter to start and Escape to go back. The first two wins each pay 100 and reopen the shop. Unspent coins, gear and unused laser pickups carry forward. Losing a duel ends the run. New Run starts fresh. Progress lasts for the current run in this page.

| Upgrade | Coins per rank | Ranks | Effect in play |
|---|---:|---:|---|
| Paddle Speed | 30 | 3 | Add 20% of base speed per rank. A full swipe adds up to 14 pixels/s per rank to the next flight. The running lights brighten and cyan streaks follow movement. |
| Return Charge | 40 | 3 | Fill 10% per rank at 140 pixels/s, rising to 20% at 215 or faster. Two banks of gold fins flash. |
| Spin | 50 | 2 | Swipe just before contact. Motion counts for up to 150 ms. Faster swipes and higher ranks add curve. Mint flywheels flash and the puck draws a curved trail. |
| Pulse Rifle | 80 | 1 | A pink emitter replaces the base laser. Sweep nine three-column pulses at full charge or three pulses from four bars. The full burst spans 0.60 seconds from first shot to last. Each pulse cuts six rows from the front. Land two on the same lane to cut through. Full-charge pickups fire first. |
| Overload | 40 | 3 | Add up to 14 extra pixels/s per rank on each Jett return, with smaller gains as speed rises and no ceiling. Speed survives the other paddle's return. A small cyan ring pulses around the puck. |
| Sonic Boom | 60 | 2 | Paired amber waves appear at 174 pixels/s. Dents start at two or three pixels deep by rank. Add one more row at 215 and another at 256. Guard blocks the dent. |
| Pierce | 70 | 1 | A white tip and twin cyan trails mark a puck that activates bricks and passes through them. Paddles and walls still return it. |

Puck upgrades apply when Jett returns a puck. Split copies inherit its upgrades. The shop preview and match share the same equipment drawing code. Damage cuts through the artwork along with the metal. New points restore the paddle and start with a fresh neutral puck.

## Other modes

**Play** plays to five against the CPU. **Multiplayer** plays to five against another person. On two devices, open the same link and press Multiplayer and choose a pilot. Stay on the page. The queue is public and pairs the next two available browsers. After a three-second countdown, both players see themselves in cyan and the opponent in orange.

Spider requires Build 19 on both devices. With an older peer, both devices show Jett for Spider. Both players need Build 15 or later to see Glitter. With an earlier peer, Glitter appears as Jett for both players. Both players need Build 10 or later for the updated Pongbot. When playing a Build 07–09 opponent, a Pongbot selection uses Jett for that match so both games agree on pickup rules. The title remembers the pilot actually used in the match.

The **paper plane** beside Multiplayer opens the private match picker. Choose a pilot to create a room. Choose Share or Copy Link, send the link to one friend and keep the game open. Your friend taps Join Match and chooses a pilot. Anyone with the link can claim the second seat until someone joins or you cancel. A closed link never sends guests to public matchmaking.

**Rematch** keeps the same opponent in either online mode, even after a forfeit. When both players agree, a new countdown begins with fresh paddles and a 0–0 score.

## Bricks

| Brick | What happens |
|---|---|
| Repair | Automatically weld missing metal when clear of pucks and rails. |
| Guard | Shield against beams, fire and mines for 3.5 seconds. Holes stay open. |
| Grow | Extend by 12 pixels per end for this point, up to 104 wide. |
| Split | Add one puck, up to seven. |
| Minus | Detonate the striking puck and clear bricks and pucks within 58 pixels. The last puck always survives. Destroyed bricks grant nothing. |
| Mine | On a miss, a blast expands to 76 pixels over 0.65 seconds. Dodge it while other pucks remain. |
| Fireball | The puck burns either paddle on contact. One hit can open a gap through Jett’s shallow tips in Jett Run. Two aligned hits cut through 12 rows. A third widens the gap. |
| Swerve | Curve for the lifetime of this puck, including when it becomes a Mine or Fireball. |
| Surge | Raise puck speed by 14% up to 215. With Overload, gains taper beyond 215. |
| Fatty | Cut a 22-column channel. |
| Twin | Two parallel 10-column cuts. |
| Echo | Cut 14 columns. A second 12-column shot fires automatically after 0.42 seconds from your new position. |
| Comb | Five thin beams on five-pixel centers. |
| Clamp | Play and Multiplayer only. Two 12-column beams leave a two-pixel center strip. |
| Pulse Rifle | Replaces Clamp in all solo runs. One nine-pulse burst, even without the permanent upgrade. |

## Online design

The bundled PeerJS 1.5.5 client uses PeerJS Cloud for signaling. A waiting player holds a named seat until another browser confirms the match. The seat then becomes available to the next pair. The two devices exchange a random seed and ordered controller inputs across a WebRTC data channel. Both simulate the same 120 Hz court with equal paddle speeds and a vertically mirrored view. No camera, microphone or account is required. A direct connection can expose network addresses to the other player. This is a casual prototype with no ranked results, dedicated relay, cheat protection or reconnect after leaving. Networks that block WebRTC can prevent a match. If disconnected, rejoin the queue or create a new private link.
