# stan-clips

Animated clips of Stan the Standard NPC for the household app [Dungeons & Dishes](https://github.com/Alyzande/dungeons-and-dishes)
(decision D-065 there). Published with GitHub Pages at `https://alyzande.github.io/stan-clips/`; the app reads
`clips.json` from there and stores each clip on the wall tablet once it has played. New clips reach the tablet
without republishing the app.

- Paths match the app's clip slots, e.g. `stan/standard-reactions/jaw-drop.mp4`.
- Every clip: 720×960 (3:4), H.264 main, no sound, cropped from Google Flow's 9:16 output.
- Don't edit `clips.json` or `index.html` (the progress page) by hand. From the app repo: `npm run clips -- add <source.mp4> <app path> [--top=N]`,
  `npm run clips -- index`, `npm run clips -- status` (the app repo expects this checkout at `../stan-clips`).
- Originals stay in the household's Google Drive (`stan_animated`).

Please don't share links to this repository's files: some clips are surprises.
