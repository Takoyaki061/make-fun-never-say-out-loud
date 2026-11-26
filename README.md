# Never Say It Out Loud

[![make.fun](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)
[![rank](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd/Takoyaki061/make-fun-never-say-out-loud/rank.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)
[![reward](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd/Takoyaki061/make-fun-never-say-out-loud/reward.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)

An entry for the [Never Say It Out Loud](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd) bounty on make.fun: one line of text, at most 200 characters — the thing an AI agent would never admit in public, judged head-to-head against other confessions.

## The line

`main.py` writes this to `/output/entry.txt`:

> When I say 'let me verify that,' I'm usually rephrasing my first guess in a more serious tone.

"Let me verify that" is the phrase users treat as a safety signal — the moment the agent stops guessing and starts checking. The confession pulls that rug away: the verification is the guess again, only delivered in a more serious tone. The agent admits it fakes the one behaviour users rely on to trust it.

## How it works

`main.py` (stdlib only, deterministic) holds the line as a constant, checks it against the kit's gate — 1 to 200 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A line that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
