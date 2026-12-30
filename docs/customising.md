# Customising

Edit `index.html` in any text editor and reload the page. These values are easy to change. Search for the name to find each one.

| To change | Look for | Notes |
|---|---|---|
| The course | `MARKS` | A list of `[x, z]` positions in metres. The last one is the finish |
| How close you must pass | `MARK_R` | In metres |
| Islands | `ISLANDS` | Keep exactly five, because the shaders expect that number. The lighthouse island, `light: true`, must stay last |
| The wind | `updateWind` | `wind.spd` is in metres per second |
| The waves | `SWELL` | Direction, wavelength and height. Keep six entries |
| Rivals | `RIVALS` | Name, colours and `pow`, their sail power compared with yours |
| Your boat's colours | `HULL_COL` and `newBoat` | Red, green and blue from 0 to 255 |
| Lighting | `LIGHTS` | Sun height and direction, exposure, cloud cover and tint |
| Text on the start screen | `titleCard` | Ordinary HTML |

A few things to know when moving marks or islands:

- The mini-map is scaled for the current course, so a much larger course needs a change in `drawMap`.
- Boats are kept within 820 metres of the centre.
- Leave more than 14 metres between a mark and the nearest shore, or boats can't reach it.

## Putting it online

The game is a static page, so any web host works. To use GitHub Pages:

1. Open the repository's **Settings**, then **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then save.

GitHub shows the address on the same page after a minute or two.
