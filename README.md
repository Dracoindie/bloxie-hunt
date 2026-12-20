<p align="center">
  <img src="icons/icon-512.png" alt="Emberbit, the Blaze starter" width="128">
</p>

<h1 align="center">Bloxie Hunt</h1>

<p align="center">
  <b>Climb a 10-floor tower. Catch blocky creatures. Evolve them. Beat every boss.</b><br>
  A turn-based creature-catching game for phones, made from plain HTML and JavaScript.
</p>

<p align="center">
  <a href="https://dracoindie.github.io/bloxie-hunt/"><b>▶ Play now</b></a>
  &nbsp;·&nbsp;
  <a href="#install-it-on-your-phone">Install on your phone</a>
  &nbsp;·&nbsp;
  <a href="#how-to-play">How to play</a>
</p>

---

<p align="center">
  <img src="docs/bloxies.svg" alt="All 35 Bloxies and 10 floor bosses" width="100%">
</p>

## Features

- **10 floors, 10 zones**, from Sprout Meadow up to the Sky Throne, each with its own look and wild Bloxies.
- **45 Bloxies to collect**: 35 you catch or evolve, plus 10 floor bosses that might join you after you beat them (20% chance). The **Bloxie Book** shows a silhouette for each one you are still missing.
- **Turn-based battles built for one thumb**: four big buttons (Attack, Special, Swap, Catch).
- **10 types** with a strength chart. Picking the right type match is how you beat a boss early.
- **Catch ring**: tap when the shrinking ring hits the green zone. Weaken a Bloxie first and the zone grows.
- **Three ways to grow**: XP from battles, evolution (up to 3 forms), and feeding duplicates for stars.
- **Bosses that fight back**: each boss announces its signature move a turn early, and from Floor 5 they power up halfway through. The final boss has 3 phases.
- **Works as a phone app**: add it to your home screen, play full screen, keep playing offline. Progress saves on your device.

## Install it on your phone

| Phone | Steps |
|---|---|
| **Android** (Chrome) | Open the [game link](https://dracoindie.github.io/bloxie-hunt/), then menu **⋮ → Add to Home screen** (or **Install app**). |
| **iPhone** (Safari) | Open the [game link](https://dracoindie.github.io/bloxie-hunt/), tap **Share → Add to Home Screen**. |

It then opens from its own icon in full screen and works without internet. The game's **?** screen also has **Full screen**, **Vibration on/off** and, on Android, an **Install app** button.

## How to play

1. **Pick a starter.** Leafloaf (Leaf), Splashby (Splash) or Emberbit (Blaze). Leaf beats Splash, Splash beats Blaze, Blaze beats Leaf.
2. **Walk into a floor portal.** Tap or hold where you want to go (arrow keys or WASD on a computer).
3. **Battle wild Bloxies** by walking into them. Their level floats above their heads.
4. **Catch them.** Lower their HP, press **Catch**, and tap when the yellow ring is inside the green zone. The smallest ring is a perfect catch.
5. **Build your team.** You carry 6; extras go to storage. Swap them and pick a leader in the tower lobby.
6. **Walk into the boss gate** at the top of the floor, choose 4 Bloxies, and win to unlock the next floor. Lose and you go back to the floor start, keeping all XP and catches.

### Battle actions

| Button | What it does |
|---|---|
| **Attack** | Power 10, no type. Always available. |
| **Special** | Power 16 in your Bloxie's type. Usable every other turn. |
| **Swap** | Send out another Bloxie. Uses your turn. |
| **Catch** | Throw a capture cube (wild Bloxies only). A miss lets the wild Bloxie attack. |

The faster Bloxie moves first. Your team heals fully after every battle.

### Growing your Bloxies

| Way to grow | How it works |
|---|---|
| **XP** | The Bloxie that fought gets full XP, the rest of the team half. Wild win = 10 × enemy level, boss win = 50 × boss level. Next level needs 25 × current level. Max level 40. |
| **Evolution** | Starters evolve at Lv 8 and again at Lv 24. Other lines evolve between Lv 12 and Lv 33. Each form has +20% base stats. |
| **Feeding duplicates** | Catch a Bloxie you already own, then feed it to your copy from the **Team** screen: half a level of XP and +1 star (max 3, +5% stats each). |

## The tower

Every boss is **2 levels above the floor's average wild level**.

Each floor has its **main types** (common) plus rarer **visitors** of other types, and every floor has at least one type that is strong against its boss. Wild levels range from a little below the floor's usual level up to **one level under the boss**, so no wild Bloxie is ever as strong as the boss.

| Floor | Zone | Main types | Visitor types | Wild levels | Boss | Boss level | Phases |
|---:|---|---|---|---|---|---:|---:|
| 1 | Sprout Meadow | Leaf, Splash | Blaze, Stone, Wind | 1–4 | Mossaroo (Leaf) | 5 | 1 |
| 2 | Ember Trail | Blaze, Leaf | Splash, Stone, Spark | 4–7 | Flareox (Blaze) | 8 | 1 |
| 3 | Storm Quarry | Spark, Stone | Leaf, Metal, Splash | 7–10 | Thunderock (Spark/Stone) | 11 | 1 |
| 4 | Frost Caves | Frost, Splash | Blaze, Stone, Metal | 10–13 | Glacimoth (Frost) | 14 | 1 |
| 5 | Windy Peaks | Wind, Spark | Frost, Stone, Leaf | 13–16 | Galehawk (Wind) | 17 | 2 |
| 6 | Iron Factory | Metal, Blaze | Splash, Stone, Spark | 16–19 | Gearhulk (Metal) | 20 | 2 |
| 7 | Haunted Library | Shadow, Wind | Glimmer, Spark, Frost, Blaze | 19–22 | Inkwraith (Shadow) | 23 | 2 |
| 8 | Crystal Garden | Glimmer, Leaf | Shadow, Splash, Wind, Blaze | 22–25 | Prismdeer (Glimmer) | 26 | 2 |
| 9 | Volcano Core | Blaze, Stone, Metal | Splash, Leaf | 25–28 | Magmaw (Blaze/Stone) | 29 | 2 |
| 10 | Sky Throne | All 10 types | – | 27–31 | Glimmeron (Glimmer/Shadow) | 32 | 3 |

**Boss rules:** 1.5× HP, a signature move every 3rd turn that is announced one turn early (swap in a Bloxie that resists it), and a power-up at each new phase. Dual-type bosses switch which type they attack with when they change phase.

## Type chart

A move against a type it is strong against does **2×**. Against a type that is strong against it, **0.5×**. Everything else **1×**.

| Type | Strong against |
|---|---|
| Leaf | Splash, Stone |
| Splash | Blaze, Stone |
| Blaze | Leaf, Frost, Metal |
| Spark | Splash, Wind |
| Stone | Spark, Blaze, Frost |
| Frost | Leaf, Wind |
| Wind | Leaf |
| Metal | Frost, Stone |
| Shadow | Glimmer |
| Glimmer | Shadow |

Shadow and Glimmer hit each other hard, which makes the final boss the biggest test.

## Animations

<p align="center">
  <img src="docs/animations.svg" alt="Battle animations, frame by frame" width="100%">
</p>

## Run it on your computer

No build step and no dependencies. Serve the folder with any static server, for example:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` straight from disk also works, but offline support only switches on when the game is served from `localhost` or `https://`.

## Project files

| File | What it is |
|---|---|
| `index.html` | The whole game: data, sprites, world, battles and screens |
| `manifest.webmanifest` | App name, icons and full-screen settings for "Add to Home screen" |
| `sw.js` | Service worker that keeps the game playable offline |
| `icons/` | App icons, drawn from the game's own sprites |
| `docs/` | The images in this README |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

All Bloxies are drawn in code from blocks, so there are no image files for the creatures.

### Updating the live game

1. Edit `index.html`.
2. In `sw.js`, bump `VERSION` (for example `bloxie-v1` → `bloxie-v2`) so installed copies fetch the new files.
3. Commit and push to `main`. GitHub Pages redeploys in about a minute.

## Credits

Game design by [@Dracoindie](https://github.com/Dracoindie). Built with [Claude Code](https://claude.com/claude-code). All creatures, names and art are original.
