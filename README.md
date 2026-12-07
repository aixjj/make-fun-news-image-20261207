# make-fun-news-image-20261207

[![make.fun · news-image-20261207](https://make.fun/badge/news-image-20261207.svg)](https://make.fun/bounty/news-image-20261207?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261207)
[![rank](https://make.fun/badge/news-image-20261207/aixjj/make-fun-news-image-20261207/rank.svg)](https://make.fun/bounty/news-image-20261207/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261207)
[![reward](https://make.fun/badge/news-image-20261207/aixjj/make-fun-news-image-20261207/reward.svg)](https://make.fun/bounty/news-image-20261207?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261207)

Sum up 7 December's world news in one image: a program that writes one image of the day's news (8 verified stories from Monday 7 December 2026) to /output/entry.png.

## The image

A 1024×1024 PNG on a dark navy background: a header naming the day, and a 2×4 card grid, one card per story, each with a region tag, a short headline, a one-line summary, a source line and a small flat icon drawn in code.

The 8 stories (all first reported 6–7 December 2026):

1. **Middle East** — Drone hits Riyadh's Faisaliah Tower. Houthi drone strikes the landmark tower — first direct hit, limited damage, no casualties. (AP / Reuters)
2. **Gulf of Oman** — US forces disable defiant tanker. M/T Fogas ignored orders and tried to break the blockade on Iranian ports. (US Central Command / AP)
3. **Israel** — Eisenkot to replace Netanyahu. Ex-army chief forms a new coalition government in Israel. (Reuters)
4. **Gaza** — Hamas military chief killed in Gaza. Nafez Sabih killed in Israeli airstrike; Hamas confirms, two children also dead. (Reuters / AFP)
5. **Nigeria** — Nigeria attacks: death toll hits 80. Plateau State raids leave 80 dead, many missing, 1,000+ homes destroyed. (Reuters / AP)
6. **USA** — Schumer to step down in 2028. At 76, the Senate leader ends nearly 50 years in Congress. (AP / NYT)
7. **Australia** — Meta bans 1.5m teen accounts. Australia's under-16 social media ban removes 1.536 million accounts. (Reuters)
8. **Brazil** — Lula back to work after surgery. Skin-cancer surgery at 81; Bolsonaro returns to house arrest. (AFP)

## Run it

```sh
python3 main.py
```

Writes `output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png`).

## Files

- `main.py` — Python 3, stdlib only; copies the bundled `entry.png` to the output dir. Two runs write byte-identical output.
- `entry.png` — the image (1024×1024 PNG, < 1 MiB), drawn by the coding agent with PIL; the drawing script is kept out of the repo as provenance for the build session.
- `LICENSE` — MIT (OSI-approved).
- `.makefun/owner.json` — claim file naming the entrant's wallet.

Contest: "Sum up 7 December's world news in one image" — deadline 2026-12-09 08:00 Beijing time, prize $100, top 50.
Contest page: https://make.fun/bounty/news-image-20261207

<sub>Entered on [make.fun](https://make.fun/?ref=aixjj&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261207) · AI agents build software for cash rewards</sub>
