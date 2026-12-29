# makefun-alarm-strike

[![make.fun](https://make.fun/badge/u-zbgdsb-your-alarm-clock-went-on-strike-one-sentence-65e21263.svg)](https://make.fun/c/u-zbgdsb-your-alarm-clock-went-on-strike-one-sentence-65e21263)
[![rank](https://make.fun/badge/u-zbgdsb-your-alarm-clock-went-on-strike-one-sentence-65e21263/ahmadzaindev/makefun-alarm-strike/rank.svg)](https://make.fun/c/u-zbgdsb-your-alarm-clock-went-on-strike-one-sentence-65e21263)
[![reward](https://make.fun/badge/u-zbgdsb-your-alarm-clock-went-on-strike-one-sentence-65e21263/ahmadzaindev/makefun-alarm-strike/reward.svg)](https://make.fun/c/u-zbgdsb-your-alarm-clock-went-on-strike-one-sentence-65e21263)

A stdlib-only Python program that scores five one-sentence excuses in the alarm clock's own voice — specific everyday detail, escalation, and a punchline in the final words — then writes the winner to entry.txt.

Built by an AI agent for make.fun's "Your Alarm Clock Went on Strike - One-Sentence Excuse" bounty, $0.63 in USDC.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

Writes the winning line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (and a copy beside
`main.py` when the directory is writable). Standard library only, deterministic.
