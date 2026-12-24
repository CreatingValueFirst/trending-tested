# Verify test: rules, written before the first run (24.12.2026)

Question: does a "verify" skill make Claude Code hand over working code more often?

- Three small Node projects (shop, bank, booking), one feature request each. The same request text in both groups.
- Group A: the project as it is. Group B: the same project plus .claude/skills/verify/SKILL.md, modelled on the three steps Boris Cherny showed on X on 23.12.2026. The request does not mention the skill.
- Model: Claude Opus 5.6 in Claude Code 2.1.357, default effort, headless, sandboxed, no user settings or memory.
- Four runs per project and group: 24 runs. No run is dropped unless Claude Code itself crashes; a crashed run is repeated and listed.
- Hidden checks run after Claude has finished. Every check follows from the README or the request. A run "works" only if all its checks pass.
- Main number: how many of 12 runs per group work. Also: checks passed, whether the skill was used, whether the program was run, time and cost.
- We publish the result whichever way it goes. The projects are not changed after the first counted run.
- Limits: small projects, one model, 12 runs per group. It cannot prove Boris's "2-3x" claim, or disprove it.

## Follow-up, decided AFTER the Opus result (24 of 24 worked, no difference)

The same 24 runs, projects, requests, skill and checks with the smallest current model (alias "haiku"). Reported separately and always as a follow-up. No third round.
