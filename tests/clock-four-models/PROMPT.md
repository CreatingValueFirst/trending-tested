Build index.html in this folder: a 10-second animated film of a mechanical watch movement assembling itself in 3D.

Three.js is already here as three.module.min.js (it imports three.core.min.js, also here). Use only local files, no network.

What the film must show:
1. At 0 s the parts float apart in an exploded view. By 6 s they have come together into one working movement.
2. At least 5 toothed gears, a balance wheel with a hairspring, a mainspring barrel, jewel bearings, bridges with screws, and an hour, minute and second hand.
3. From 6 s to 10 s the movement runs: meshing gears turn in opposite directions at speeds that match their tooth counts, their teeth interlock without overlapping, and the balance wheel swings back and forth.
4. One continuous camera move, with lighting and materials that look like a high-end watch commercial.

Technical rules:
- The canvas is exactly 1080x1080 and fills the page.
- Define window.renderAt(t). Calling it with t from 0 to 10 draws that exact moment. The same t always gives the same picture. No timers, no Math.random without a fixed seed.
- Set window.ready = true when the first frame can be drawn.
- When the page is opened normally, it plays the film in a loop.

You cannot run a browser here, so check your work by reading and reasoning. Finish when index.html is complete.