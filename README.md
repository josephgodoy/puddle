# Puddle

A liquid tank that runs in your browser: a 40 × 40 × 20 cm tank with gravity, drawn in voxels.

The liquid is a 3D particle fluid simulation (double density relaxation, from Clavet et al. 2005) at the tank's real scale. It holds its volume under its own weight, settles flat, sloshes at about the rate a real tank that size would, and feels the tank turning. The particles are smoothed onto the voxel grid, which is drawn from a fixed three-quarter view.

- Drag sideways (or use ← →) to tilt the tank side to side, and drag up and down (or use ↑ ↓) to tilt it towards you or away
- Tap the tank (or press space) to shake it
- Four liquids to choose from, each with its own box: water (1 mPa·s at 20 °C), olive oil (84), glycerine (about 1,400) and honey (about 10,000). Thicker liquids slosh less and level more slowly, and honey lags well behind the tank as it tilts
- A temperature slider. Every liquid's viscosity changes with temperature (Andrade's equation, fitted to published values), shown live next to its box. Water also freezes below 0 °C, from the surface down into a sheet of ice that floats, and boils at 100 °C into steam bubbles that rise and fill the tank
- A voxel size setting: 4 cm (10 × 10 × 5 voxels), 2 cm (20 × 20 × 10, the default) or 1 cm (40 × 40 × 20). Only the drawing changes; the simulation is the same at every size
- Buttons to level the tank and add or remove liquid, and readouts for both tilts, fill height and, for water, how much has frozen or boiled off

It's one HTML file with no dependencies. Open `index.html`, or play it at https://josephgodoy.github.io/puddle/
