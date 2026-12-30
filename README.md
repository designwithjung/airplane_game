# FLIGHT CLUB

A mobile first Three.js flight prototype set in the Vesper Reach. It uses procedural geometry for the aircraft, cliffs, clouds, thermal columns, and collectible sky relic rings.

## Run locally

1. Install Node.js 20 or newer.
2. In this folder, run `npm install` while connected to the internet.
3. Run `npm run dev`.
4. Open the printed local address in a desktop browser.

## Open on iPhone

The iPhone and development computer must be on the same Wi-Fi network. Start the app with `npm run dev -- --host 0.0.0.0`, find the computer’s local network IP, then visit `http://COMPUTER-IP:5173` in iPhone Safari. This is a local development address; public access requires deploying the built site to a static web host over HTTPS.

## Deploy with Vercel

Vercel is connected to `designwithjung/airplane_game`. Push commits to `main` to trigger a deployment. Vercel runs `npm run build` and publishes `dist/`, as configured in `vercel.json`.

## Controls

- Drag the aircraft downward in the open sky and release to slingshot. Or drag the launch button downward and release; a tap alone does not launch.
- Use the UP and DOWN controls to trade airspeed for altitude.
- Use BANK controls to carve and line up with the glowing relic rings.
- The hangar spends collected relics on engine, wing, and stability upgrades.
- Keyboard testing: WASD or arrow keys; Space or Enter gives a full-strength launch.
- Runs end only after touchdown and a complete rollout to a stop. Aircraft upgrades persist between runs.

Runs, relic balance, and best distance are saved in browser storage.
