# Pong With Lasers · Build 07

[Play on GitHub Pages](https://fletchbomb.github.io/pong/) or open the standalone HTML in a browser. Play works offline.

## Title screen

Tap the logo to aim and shoot it. The molten cuts weld back together. Drag the paddle and tap above with a second finger for manual aim, or use the keyboard arrows and Space. Enter starts a match.

Tap the bottom-left portrait to choose Jett or Boiler and preview the celebration. Your choice stays in this browser and travels with you into online matches. Both players can choose the same pilot. When no one chooses a pilot, one player gets each character. Portraits have no effect on physics.

The opening sting plays once per page load, on the first interaction if autoplay is blocked. The Sound button on the pause menu mutes it. Reduce Motion in device settings simplifies score celebrations.

## How to play

You control cyan at the bottom. Drag below the center line to move. Tap above it with your other thumb to fire. A keyboard also works with A and D or the arrows to move, Space to shoot and Escape to pause.

- Aim with the point of impact. The farther from center you hit, the wider the return. Slide with the puck to drive it faster on this flight or swipe against it to cut back across the court. A glancing hit can kick sideways and still go past.
- Every point starts with one puck and four bricks. Only Split adds a puck. Missing the last puck or losing every pixel costs the point. Both paddles reset, and queued lasers carry over to the next point.
- A return claims the puck for your side. Your pucks collect green bricks and lasers for you. A neutral puck only changes the court or itself.
- Laser charge takes 4.5 seconds. From four bars to just under ten, firing gives you a thin two-pixel cut and restarts the charge. Your gray special stays queued. At ten bars the next laser flashes white and takes on its own color. The oldest special fires first. Without a special, full charge cuts six pixels.
- Tap Pause to browse Bricks, Weapons and Pucks. In multiplayer, either player can pause or resume the shared game. Forfeit awards the match to the opponent.

## Modes

**Play** plays to five against the CPU. **Multiplayer** plays to five against another person. On two devices, open the same link and press Multiplayer. Stay on the page. The queue is public and pairs the next two available browsers. After a three-second countdown, both players see themselves in cyan and the opponent in orange.

The **paper plane** beside Multiplayer creates a private match. Choose Share or Copy Link, send the link to one friend and keep the game open. Your friend taps Join Match. Anyone with the link can claim the second seat until someone joins or you cancel. A closed link never sends guests to public matchmaking.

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
| Fireball | The puck burns either paddle on contact. Two direct hits cut the center of a divot through. A third opens the gap wider. |
| Swerve | Curve for the lifetime of this puck, including when it becomes a Mine or Fireball. |
| Surge | Raise puck speed by 14% up to the cap. |
| Fatty | Cut a 22-column channel. |
| Twin | Two parallel 10-column cuts. |
| Echo | Cut 14 columns. A second 12-column shot fires automatically after 0.42 seconds from your new position. |
| Comb | Five thin beams on five-pixel centers. |
| Clamp | Two 12-column beams leave a two-pixel center strip. |

## Online design

The bundled PeerJS 1.5.5 client uses PeerJS Cloud for signaling. A waiting player holds a named seat until another browser confirms the match. The seat then becomes available to the next pair. The two devices exchange a random seed and ordered controller inputs across a WebRTC data channel. Both simulate the same 120 Hz court with equal paddle speeds and a vertically mirrored view. No camera, microphone or account is required. A direct connection can expose network addresses to the other player. This is a casual prototype with no ranked results, dedicated relay, cheat protection or reconnect after leaving. Networks that block WebRTC can prevent a match. If disconnected, rejoin the queue or create a new private link.

## Rebuilding and testing

- Run `python3 Source/build.py` from the extracted source archive. This generates the standalone file. Publish that file as index.html at the root of the Pages branch.
- Run `sh Source/test.sh` for simulation checks and 14,112 paddle contact scenarios and 36 seeded matches, with macOS JavaScriptCore or Node. The test output is in Source/tests/results.txt.
- Run `cat Source/js/{material,collision,cpu,match,gestures}.js Source/tests/pace.js | node` in Bash for the automated timing sample. The test uses 360 one-minute windows of live CPU play, sampled at 10 Hz. Three or more pucks are included in multiball time. Results vary with player behavior.
- Serve the extracted folder locally and open Source/tests/touch.html for synthetic touch and rendering checks. Source/tests/pilots.html checks both celebrations and logo damage. Source/tests/sting.html reports music playback. Source/tests/lift.html shows the stages of brick motion and the multiplayer pause layout. Source/tests/online.html connects two game frames over WebRTC. Source/tests/friends.html checks invites, pause, forfeit, rematch and closed rooms. Use localhost or 127.0.0.1 to keep test clients in the development queue.
- The PeerJS MIT license is bundled in the HTML and included in Source/vendor.
