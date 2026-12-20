# Bloxie Hunt

A blocky creature-catching game for phones. Climb a 10-floor tower, catch Bloxies, evolve them and beat every floor boss. Everything is in plain HTML and JavaScript: no build step.

## Put it on GitHub Pages (free URL)

1. Create a new **public** repository on GitHub, for example `bloxie-hunt`.
2. Upload everything in this folder to the repository's root: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll` and the `icons` folder. (On github.com: **Add file → Upload files**, then drag the files in. Or use GitHub Desktop.)
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
4. After a minute or two the game is live at `https://<your-username>.github.io/bloxie-hunt/`.

## Install it on a phone

- **Android (Chrome):** open the link, then menu **⋮ → Add to Home screen** (or **Install app**). The game also has an **Install app** button on its **?** screen when Chrome offers one.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

It then opens full screen from its own icon and keeps working with no internet. Progress is saved on the phone.

## Updating the game

After you change `index.html`, open `sw.js` and bump `VERSION` (for example `bloxie-v2`), then upload both files. Phones pick up the new version the next time the game is opened online.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game |
| `manifest.webmanifest` | App name, icon and full-screen settings for "Add to Home screen" |
| `sw.js` | Offline support |
| `icons/` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
