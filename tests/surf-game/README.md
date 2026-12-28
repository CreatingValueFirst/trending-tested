# Opus 5.6 vs GPT-6.3 Astra: a 3D surf game

Both models got the same request three times: build a playable 3D surf game in one HTML file. Run on 25 December 2026.

| Model | Checks passed | Average cost |
|---|---|---|
| Claude Opus 5.6, in Claude Code | 12, 12 and 12 of 12 | $2.76 |
| GPT-6.3 Astra, in Codex | 12, 12 and 12 of 12 | $0.34 |

The checks could not separate the two. The price could: an Opus game cost about eight times as much. Which game looks better is a matter of taste, so all six are shown in the [video](https://www.youtube.com/watch?v=YwhuxrOjih8).

All six runs are in [results.csv](results.csv). The Opus price is Claude Code's own estimate. The Astra price is the tokens it used at list price. Don't compare the times: some Astra runs include waiting for API credit.

## Repeat it

You need Node.js and a coding agent.

1. Put `three.module.min.js` and `three.core.min.js` in an empty folder. They are in the `build` folder of the `three` package on npm.
2. Give your agent the text in [PROMPT.md](PROMPT.md) in that folder.
3. Save [check.mjs](check.mjs) next to the folder, then run:

```
npm i playwright
npx playwright install chromium
node check.mjs your-game-folder
```

The checks were written and run on a Mac.

The six finished games, and six ski games from a second round, are in the [free lesson on Skool](https://www.skool.com/trending-tested-lab-3764/classroom/eddfb556?md=dd337b63661046eeb4778d4fe76069fb).

## What this does not prove

- It is one kind of game, with three tries per model.
- Both models ran on default settings. For Astra in Codex that means low effort.
- Claude Code wrote the request and the checks, and Claude is one of the two players.
- The checks look at whether the game works. They say nothing about whether it is fun.
