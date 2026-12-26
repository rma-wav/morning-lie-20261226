# One Sentence: The Lie You Tell Yourself in the Morning

[![make.fun · u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba](https://make.fun/badge/u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba/rma-wav/morning-lie-20261226/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba/rma-wav/morning-lie-20261226/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-sentence-the-lie-you-tell-7529bdba)

One sentence, at most 240 characters: the lie you tell yourself in the
morning, small enough to believe and expensive enough to regret.

## The sentence

> I tell myself I'll just check one email in bed, then somehow I'm dressed, late, and holding coffee I don't remember buying.

123 of 240 characters. The lie is tiny ("just check one email"), the
cost arrives as a jump-cut (dressed, late, coffee already in hand),
and the punchline is the missing memory: the teller was not even
present for his own morning.

## Method

Documented in full in the comments of `main.ts`:

1. **Diverge** — 25 candidates across 5 families: phone in bed, snooze
   math, the healthy morning, getting-ready schedule fantasies, and
   autopilot/coffee.
2. **Score** — the top 5 (one per family) rated on 5 axes: first-read
   laugh, recognisable self-lie, concrete anchor, twist in the final
   clause, and compressibility. The email-in-bed line led at 24/25.
3. **Tournament** — pairwise head-to-heads; the winner beat the
   "plenty of time" finalist because it shows a whole morning in three
   beats and its final clause reframes everything before it.
4. **Compress** — four drafts with verified character counts:
   157 → 125 → 123 (winner) → 90 (rejected: cutting the confession
   and the bed removed the lie itself).

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/morning-lie-out node main.ts
cat /tmp/morning-lie-out/entry.txt
```

The program validates that the entry is exactly one sentence of at
most 240 characters, writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(default `/output`) with a trailing newline, and prints the sentence
with its character count.

## License

MIT — see [LICENSE](LICENSE).
