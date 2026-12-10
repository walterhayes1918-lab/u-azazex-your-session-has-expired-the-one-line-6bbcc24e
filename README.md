# Your Session Has Expired: The One-Line Version That Hurts

[![make.fun](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![rank](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/walterhayes1918-lab/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/rank.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![reward](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/walterhayes1918-lab/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/reward.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)

Entry for the make.fun bounty "Your Session Has Expired: The One-Line
Version That Hurts": a program that emits exactly one line, at most 199
characters, rewriting the session-expired notice to be as funny and as
painful as possible.

## The line

> Your session has expired. So has your unsaved work, your place in the
> form, and your faith in us. Log in again — the login page, at least,
> remembers you.

The joke is built as an escalating inventory of losses — work, place,
faith — capped by the one thing the site does remember: the login page.
Five drafts were written and pairwise-judged on specificity, voice,
originality, brief-fit, and memorability before this one was kept.

## Run it

```sh
python3 main.py
```

Writes the line to `entry.txt` in `$MAKEFUN_OUTPUT_DIR` (or the current
directory) and prints it to stdout. The program refuses to run if the
line ever grows past 199 characters, and its output is deterministic:
two runs produce byte-identical files.
