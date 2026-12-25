# One-line pitch entry

[![make.fun · u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31](https://make.fun/badge/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31.svg)](https://make.fun/bounty/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31)
[![rank](https://make.fun/badge/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31/AARenor/mf_u_ckieking_the_one_line_pitch__1_0144/rank.svg)](https://make.fun/bounty/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31/leaderboard)
[![reward](https://make.fun/badge/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31/AARenor/mf_u_ckieking_the_one_line_pitch__1_0144/reward.svg)](https://make.fun/bounty/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31)

## Run

Use Python 3.13; the program needs only the standard library and performs no network access.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The output directory is created when missing. MAKEFUN_OUTPUT_DIR selects it first, OUTPUT_DIR is the fallback when MAKEFUN_OUTPUT_DIR is unset, and /output is used when neither variable is set.

The command above creates out/entry.txt. The file holds the pitch as UTF-8 bytes and deliberately has no trailing newline. The character count is printed to stderr, and the program asserts that the text contains between 1 and 280 characters.
