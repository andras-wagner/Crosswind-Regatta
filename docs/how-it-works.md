# How it works

The whole game is one file, `index.html`. It holds the page, the styles, the simulation, the shaders, the 3D models and the sound. There are no image, model or audio files: everything is generated in code.

## Overview

| Part | What it does |
|---|---|
| World | Positions of the marks and islands |
| Wind and waves | A slowly shifting wind and six ocean swells |
| Sailing physics | Lift, drag, heel and steering for every boat |
| Rivals | Steering decisions for the three computer boats |
| Sound | Music and effects made with the Web Audio API |
| Game state | Race progress, collisions and finishing |
| Rendering | A custom WebGL2 renderer |
| HUD | The race display, drawn with HTML and 2D canvas |

p5.js creates the canvas and runs the loop, the timing and the keyboard input. The 3D drawing goes straight to the WebGL2 context.

## Coordinates

Distances are in metres. In the simulation, `x` points east and `z` points south. A heading `h` of 0 faces east, so a boat moves along `(cos h, sin h)`. The renderer adds `y` for height.

## Sailing physics

`sailForces` works out the apparent wind, which is the true wind minus the boat's own movement. From the angle between that wind and the sail it calculates lift and drag, then splits the result into a forward force and a sideways force.

`stepBoat` applies those forces. The forward force competes with water drag, the sideways force makes the boat slip and heel, and turning costs some speed.

`bestSheet` tries 25 sail settings and picks the one with the most forward force. Auto trim and the yellow trim marker both use it.

## Rivals

`aiInput` steers for the next mark. If the mark is too close to the wind, the boat holds an angle of about 49 degrees to the wind and tacks when the other side becomes better. It also steers around islands and tacks away if it stalls. The rivals follow the same physics as you, with their sail power set to 96%, 88% and 80%.

## Waves

The six swells are listed in `SWELL`. The JavaScript function `waveH` and the water shader calculate the same sum, so the boats sit on the waves you see. Waves are smaller near islands.

## What happens in each frame

1. Part of the sky is updated. Scattered light and 3D clouds are drawn into a panorama, one small tile per frame.
2. The fine ripples on the ocean are calculated.
3. The wake simulation moves forward. It covers a 200 metre area and holds ripples and foam.
4. Shadows are drawn. Island shadows are only redrawn when the light changes.
5. The reflected view of the scene is drawn.
6. Boats, islands and buoys are drawn in high dynamic range.
7. The water is drawn, using the reflection, the view below the surface and the wake.
8. Sky, spray and the mark's light beam are added.
9. Glow, light shafts, tone mapping and edge smoothing finish the image.

## Detail levels

| Level | Resolution scale | Anti-aliasing | Reflection scale |
|---|---|---|---|
| High | 100% | 4 samples | 50% |
| Medium | 80% | 4 samples | 40% |
| Low | 62% | 2 samples | 30% |
| Lowest | 48% | None | Off |

Auto starts on High, or Low on touchscreens, and adjusts to the measured frame time.

## Saved settings

The game stores four values in the browser's local storage and sends nothing anywhere: `crosswind-best`, `crosswind-mute`, `crosswind-gfx` and `crosswind-light`.

## External resources

The page loads p5.js 1.9.4 from cdnjs and the Barlow fonts from Google Fonts. To run the game offline, download both and change the two links in `index.html`.
