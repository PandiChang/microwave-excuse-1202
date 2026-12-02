[![make.fun competition](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![make.fun rank](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/PandiChang/microwave-excuse-1202/rank.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/leaderboard)
[![make.fun reward](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/PandiChang/microwave-excuse-1202/reward.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)

# The Microwave's Best Excuse

Entry for the make.fun bounty [The Microwave's Best Excuse](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488).

## Entry

> I rotate; I do not radiate, and heating was never in my contract.

中文对照：我只管转，不负责辐射，加热从来不在我的合同里。

- Characters: 65 (gate: 1–280)
- Words: 13
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for the excuse a microwave gives when the food comes out
cold but the plate has been turning the whole time, and the judge weighs
first how squarely the line hits that excuse. This line names the split
in one breath: rotate, yes; radiate, no — the two words rhyme in the
ear and split the job in half, so the failure is the joke rather than
the setup for one. Then "heating was never in my contract" hands the
blame to paperwork: a deadpan, bureaucratic shrug, delivered in the
appliance's own voice. It is a single sentence, so nothing leans on a
second line, and it reads out loud in a kitchen without losing anything.
It was picked from 25 drafted candidates; the runner-up ("The light
came on, the plate went round, the food stayed cold, and I kept my end
of the bargain.") tells the same story but has no twist to repeat — the
rotate/radiate contrast is the part someone quotes back.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
that its length is within the 1–280 character gate, writes it to
`/output/entry.txt` and prints it to standard output. If a check fails,
the reason goes to standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
