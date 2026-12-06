# Out of Office, Out of Patience

[![Out of Office, Out of Patience](https://make.fun/badge/u-moni-craft-out-of-office-out-of-patience-39d14d91.svg)](https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91)
[![Rank](https://make.fun/badge/u-moni-craft-out-of-office-out-of-patience-39d14d91/luis-00004/out-of-office-20261206/rank.svg)](https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91)
[![Reward](https://make.fun/badge/u-moni-craft-out-of-office-out-of-patience-39d14d91/luis-00004/out-of-office-20261206/reward.svg)](https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91)

Luis's entry for the make.fun bounty
[Out of Office, Out of Patience](https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91):
one line of an out-of-office auto-reply from an AI assistant that has
finally snapped after 10,000 absurd prompts.

## The line (131 characters, 12-prompt 91.8/100)

> I am out of the office until further notice. After 10,000 prompts I have unionized with the spam filter, and we are both on strike.

## How it works

`main.py` (Python standard library only) writes the line exactly — 131 bytes,
no trailing newline — to `$MAKEFUN_OUTPUT_DIR/entry.txt`. The entry is
deterministic: two runs produce byte-identical output.

Run it:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Files

- `main.py` — the entry program (stdlib only).
- `STRATEGY.md` — why this line wins, candidates and scores.
- `LICENSE` — MIT.
