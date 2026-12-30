# Crosswind Regatta

A 3D sailing race that runs in the browser. Race three rival boats around six marks, trim your sail, and tack your way upwind.

**[Play now](https://andras-wagner.github.io/Crosswind-Regatta/)**, no download or account needed.

![Racing at golden hour](images/race.jpg)

![Sailing the lagoon](images/lagoon.jpg)

## Play

[Play online](https://andras-wagner.github.io/Crosswind-Regatta/), or open `index.html` on your computer. Either way you need a browser that supports WebGL2, and there is nothing to install or build. You need an internet connection, because p5.js and the fonts load from the web.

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

## Documentation

- [How to play](docs/how-to-play.md): sailing basics, the course and the race display
- [How it works](docs/how-it-works.md): physics, rivals, waves and the renderer
- [Customising](docs/customising.md): change the course, wind, boats and lighting, or put the game online

## Trailer

Watch it in [16:9](trailer/crosswind-trailer-16x9.mp4) or [9:16](trailer/crosswind-trailer-9x16.mp4).

## Files

- `index.html`: the whole game, including its shaders, sound and music
- `docs/`: the documentation
- `trailer/`: the 30-second trailer in 16:9 and 9:16
- `images/`: screenshots

## Built with

[p5.js](https://p5js.org) 1.9.4 runs the canvas, game loop and input. The renderer is custom WebGL2, and the sound and music are generated with the Web Audio API. The fonts are Barlow and Barlow Condensed.

## Licence

No open-source licence has been granted for this game, so all rights are reserved. p5.js and the fonts are covered by their own licences.
