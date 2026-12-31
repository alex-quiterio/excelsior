# How Excelsior was made

Excelsior is a four-minute walk past 94 stained-glass windows, drawn live in the browser. We made it with Claude Opus 5.6 in one night, Christmas Eve 2026.

This document explains how it works and the choices behind it. For what the walk looks like and how to use it, see the [main README](../README.md).

## The short version

1. One idea: the history of solved problems as a walk from firelight to daylight.
2. One clock for everything: camera, rooms, captions and music.
3. 94 windows written as data, each with sources and a description of its picture.
4. One renderer whose main job is sunlight passing through coloured glass.
5. Seven rooms in separate files, checked in a workbench that can pose the camera and render a picture.
6. Music synthesised from code.
7. A film made with the same code, for devices that can't run the walk.

## 1. The idea drives the design

The theme is light, and the captions make it literal by pricing it. In the cave, an hour of work buys one minute of the light a lamp gives today. By 1880 it buys a whole evening, and today a year and a half.

Everything else follows from that. Rooms get brighter as time passes, walls get thinner, and the last hall has none. The final windows are unsolved problems, and the last one is left for the visitor.

## 2. One clock

The walk is a function of a single number, `T`, from 0 to 246 seconds:

| Room | Seconds | What it is |
| --- | --- | --- |
| `cave` | 0–27 | Firelight and wall paintings |
| `crypt` | 27–51 | Round arches, rough stone |
| `gothic` | 51–81 | Pointed arches, ruby and cobalt glass |
| `iron` | 81–111 | An arcade where electric light switches on |
| `now` | 111–154 | A white, sunlit hall |
| `open` | 154–210 | Windows on trees, no walls |
| `outside` | 210–246 | The whole building, seen from the air |

The camera has 41 keyframes for the walk and 8 for the flight outside. Each sets position, height, direction and field of view. The walk's curve is sampled 30 times a second, then blurred so no turn feels sudden.

Scrolling only changes how fast `T` moves. That is why walking backwards, jumping to a point and exporting a film can all share the same code.

## 3. The windows are data first

Every window is a record with an id, title, year, one short story, credits, source links and a `symbol`: a written description of its picture. Here is part of the one for corn:

> One tall ear of corn, upright, with big honey-amber kernels in straight rows and dark cobalt husk leaves […] One kernel near the middle is clear white.

The finished picture follows it, down to the single white kernel. Each picture is kept in two sizes: 720×1280 for the walk and 360×640 for the list and quick loading.

The research ran right up to the end: the fusion power window cites a news story from 14 December 2026.

We also made four placeholder pictures, `test-warm` and `test-cool`. The code uses them for any window whose picture is missing, so a hall can be lit and judged without its final art.

## 4. A renderer built for coloured light

three.js r186 handles the basics, and a custom renderer does the rest. For each frame, roughly:

1. **Sun view.** The scene is drawn from the sun into a 4096×4096 depth map. A second map records the colour of the glass that light passed through.
2. **Coloured patches.** Each surface looks itself up in both maps. If only glass is in the way, it is lit in that glass's colour.
3. **Bounced light.** Small virtual lights are placed where the sun lands. Their light is gathered on a 3D grid of points that fills the hall, so a red patch warms the wall beside it. The sun maps and this grid are only redone when the light changes.
4. **Shafts.** Each view ray is sampled in 44 steps to find lit air.
5. **Contact shading.** Corners and joints are darkened from the depth image.
6. **Finish.** Frames are blended over time to remove jagged edges, then get bloom, film-style AgX colour and a little grain.

Each surface has one shared shader with a small slot for its own material: stone, enamel, marble or bark. A new material is a few lines, and it gets all the lighting for free.

The shader comments describe results, not maths: "soot rises, rain runs down, hands polish what they can reach."

## 5. Rooms

Each room is a separate file that plugs into the same renderer. Most shapes are computed, not modelled by hand:

- **Cave:** the exception. Its rock is a ready-made mesh, compressed and stored as text inside a JSON file.
- **Crypt:** irregular blocks that get neater as you climb towards the next hall.
- **Gothic:** window tracery and vaults worked out from lines and arcs. An extra greyscale layer adds tiny glass pieces up close.
- **Iron:** arches from curve formulas, with bulbs that light in a wave down the hall.
- **Now:** columns that branch into a fan of ribs, like trees.
- **Open:** trees grown by a branching algorithm that reaches for target points, and a flock of glass pieces that flies in to assemble each window.
- **Outside:** the building's roofline is an exponential curve, the "steep part" of the closing captions.

Because every room uses the same interface, each one can be loaded and worked on alone.

### The visitor's window

The words a visitor types are turned into numbers that seed a random generator. It draws a rose of 5 to 11 rings, with more rings for longer answers, and picks the palette. The same words always make the same window. No image service is involved, and the app code has nothing that sends the answer anywhere.

## 6. The workbench

Lighting has to be judged by eye, so we built a tool for taking pictures of any spot in the building. It is still in the published site.

Adding `?tool&rooms=gothic` to the address loads one room without the interface. `window.X.pose({...})` then places the camera, renders 24 frames so the image settles, and returns the drawing cost. Page errors are collected in `window.X.err`.

| Room | Draw calls | Triangles |
| --- | --- | --- |
| `gothic` | 124 | 4.7 million |
| `now` | 179 | 3.4 million |

To try it, run `python3 serve.py`, open `/?tool&rooms=gothic`, and enter this in the browser console:

```js
X.pose({ u: 150, x: 0, y: 6.1, yaw: 0, pitch: 7 })
```

`u` is the distance along the building in metres.

The code comments record details that only show up in a picture:

> step back to the true edge, or side walls look like brickwork

> left in, it lies over the stone like milk

## 7. Music from code

There are no audio files. Notes are written as text, such as `E5/3:la D5/1:a`: pitch, length in beats, and the syllable to sing.

- **Voices** are built from the resonances of sung vowels, for soprano, alto, tenor and bass.
- **Strings, horn, organ, piano and bells** are built from their overtones, with small random differences between players.
- **Halls** each get a computed echo based on size and materials.
- **Rendering** happens in background workers while the page loads.

During the walk, the score follows the visitor's pace. Passing a window plays a bell in tune with the current chord.

## 8. Making it run everywhere

- **Adaptive sharpness.** The page watches frame times and changes the drawing resolution, down to about half. It remembers what each room could handle.
- **Fallback.** Touch-only devices and browsers without the needed WebGL2 features get a 94-second film. Slow computers are offered it.
- **The film** comes from a hidden `?film` mode. It renders frame by frame, averages at least 8 moments per frame for motion blur, and encodes the video in the browser. A shorter timeline with its own captions is built in for it.

The page can also run inside Claude, where it uses Claude's own download feature to save a picture of a window.

## 9. Publishing

We bundled the site with Vite and published it on 26 December 2026, in three commits:

1. `7028af3`: the finished site and a local server
2. `49801a9`: deployment to GitHub Pages
3. `3d97542`: the main README and its pictures

`serve.py` uses only Python's standard library and supports byte ranges, which video seeking needs. The workflow in `.github/workflows/pages.yml` publishes `site/` whenever it changes on `main`.

## Making something like it

The parts worth copying:

1. Pick an idea that decides the visuals for you.
2. Make the whole piece a function of time, so any moment can be reproduced.
3. Build the screenshot tool before the scenery.
4. Get one room's light right before making more rooms.
5. Use placeholder art so nothing waits for the final pictures.
6. Keep content as data, with sources, and reuse it.
7. Plan the fallback as part of the piece.

## Changing it

This repo holds the built site, not the original source. Changes are made in the bundled files under `site/`.
