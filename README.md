# P1 Driver Ratings

Every driver rating handed out on [P1 with Matt & Tommy](https://www.youtube.com/@mattp1tommy), as CSV.

After each race the show does a ratings episode: Matt gives every driver a mark out of 10, Tommy gives his, and they read out the fan vote average. Those three numbers, for all 22 drivers, for every round — that's what's in here.

## Why this exists

Mostly for the fun of it. The numbers get spoken once on a podcast and then vanish; nobody keeps them anywhere you can actually use. So now there's a copy you can plot, sort, argue with, or feed into whatever cursed spreadsheet you've got going.

Who's Matt's favourite driver, really? Which one does Tommy have a blind spot for? Where do the fans wildly disagree with both of them? Go find out — it's a season-long dataset and it's yours to mess with.

## What's here

```
data/2026/
  01-australian-gp.csv
  02-chinese-gp.csv
  ...
  11-hungarian-gp.csv
  README.md          <- the detailed one: conventions, episode links, methodology
```

One file per round, named by the official round number and race. 2026 rounds 1–11 are in, up to the Hungarian GP. New rounds get added by hand as the episodes air.

## How to read it

Every file has the same five columns and the same 22 rows:

```csv
driver,team,matt_rating,tommy_rating,fan_rating
Alexander Albon,Williams,6,6,6
Fernando Alonso,Aston Martin,6,7,5
Kimi Antonelli,Mercedes,9,8,9
```

| Column | What it is |
|---|---|
| `driver` | Full name as Wikipedia writes it, accents kept — `Nico Hülkenberg`, `Sergio Pérez` |
| `team` | Short constructor name — `Red Bull`, not the sponsor-stuffed entrant name |
| `matt_rating` | Matt's mark, 0–10 |
| `tommy_rating` | Tommy's mark, 0–10 |
| `fan_rating` | The fan vote average as **read out on the episode** — never recalculated from the poll |

A few things that will save you a headache:

- **Rows are always all 22 drivers, alphabetical by surname.** Same shape every file, so you can concatenate them without thinking.
- **A blank cell means no rating was given** — it is not a zero. Zero is a real value the fans have actually handed out.
- Blanks come from "NA" rounds (the show's rule: if you don't start through no fault of your own, you get no mark, so the season average isn't skewed) or from a value simply never being read on air. There are 7 blank cells across 726 — R1 Hülkenberg and R10 Russell were NAs, and R1 Sainz's fan number was never announced.
- **Sprint weekends are one rating, not two.** The show does a single episode per round covering the whole weekend.
- The hosts deal in whole numbers. They've said so on air, and they get asked about half marks constantly.

Only the drivers get rated. Any team number you see is somebody's average, not something the show said.

For the full conventions — episode links per round, the alias catalogue, how edge cases were decided — see [`data/2026/README.md`](data/2026/README.md).

## This was gathered by an AI, and it might be wrong

Worth being upfront: this dataset was extracted from the episodes by an AI agent working through transcripts, the video's on-screen rating cards, and the audio. It was checked hard — every value was cross-referenced against the show's own graphics, and the season averages were reconciled against the mid-season specials — but it is not hand-typed by a human who watched all eleven episodes.

Mistakes have already been found and fixed. Four of them: three drivers in the Australian GP where Matt's and Tommy's ratings had been swapped, and one straight-up typo in Miami. Assume there are more.

If a number looks wrong to you, **it might be**. Please say so.

## Reporting a correction

Open an issue or a pull request. The one thing that makes a correction actionable:

> **Link the exact second of the video where the rating is given.**

YouTube does this with `&t=` and a number of seconds. Right-click the video at the moment → "Copy video URL at current time", or just append it yourself:

```
https://www.youtube.com/watch?v=9CPyquzNASs&t=398s
```

That's the R1 Australian GP episode at 6:38, which happens to be where Matt gives Gasly an 8.

A good report looks like this:

> **R1 Australia — Gasly.** File says Matt 7 / Tommy 8. It's backwards.
> Tommy's 7: https://www.youtube.com/watch?v=9CPyquzNASs&t=358s
> Matt's 8: https://www.youtube.com/watch?v=9CPyquzNASs&t=398s

That's a real example — that swap was reported, verified against both the timestamps and the on-screen cards, and fixed. Two links and one sentence is all it takes.

Without a timestamp a correction can't be verified, and it won't get applied. With one, it takes about two minutes. Episode links for every round are in [`data/2026/README.md`](data/2026/README.md).

**The episodes are the ground truth.** Not the show's own spreadsheet, not F1 media ratings, not what a driver deserved. If a host said a number on air, that number is what belongs in the file — even when they later change their mind, and even when it's obviously mad.
