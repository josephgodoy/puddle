# Puddle

An ultra-lightweight pixel water tank that runs in your browser: a 20×20 grid of water with gravity.

The water is a particle fluid simulation (double density relaxation, from Clavet et al. 2005) scaled to a tank about 40 cm across. It holds its volume under its own weight, settles flat, sloshes at about the rate a real tank that size would, and feels the tank turning. The particles are smoothed onto the 20×20 grid for drawing.

- **Drag left/right** (or use ← →) to tilt the tank and slosh the water around
- **Tap the tank** (or press space) to shake it
- Buttons to level the tank and add or remove water, and readouts for tilt, fill height and how much has frozen or boiled off
- A temperature slider: below 0°C the water freezes from the surface down into ice that floats, and at 100°C it boils into steam bubbles that rise and fill the tank
- A **Black and white** toggle that switches everything to grayscale (off by default)

It's one HTML file with no dependencies. Open `index.html`, or play it at https://josephgodoy.github.io/puddle/
