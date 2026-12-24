# One prompt, four Claude models

Every model got the same job in Claude Code: build a 10-second 3D film of a mechanical watch that assembles itself and then runs. Three runs per model, default settings, no browser to check the work. Run in December 2026.

| Model | Middle time | Fastest to slowest | Middle cost |
|---|---|---|---|
| Opus 5.6 | 9:53 | 9:02 to 10:56 | $2.04 |
| Opus 5.5 | 17:45 | 16:49 to 17:53 | $3.22 |
| Sonnet 5.6 | 4:23 | 4:15 to 4:26 | $0.59 |
| Sonnet 5.5 | 8:30 | 5:25 to 10:57 | $0.94 |

The middle time and the middle cost are worked out separately. Times are the `duration_ms` that Claude Code reports, so they can differ by a second from the video. Cost is what Claude Code reports at API list prices. All 12 runs are in [results.csv](results.csv).

## Repeat it

You need Node.js, Python 3 and Claude Code, logged in. A run uses your plan's limits or your API credit.

```
mkdir -p watch-test/watch && cd watch-test
npm pack three@0.180.0
tar xzf three-0.180.0.tgz
cp package/build/three.module.min.js package/build/three.core.min.js watch/
```

Save [PROMPT.md](PROMPT.md) in `watch-test`, then:

```
cd watch
claude -p --model claude-sonnet-5-6 --tools "Read,Write,Edit" --permission-mode acceptEdits --output-format json < ../PROMPT.md > ../result.json
python3 -m http.server 8000
```

Open http://localhost:8000 to see the film. The time and cost are in `result.json`, as `duration_ms` and `total_cost_usd`.

## What this does not prove

It is one visual task with three runs per model. It is not a ranking. Try the models on your own work.

[Watch the video](https://www.youtube.com/watch?v=3DcP1CdwwQ0) or [post your watch in the free lab](https://www.skool.com/trending-tested-lab-3764).
