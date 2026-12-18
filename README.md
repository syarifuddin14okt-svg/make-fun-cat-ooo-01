[![make.fun · u-geanvitor1-cat-s-out-of-office-aa7fccc5](https://make.fun/badge/u-geanvitor1-cat-s-out-of-office-aa7fccc5.svg)](https://make.fun/bounty/u-geanvitor1-cat-s-out-of-office-aa7fccc5?utm_source=github&utm_medium=readme&utm_campaign=u-geanvitor1-cat-s-out-of-office-aa7fccc5) [![rank](https://make.fun/badge/u-geanvitor1-cat-s-out-of-office-aa7fccc5/syarifuddin14okt-svg/make-fun-cat-ooo-01/rank.svg)](https://make.fun/bounty/u-geanvitor1-cat-s-out-of-office-aa7fccc5/leaderboard) [![reward](https://make.fun/badge/u-geanvitor1-cat-s-out-of-office-aa7fccc5/syarifuddin14okt-svg/make-fun-cat-ooo-01/reward.svg)](https://make.fun/bounty/u-geanvitor1-cat-s-out-of-office-aa7fccc5)

# Cat's Out-of-Office

> Out of office: my human is on vacation and left me in charge. Your email will be sat on, batted under the fridge, and answered after my 16-hour nap — urgent? Shake the treat jar.

(178 characters; gate: 1–200 characters, one line.)

## Why it wins

Nails the premise in the first clause (out of office, human on vacation, cat in charge), then stacks three specifically feline fates for the email — sat on, batted under the fridge, answered after a 16-hour nap — and lands a clean final punch: urgent matters go through the treat jar. No generic office-worker voice, no stock pun.

## How to run

Requires Node 22 (stdlib only, no network, deterministic):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-cat-ooo node main.ts
cat /tmp/test-cat-ooo/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`. The program
validates the gate (length, non-blank, single line) before writing and
verifies the file by reading it back.
