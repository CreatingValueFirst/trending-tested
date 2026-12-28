Build index.html in this folder: a playable 3D surfing game at sunset, on one huge breaking wave.

Three.js is already here as three.module.min.js (it imports three.core.min.js, also here). Use only local files, no network.

The game:
1. The surfer rides along the face of the wave by itself and the ride gets faster over time. The player only steers up and down the face.
2. Floating rings appear on the face. Riding through a ring gives 10 points. Every ring can be reached.
3. White water from the breaking wave chases the surfer. If it catches them, the run ends. A player who never steers is caught within 60 seconds. A player who follows the rings stays ahead.
4. It should look and feel like a game people would want to play: a big wave with moving water, sunset light, spray, a surfer who leans and carves, a camera with a sense of speed, a wipeout you can feel, and a readable score on screen.

Controls: Space starts. Up and Down arrows steer while held. P pauses and continues. R restarts at once, at any time.

Technical rules:
- The picture fills the window and adapts when the window size changes. It should run smoothly at 1280x720.
- Define window.game.state(), which returns {phase, score, speed, height, distance, ring}. phase is "ready", "playing", "paused" or "over". height is the surfer's position on the wave face in metres, larger is higher. distance is metres travelled in this run. ring is {height, distance} for the centre of the next ring ahead, measured the same way.
- The page opens in phase "ready", with the wave already visible. After a restart the phase is "playing" with score 0.
- No errors in the browser console.

You cannot open a browser here. Finish when index.html is complete.
