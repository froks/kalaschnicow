# Kalaschnicow

An endless side-scroller about a cow with rapid-fire udders.

**Play it: https://froks.github.io/kalaschnicow/**

- **On all fours**, the udders point down and the recoil lifts the cow like a jetpack.
- **Standing upright**, the cow shoots forward and gets pushed back.
- There is no jump button. Recoil is the only way over bales, barns and slurry pits.
- Milk is both ammo and fuel. It refills on the ground while not firing, or by eating clover.
- Kills made while airborne count double.

| Key | Action |
|---|---|
| A / D or ← / → | Walk |
| W or ↑ (hold) | Stand upright |
| Space or J | Fire |
| P or Esc | Pause |
| M | Mute |

Touch devices get on-screen buttons.

## Development

Everything is in `index.html`, with no build step: open it in a browser. The values that set the game's feel (recoil, gravity, milk use) are in the `T` object at the top of the script.

Pushing to `main` deploys to GitHub Pages.
