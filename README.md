# Tilt the Tank

A little aquarium game for your phone. The water sloshes when you tilt the device (gyroscope / accelerometer), and you raise fish from eggs.

## Play

Open `index.html` over HTTPS (motion sensors need a secure page). Easiest: turn on **GitHub Pages** for this repo (Settings → Pages → Deploy from branch → `main` / root), then open the Pages link on your phone and tap **Enable tilt**.

Add it to your home screen for a full-screen app with its own icon:
- iPhone (Safari): Share → Add to Home Screen
- Android (Chrome): ⋮ → Add to Home screen / Install app

## How it works

- **Water** – shallow-water wave simulation driven by gravity from the phone's motion sensor. No sensor? Drag sideways on the water to tilt.
- **Spilling** – with the gyro on, tilt too far and water spills over the rim. The tank never empties (it stops at a quarter full). Tap the **faucet** at the top left to pour fresh water in; it turns itself off when the tank is 4/5 full, or tap it again to turn it off.
- **Sand** – sits on the bottom and only creeps when the tank is tilted steeply for a while.
- **Coins** – start with 15. Coins are only added manually, behind a password (only a hash of it is stored in the page).
- **Eggs (6 coins)** – buy one at a time and drag it into the tank. Only one egg incubates at a time; it hatches 24 hours after it starts, into one of 10 random fish. Eggs are glossy orange spheres that roll along the sand as you tilt the phone.
- **Food (4 coins for 15 pellets)** – tap the top of the tank, above the water, to drop one pellet at a time.
- **Growth** – fish start at level 1. Feeding a fish starts a 6-hour timer; when it runs out the fish grows one level, then it needs feeding again. Up to level 20. A hungry fish shows a sad face above it. Every new tank starts with one random level-1 fish.
- **Decor** – pebbles, seashell, plant, rock, treasure chest, castle. Drag them in, move them, or drag them out to return them.
- **Tap a fish** and it darts away.
- **Algae** – for every hour nobody touches the tank, a small spot of algae appears on the glass and slowly spreads. Tap **Sponge** and rub the glass to wipe it off; tap **Done** when finished.
- **Starving** – a fish that goes 48 hours without food dies. It floats belly-up near the surface with X eyes; drag it out of the tank to remove it.

Progress is saved in the browser's local storage on that device.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | Home-screen app settings for Android |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | App icons |
