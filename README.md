# 🎮 Game Maker

A small browser-based game builder. Customize a catch-the-falling-items game (title, player, items, speed, time, lives, background) and play it instantly. Settings and best scores are saved in your browser with `localStorage`.

## Project structure

```
website/
├── index.html
├── style.css
├── script.js
└── README.md
```

No images or external libraries are used (all graphics are emoji drawn on a canvas), so there is no `assets/` folder to maintain.

## Run locally

Download all four files into one folder and open `index.html` in any modern browser.

## Host on GitHub Pages

1. Create a new repository on GitHub (e.g. `game-maker`).
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root (**Add file → Upload files**, then **Commit changes**).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose the **main** branch and the **/ (root)** folder, then click **Save**.
6. Wait a minute, then open `https://<your-username>.github.io/<repository-name>/`.

## How to play

- Move the player with the **← / →** keys, the **mouse**, or by **touch** on mobile.
- Catch the good items to score. Avoid the bad ones, which cost a life.
- The game ends when time runs out or you lose all lives.

## Ideas to extend

- Add sound effects and new emoji sets.
- Add difficulty presets.
- Add a leaderboard.
