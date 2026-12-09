# Puddle

A water tank that runs in your browser: a 40 × 40 × 20 cm tank of water with gravity, drawn as 20 × 20 × 10 voxels.

The water is a 3D particle fluid simulation (double density relaxation, from Clavet et al. 2005) at the tank's real scale. It holds its volume under its own weight, settles flat, sloshes at about the rate a real tank that size would, and feels the tank turning. The particles are smoothed onto the voxel grid, which is drawn from a fixed three-quarter view.

- Drag sideways (or use ← →) to tilt the tank side to side, and drag up and down (or use ↑ ↓) to tilt it towards you or away
- Tap the tank (or press space) to shake it
- Buttons to level the tank and add or remove water, and readouts for both tilts, fill height and how much has frozen or boiled off
- A temperature slider: below 0°C the water freezes from the surface down into a sheet of ice that floats, and at 100°C it boils into steam bubbles that rise and fill the tank
- A "Black and white" toggle that switches everything to grayscale (off by default)

It's one HTML file with no dependencies. Open `index.html`, or play it at https://josephgodoy.github.io/puddle/
