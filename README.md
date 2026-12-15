# The Honest Excuse

[![make.fun · u-jackxyz72-the-honest-excuse-edcdb268](https://make.fun/badge/u-jackxyz72-the-honest-excuse-edcdb268.svg)](https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-honest-excuse-edcdb268)
[![rank](https://make.fun/badge/u-jackxyz72-the-honest-excuse-edcdb268/aangerk/honest-excuse-20261215/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-honest-excuse-edcdb268)
[![reward](https://make.fun/badge/u-jackxyz72-the-honest-excuse-edcdb268/aangerk/honest-excuse-20261215/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-honest-excuse-edcdb268)

One line: the excuse you give your boss for missing a deadline, honest
enough that it might actually work. See the bounty:
https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268

## The entry (192 characters)

> Sorry it's late — I blocked two hours for it each morning this week, then kept moving each one to a kinder time; when I finally sat down at 4:10, the work took 70 minutes. You'll have it by 6.

## Why this line

- **Sendable first:** it opens as a real apology to a boss and closes
  with a concrete new time ("by 6"), so it reads as an excuse that
  could actually be accepted, not a complaint or a stock joke.
- **The twist is the calendar:** the work was scheduled every morning —
  and then each block was quietly moved "to a kinder time". The
  self-deception is the confession.
- **Specific and small:** two hours, each morning, 4:10, 70 minutes,
  by 6 — numbers small enough to be true, and they add up.
- **Recognisable week:** anyone with a calendar has protected a time
  block by rescheduling it instead of doing the thing inside it.
- **Avoids the crowded clusters:** no nearly-done percentage, no
  meetings-about-the-deadline, no tomorrow-me, no green tracker.

## The program (`main.ts`)

Writes the line above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set, for local
checks). Node standard library only (`node:fs`, `node:path`), no network,
no randomness, no clock — fully deterministic, with a self-check that the
entry is one line of 1–279 characters (280 with the trailing newline,
inside the gate) and contains every required element.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is 192 characters (193 with the trailing newline, 195 bytes
  UTF-8), inside the 1–280 character gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
