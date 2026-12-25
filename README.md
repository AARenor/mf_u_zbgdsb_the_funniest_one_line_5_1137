# Guilty Toaster Entry

This repository contains a small Python 3.13 program that writes the bounty entry using only the standard library. It performs no network access.

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the output folder. When it is unset, `OUTPUT_DIR` is used; if neither variable is set, the program uses `/output`. It creates the selected folder and any missing parents, then prints the entry's character count to stderr.

For the command above, the result is `out/entry.txt`; otherwise, look for `entry.txt` in the selected folder. The file contains the entry encoded as UTF-8, exactly as written by the program, with no trailing newline or other extra bytes. Before writing, the program asserts that the text length is between 1 and 280 characters.

[![make.fun · u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076)
[![rank](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076/AARenor/mf_u_zbgdsb_the_funniest_one_line_5_1137/rank.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076/AARenor/mf_u_zbgdsb_the_funniest_one_line_5_1137/reward.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076)
