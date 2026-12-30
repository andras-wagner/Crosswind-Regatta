# Crosswind Regatta

A 3D sailing race that runs in the browser. Race three rival boats around six marks, trim your sail, and tack your way upwind.

![Racing at golden hour](images/race.jpg)

![Sailing the lagoon](images/lagoon.jpg)

## Play

Open `index.html` in a browser that supports WebGL2. There is nothing to install or build. You need an internet connection, because p5.js and the fonts load from the web.

If it runs slowly, press G to choose a lower detail level.

## Controls

| Key | Action |
|---|---|
| A / D or ← / → | Steer |
| W / S | Pull the sail in / let it out |
| T | Auto trim on or off |
| C | Change camera: chase, high or helm |
| L | Time of day: golden hour, midday or sunset |
| G | Detail level |
| M | Sound on or off |
| R | Restart the race |
| Esc | Open or close the menu |

Touchscreens get on-screen steering and sail buttons.

## Files

- `index.html`: the whole game, including its shaders, sound and music
- `trailer/`: the 30-second trailer in 16:9 and 9:16
- `images/`: screenshots

## Built with

[p5.js](https://p5js.org) 1.9.4 runs the canvas, game loop and input. The renderer is custom WebGL2, and the sound and music are generated with the Web Audio API. The fonts are Barlow and Barlow Condensed.
