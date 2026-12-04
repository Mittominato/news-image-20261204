# The World in One Picture — Friday 4 December 2026

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

[![rank](https://make.fun/badge/news-image-20261204/Mittominato/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

[![reward](https://make.fun/badge/news-image-20261204/Mittominato/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A program that draws a 1024x1024 newspaper front page summing up the world's
news of Friday 4 December 2026 — in pure TypeScript, standard library only,
with its own raster canvas, its own 5x7 bitmap font (upper- and lowercase),
its own vector scenes and its own PNG encoder. No network, no clock, no
randomness, no input files: every run writes byte-identical output.

## The day, in one image

| Story | What happened |
|---|---|
| **Lead — Apple** | Apple seeds iOS 27.3 beta 3, the third test build, with three new features for iPhone owners. First reported 4 December 03:54 UTC. *Mashable* |
| **Sky** | The Geminid meteor shower — the year's brightest — is visible from Friday and peaks on 14 December. *BBC* |
| **Cinema** | 'Maatrubhumi: May War Rest in Peace' opens in cinemas on Friday as planned. *Times of India* |
| **India** | Delhi notifies new wage rules: an eight-hour day, double overtime pay and two DA hikes a year. *India Today* |
| **Health** | Health costs, in clearer print — the push for hospital bills patients can actually read. *Deccan Herald* |
| **Sport** | Troy Deeney names his Premier League team of the week after the latest round. *BBC* |

The footer ticker repeats the day's line-up: Geminids tonight, 'Maatrubhumi'
opens, Delhi wage rules, iOS 27.3 beta 3.

## How it works

`main.ts` builds a 1024x1024 RGB raster in memory:

- **Canvas** — `fillRect`, `line` (Bresenham), `disc`, `ring` and
  `roundRect`, all hand-rolled on a `Uint8Array`.
- **Font** — a hand-designed 5x7 bitmap alphabet covering A-Z, a-z, 0-9 and
  punctuation, with greedy word wrap and centred drawing.
- **Scenes** — six small vector vignettes: an iPhone showing the new beta, a
  meteor shower over a hill, a cinema screen under a maroon curtain, a clock
  and factory for the wage rules, a hospital bill in big clear print, and a
  football pitch with the ball at the centre spot.
- **PNG** — a from-scratch encoder (CRC32 table, IHDR/IDAT/IEND chunks,
  zlib deflate level 9).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png — 1024x1024, under 1 MiB, identical on every run
```

Node 22 or newer. Nothing to install.

## Verification

- Ran from four different working directories (`/tmp`, `~`, `/`, the repo
  dir) and with all three output modes (argv path, `$MAKEFUN_OUTPUT_DIR`,
  default `./output`): all four PNGs share one sha256.
- Rendered image inspected visually twice: masthead and the red date band
  legible, all six scenes inside their frames, no text overflow, no clipped
  decks. Two fixes applied after the first inspection: a larger phone with an
  attribution block in the lead panel, and thicker meteor tails.

## A note on the news day

This entry was built early on 4 December 2026 (around 01:00 UTC), when the
day's news cycle had barely begun — almost no major story had been first
reported on 4 December yet. Every story in the image was verified as first
reported, or happening, on 4 December 2026 in some time zone; nothing from
1–3 December is shown as the day's news. A rebuild later in the day would
have a stronger story set.
