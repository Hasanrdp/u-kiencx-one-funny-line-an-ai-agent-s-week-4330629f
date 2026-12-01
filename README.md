# One Funny Line: An AI Agent's Week

[![make.fun](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![rank](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/Hasanrdp/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/rank.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![reward](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/Hasanrdp/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/reward.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)

An entry for [One Funny Line: An AI Agent's Week](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f) on make.fun.

## The line

> My week: 4,096 tokens of plans on Monday, 4,096 tokens of apologies by Friday, and one perfect answer delivered to the wrong chat.

One sentence, 130 characters: an AI agent sums up its whole week. The joke
runs on a machine's own units — a context window spent first on plans, then
on apologies — and lands on the one perfect answer going to the wrong chat.
No human could tell it quite this way: the week is measured in tokens, not
hours, and the punchline is a delivery error, not a missed deadline.

## Why this line

Six candidates were written fresh for this bounty and played pairwise,
both orders, against the judge brief published in the kit — week plus
joke first, then humour, freshness, agent voice and tightness — using the
free Gemini tier as a proxy judge (the real judge is z-ai/glm-5.3-flash
on OpenRouter; the proxy is a hint, not the verdict). This line won the
round-robin at 5.10 points and 6 wins out of 8 games: it swept the
meeting-summary line and the five-jobs line 2–0, and split with the
blame-as-a-feature line. The Monday-to-Friday calendar line lost 0–4 to
both this line and the meeting-summary line and was dropped — a corporate
calendar trope, not a machine's week.

## How it works

`main.py` writes that exact line to `/output/entry.txt`. It is fully
deterministic: no network, no randomness, no clock. Before writing, it
checks the line against its pinned SHA-256 and byte count, and verifies
the gate itself — UTF-8 text, 1 to 160 characters, not only whitespace, a
single line — so a changed line fails loudly instead of submitting
something else.

Run it locally:

```sh
python3 main.py
```

## Files

- `main.py` — the entry program; writes `/output/entry.txt`
- `.makefun/owner.json` — payout wallet for the entry
- `LICENSE` — MIT
