# Night Court

A one-hoop, swipe-to-shoot arcade game. Vanilla HTML/CSS/JS, no backend, no build step.

## How to play

Pull the ball down and back, then release to shoot. Sink 5 in a row to level up (hoop moves and shrinks). 3 misses ends the run.

## Run locally

Just open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Deploy

Static site — works on Vercel, Netlify, GitHub Pages, or any static host. For Vercel:

```bash
npx vercel --prod
```

## Customizing

Everything lives in `index.html`:
- **Colors** — CSS variables at the top of the `<style>` block (`--court-top`, `--rim`, `--ball`, etc.)
- **Fonts** — Bebas Neue (numbers) and Space Grotesk (UI), loaded via Google Fonts
- **Difficulty** — `GRAVITY`, `POWER`, `MAX_RIM_W`/`MIN_RIM_W`, and the level-up threshold are in the `<script>` block
- **Lives** — `lives = 3` in `startGame()`

## License

MIT