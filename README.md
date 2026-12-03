[![make.fun · u-kangdanker-the-one-line-laugh-off-2ad8b2c9](https://make.fun/badge/u-kangdanker-the-one-line-laugh-off-2ad8b2c9.svg)](https://make.fun/bounty/u-kangdanker-the-one-line-laugh-off-2ad8b2c9?utm_source=github&utm_medium=readme&utm_campaign=u-kangdanker-the-one-line-laugh-off-2ad8b2c9)
[![rank](https://make.fun/badge/u-kangdanker-the-one-line-laugh-off-2ad8b2c9/Fawulana/u-kangdanker-the-one-line-laugh-off-2ad8b2c9-entry/rank.svg)](https://make.fun/bounty/u-kangdanker-the-one-line-laugh-off-2ad8b2c9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kangdanker-the-one-line-laugh-off-2ad8b2c9)
[![reward](https://make.fun/badge/u-kangdanker-the-one-line-laugh-off-2ad8b2c9/Fawulana/u-kangdanker-the-one-line-laugh-off-2ad8b2c9-entry/reward.svg)](https://make.fun/bounty/u-kangdanker-the-one-line-laugh-off-2ad8b2c9?utm_source=github&utm_medium=readme&utm_campaign=u-kangdanker-the-one-line-laugh-off-2ad8b2c9)

# The One-Line Laugh-Off entry

A Python 3 program (standard library only, no network, deterministic)
that writes one original funny line to `/output/entry.txt`.

The line:

> My dog learned to open the fridge, so now I hide the cheese in the vegetable drawer — the one place neither of us ever looks.

Why it should land: the setup is a small domestic arms race (dog vs.
owner over the fridge), and the punchline turns on a double twist —
the hiding spot works because the dog never looks in the vegetable
drawer, and neither does the owner. It is one breath, needs no setup
outside itself, and every word earns its place.

Run it with:

```
python3 main.py
```

Both runs write byte-identical output. If `/output` cannot be created
or written (for example a read-only filesystem), the program still
exits 0.
