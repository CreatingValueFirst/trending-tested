# 8 fixes for a cheap-looking AI game

The first game was made by GPT-6.3 Astra from one prompt, for $0.24. Claude Opus 5.6 then made these eight changes over a few rounds, looking at screenshots after each one. Yours will not come out exactly the same.

Paste this into your coding agent, in the folder of your own game, and change the words to fit it:

```
This 3D game works but looks cheap. Keep the controls, scoring and course. Fix these eight things, look at screenshots after each round, and repeat until it looks right.
1. Ground: the snow is one flat colour. Add soft bumps, groomed lines, sparkle and long blue shadows.
2. Tracks: the skis leave nothing behind. Draw two carved lines that stay behind the skier.
3. Spray: throw up powder from the skis in every turn, lit by the sun.
4. Trees: they are striped cones. Make layered pines with uneven branches and snow on top, each a little different.
5. Light: a low sun at dusk, real shadows, a warm edge on the skier and a glow around the sun.
6. Depth: big mountains with snow and rock, and haze that grows with distance.
7. Skier: rounder body, bent knees, hips that lean into the turn, a scarf that moves.
8. Speed: a camera that follows late, tilts in turns and opens up as the skier gets faster.
```

## Play both games
Download the repo (green Code button, then Download ZIP) and unzip it. Open a terminal in `tests/ski-game` and run: python3 -m http.server 8000
Then open http://localhost:8000/before/ and http://localhost:8000/after/
Space starts, left and right arrows steer, P pauses, R restarts. You need a computer with a keyboard.

## What this does not prove

- It is one game. The eight fixes took several rounds with screenshots, and we did not measure what they cost.
- Claude Code wrote the list of fixes and made them.

The games use [three.js](https://threejs.org) (MIT licence).
