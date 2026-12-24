# Does a "verify" skill help Claude Code?

Boris Cherny, who made Claude Code, keeps repeating one tip: give Claude a way to check its work. This test compares the same coding jobs with and without a skill modelled on the three steps [he posted on X](https://x.com/bcherny/status/2135821781680509089) on 23 December 2026.

Three small Node projects, one feature request each, four runs per project and group. Hidden checks decided whether the result worked.

| Model | Skill | Runs that worked | Skill started | Middle time | Middle cost |
|---|---|---|---|---|---|
| Opus 5.6 | no | 12 of 12 | | 36 s | $0.25 |
| Opus 5.6 | yes | 12 of 12 | 11 of 12 | 56 s | $0.34 |
| Haiku 5.5 | no | 12 of 12 | | 58 s | $0.015 |
| Haiku 5.5 | yes | 12 of 12 | 0 of 12 | 66 s | $0.017 |

The skill made no difference to whether the code worked. In every run, with or without it, Claude started the real program before saying it was done.

Haiku never started the skill as a skill, but in 11 of 12 runs it opened the file and read it.

All 48 runs are in [results.csv](results.csv). The rules are in [PROTOCOL.md](PROTOCOL.md).

## Use the skill

Copy `skill/verify` to `.claude/skills/verify` in your project and put your start command in the project's README.md. Type `/verify` in Claude Code, or let Claude pick it up.

## What this does not prove

- The projects are small and have a clear readme. A large or messy project may give a different result.
- It is 12 runs per group and model. It cannot prove or disprove the "2-3x" quality claim from January.
- The Haiku round was added after the Opus result was known.
- Claude helped build the projects and the checks.

This test is independent. Boris Cherny and Anthropic did not take part in it or endorse it.

## Repeat the test

The three projects, the requests and all 32 checks are in the [free lab on Skool](https://www.skool.com/trending-tested-lab-3764).
