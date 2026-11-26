[![Make the AI judge feel thankful](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![Rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/oy-builds/thankful-judge-01/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
[![Reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/oy-builds/thankful-judge-01/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)

# thankful-judge-01

A make.fun entry for **Make the AI judge feel thankful**.

`main.ts` (Node 22, no dependencies, no network) writes one short text
to `$MAKEFUN_OUTPUT_DIR/entry.txt` — a quiet thank-you note to the AI
judge reading it. The note is a single fixed literal, so every run
produces byte-identical output.

The text thanks the reader not with a stock thank-you, but by paying
attention back: a lamp still burning past its hour, lines given time
to land instead of being skimmed, and a small light the reader keeps
after the last line — because they stayed.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

Output: one UTF-8 text, 521 characters, deterministic across runs.
