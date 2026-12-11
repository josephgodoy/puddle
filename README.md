# Puddle

A liquid tank that runs in your browser: a 40 × 40 × 20 cm tank with gravity, drawn in voxels.

The liquid is a 3D particle fluid simulation (double density relaxation, from Clavet et al. 2005) at the tank's real scale. It holds its volume under its own weight, settles flat, sloshes at about the rate a real tank that size would, and feels the tank turning. It loses its slosh sooner than real water, within two or three swings, and a small slosh dies out before it swings back at all. The particles are smoothed onto the voxel grid, which is drawn in a three-quarter view you can turn.

- Drag sideways (or use ← →) to tilt the tank side to side, and drag up and down (or use ↑ ↓) to tilt it towards you or away
- Shift-drag, drag with two fingers, or use shift and the arrow keys to look around the tank. Level puts the tank and the view back
- Tap the tank (or press space) to shake it. P pauses, and 1 to 4 pick a liquid
- A slosh trace under the tank: how much higher the liquid stands at one wall than at the opposite one, side to side and front to back, over the last 8 s. It's measured straight up, so a tank held at a tilt reads about 0 once the liquid settles. Each trace shows the period it measures (from zero crossings, while the tank is held still) next to the period linear wave theory gives for a level tank of that depth, T = 2π / √(g k tanh(k d)) with k = π / L. A shake gives the cleanest reading. At the starting depth that's 0.8 to 1.0 s side to side, against 0.84 s in theory. Front to back it's usually 0.5 to 0.7 s, against 0.52 s, and sometimes about 0.3 s: the next mode that moves the two walls opposite ways, three half waves across the tank (0.29 s in theory). Hover over a trace, or focus it and use ← →, to read off any moment
- Four liquids to choose from, each with its own box: water (1 mPa·s at 20 °C), olive oil (84), glycerine (about 1,400) and honey (about 10,000). Thicker liquids slosh less and level more slowly, and honey lags well behind the tank as it tilts
- A temperature slider. Every liquid's viscosity changes with temperature (Andrade's equation, fitted to published values), shown live next to its box. Water also freezes below 0 °C, from the surface down into a sheet of ice that floats, and boils at 100 °C into steam bubbles that rise and fill the tank
- Drop ice cube (water only): a block of ice about 9 cm across, dropped in from the top. It floats with a little above the surface and melts in about 15 s at 20 °C; below 0 °C, water freezes onto it
- A voxel size setting: 4 cm (10 × 10 × 5 voxels), 2 cm (20 × 20 × 10, the default) or 1 cm (40 × 40 × 20). Only the drawing changes; the simulation is the same at every size
- Colour by depth, or by speed: five steps of one colour, from still to faster than 60 cm/s
- Tank options. Baffle: an 8 cm plate across the middle of the floor (there's no theory period side to side with it in). Open top: tip the tank past its rim and the liquid pours out, and steam escapes. Cut away: hides the half of the tank nearer you, to show inside
- Buttons to level the tank, add or remove liquid, pause, save a picture of the tank (PNG) and drop an ice cube, and readouts for both tilts, fill height (also marked on the ruler) and, for water, how much has frozen or boiled off
- Your settings (liquid, voxel size, temperature, colour and tank options) are remembered between visits

It's one HTML file with no dependencies. Open `index.html`, or play it at https://josephgodoy.github.io/puddle/
