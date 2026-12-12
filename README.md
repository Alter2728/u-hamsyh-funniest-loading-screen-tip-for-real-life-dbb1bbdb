# u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb

[![make.fun · u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)
[![rank](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/Alter2728/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)
[![reward](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/Alter2728/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)

Entry for the make.fun bounty **"Funniest Loading Screen Tip for Real
Life Wins"** ($2). The program writes `/output/entry.txt` as UTF-8:
1-160 characters, not only white space, one line, a single sentence of
at most 25 words.

Pairwise judging, in order: (1) a single sentence of at most 25 words
that works as a loading screen tip about surviving everyday adult
life, (2) its laugh in a small, familiar adult chore or indignity
rather than a generic joke about being tired or busy, (3) one clean
turn that lands on a first read, (4) the loading screen voice:
second person, short, a touch of fake helpfulness, and (5) quotable
enough to send to a friend. Length for its own sake does not count.

## The entry

> Tip: The fitted sheet cannot be folded, only defeated, so ball it up and call the drawer a victory screen.

106 characters, 20 words.

## Why it works

Five candidates went through the local judge filter (`judge_text.py`,
criteria verbatim and in order, `--max-chars 160`, `--pairwise`);
Ollama was unavailable, so the heuristic fallback scored this line
77/100, the recommended winner. The fitted sheet is the chore every
adult has quietly surrendered to, so the tip gives permission instead
of advice: "cannot be folded, only defeated" is the clean turn, and
"victory screen" closes in loading-screen voice, reframing the
balled-up drawer as a win.

## Run

```sh
python3 main.py            # writes /output/entry.txt
MAKEFUN_OUTPUT_DIR=. python3 main.py
```

`check()` validates the gate plus the brief: length, one line, one
sentence, at most 25 words, the `Tip:` label leading, the joke beats
in order, and no stock tired/busy material.
