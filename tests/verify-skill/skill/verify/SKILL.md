---
name: verify
description: "Check a change to this project by running the real program and trying to break it. Use before saying any change to what the program does is done, but not for docs or tests alone."
user-invocable: true
---

Run everything from the project root. The start command is in README.md.

1. Start: run the real program, not only the unit tests.
2. Find edge cases, then run the program and try to break your changes: odd or huge input, the same thing twice, a restart halfway, the new option left out.
3. Say what you ran and what it showed. If it didn't start, give the error.
