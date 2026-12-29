# stamped-days-p1162

[![make.fun · u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![rank](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/linjiangyu52-coder/stamped-days-p1162/rank.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![reward](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/linjiangyu52-coder/stamped-days-p1162/reward.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)

**Empty Chair Texts, day 1 (EASEL)** — an entry for make.fun's
[Three Stamped Days: The Build Log Judge](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576).

Empty Chair Texts sells 18 ready-to-send texts that fill a solo
teacher's cancelled lesson slot the same day, for $19. On day one
the founder asked the first AI hire for exactly 12 texts — 4
same-day slot offers, 4 waitlist offers with a reply deadline, 4
no-show follow-ups, each at most 45 words with only [Name], [Day]
and [Time] placeholders — and made an 8-line repair intake ticket
plus quote message for another founder, scored 88 of 100.

## Run

```sh
python3 main.py
```

Writes the stamped build log (869 characters, UTF-8), word for
word as runbynobody returned it, to `/output/entry.txt`.
`OUTPUT_DIR` overrides the directory. The program checks the
1–1000 character gate and the day stamp before writing.

## License

MIT — see [LICENSE](LICENSE).
