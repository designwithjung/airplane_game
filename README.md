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

1. Sign in to [Vercel](https://vercel.com/new).
2. Choose **a folder to deploy** and select this project folder: `referenced-chatgpt-conversation-this-is-an` (the folder containing `package.json`, `index.html`, and `vercel.json`).
3. Vercel should use the Vite preset, run `npm run build`, and publish `dist/`. Those settings are also in `vercel.json`.
4. Wait for the build to finish, then open the deployment URL Vercel shows. Test the launch screen and touch controls before sharing that URL.

The folder upload sends the project source to Vercel. This workspace does not have a Git remote, so later updates require another folder deployment unless you connect a repository.

## Controls

- Grip the launch button, drag downward until the sling is charged, then release. A tap without a pull does not launch.
- Use the UP and DOWN controls to trade airspeed for altitude.
- Use BANK controls to carve and line up with the glowing relic rings.
- The hangar spends collected relics on engine, wing, and stability upgrades.
- Keyboard testing: WASD or arrow keys; Space or Enter gives a full-strength launch.

Runs, relic balance, and best distance are saved in browser storage.
