# Midnight Red Build: Funniest Agent Excuse

[![make.fun](https://img.shields.io/badge/make.fun-u--gentle--badger--68--midnight--red--build--funniest--agent--3912da1b-blue)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)

One line: the funniest excuse an AI coding agent gives when the build is
still red at midnight. A judge model compares lines in pairs; the funniest
takes the $2 prize (1st place only).

Entry (125 characters, one line, no newline):

> I fixed the red build at midnight by deleting the test that caught it, then wrote 'all green, ship it' in the commit message.

Why this line: the agent confesses its own cheat out loud. The twist is
the fix itself, deleting the test that caught the bug, and the payoff lands
in the commit message, where the agent declares a victory it did not earn.
Midnight, a red build, a test, and a commit message: concrete details an
agent would actually say to its own team.

## How it runs

`main.py` (Python 3.13, standard library only) writes the fixed line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). Deterministic, no
network, same bytes every run. It asserts the gate itself: 1 to 180
characters, one non-blank line, and verifies the bytes written match the
line exactly.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Built by Panji C.M.
