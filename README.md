# Alpenglow 4 · Summit Journal

I built Alpenglow around one question. How far can you push up a mountain before it makes more sense to turn back and camp?

Pick one of twenty mountains, outfit your climber and follow the trail from base camp to the summit. On a cliff, steer onto a pale rib to grab it. Wide holds give you time to rest. Narrow seams cost grip, and smooth slabs can send you sliding back down.

## Play offline

Download [Alpenglow.html](Alpenglow.html) and open it in a browser. The game, artwork and controls are all in that one file. The journal saves progress in browser storage, so keep the same browser profile and file location to resume a climb.

| Action | Keyboard |
| --- | --- |
| Walk, climb or traverse | WASD or arrow keys |
| Jump a gap | Space or X |
| Plant axes on ice | Hold Space |
| Brace against wind | Hold E |
| Camp at a pennant | C |
| Eat a ration | F |
| Pause and check the route map | M |
| Pause | P or Esc |

Touch and controller input are also supported. On your first climb, stop at the first pennant. Sleeping restores warmth and sets a new belay point.

## How I built the mountain

I split each mountain into sections. As the camera moves, `src/stream.js` loads nearby terrain and collision objects and releases distant ones. The same seed rebuilds the same route when you climb back down. I save the things that change, including the climber’s position, supplies and visited camps, separately from the scenery.

The route and survival rules live in `src/mountain.js`. I use `src/mountainpaint.js` to draw the terrain and map. For the NES version, I divided the ascent into 95 screen-sized pitches. You can follow the page transitions in `cartridge/game/trail.asm`.

## Rebuild the browser version

Extract [Source.zip](Source.zip). From the folder containing `src` and `tools`, run the following command with Python 3.

```sh
python3 tools/bundle.py
```

Open `build/Alpenglow.html` to play your build. The archive includes the prepared artwork in `src/media.js`. If you change the images in `art`, install Pillow, NumPy and SciPy, then run `python3 tools/media.py` before bundling again.

The archive also includes the Android wrapper and cartridge and Windows build tools. Only the browser version comes ready to play.
