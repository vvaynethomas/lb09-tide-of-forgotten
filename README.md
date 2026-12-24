# Tide of the Forgotten
A lighthouse beam that finds lost things. Faint clouds of particles drift in the dark; hold the beam over one and it condenses into a lost object, glows, chimes, and tells you who lost it.

Live: https://vvaynethomas.github.io/lb09-tide-of-forgotten/

## How to play
- Move the beam with pointer, finger or arrow keys. Sweeping past does nothing; you must **hold** on a cloud until its gold ring completes. Letting go lets it dissolve again.
- Return every object on the tide to clear it, then call the next tide: more objects, and a rarer one each time (rarity 1 to 3).
- 13 hand-drawn objects (umbrella, key, glove, glasses, teacup, boot, kite, balloon, music note, compass, lantern, pocket watch, ring), each with a short story.
- The **Shelf** keeps everything you have returned (and the current tide) in localStorage on your device. It can be cleared from the shelf panel.
- Modes: Calm (wide beam, still objects), Drift, Storm (tight beam, restless objects). Keys: arrows move, 1-3 mode, R new tide layout, S shelf, N or Enter next tide.

## Details
- Chime is synthesized with WebAudio after the first gesture; toggle with the Sound button.
- Honors prefers-reduced-motion (no trails, no drift, no pulsing).
- Adaptive performance guard trims ambient particles if frames run slow. For testing: `?amb=2000&guard=0`.
- Single self-contained index.html. No network, no build, no external requests. Seed LB-001 · transformation: liquefaction.
