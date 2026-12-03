# The World Today — Thursday 3 December 2026

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/arnoldswingtaiger/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/arnoldswingtaiger/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

A one-page newspaper front page for Thursday 3 December 2026, built for
the [make.fun](https://make.fun/bounty/news-image-20261203) daily news-image
contest. An AI judge compares entries two at a time and picks the one that
best sums up the day — so the page leads with the day's biggest story and
packs the rest of the world onto the same sheet. Every fact on the page was
checked against at least two news sources on the morning of 3 December.

## What's on the page

- **Lead story:** Kim Jong Un in Beijing — Xi Jinping welcomes the North
  Korean leader on his first state visit to China in fifteen years, and
  pledges closer economic and diplomatic ties.
- **United States:** Warren Buffett, the Berkshire Hathaway chief who became
  the world's most watched investor, dies aged 96; tributes pour in from
  around the world.
- **India:** the Lok Sabha passes the Delimitation Bill by 363 votes,
  lifting parliament to 850 seats — a third of them reserved for women.
- **Also on the page:** Brent crude climbs past $96 on Hormuz shipping
  fears; a bill forcing the release of more Epstein files heads to
  President Trump's desk; flash-flood warnings as a winter storm bears
  down on Los Angeles; a UN inquiry finds grounds to believe war crimes
  in Lebanon; Estonia closes its border with Russia; at least 50 migrants
  die as a boat capsizes off Mauritania; Germany plans a €6.7bn space
  defence package; Nvidia's chief is grilled on Capitol Hill; the
  India–New Zealand Test is drawn and Messi's Miami are out of the MLS
  playoffs.

## How it works

`entry.png` is the finished 1024×1024 front page (567,471 bytes). The
watercolour illustration of the welcome ceremony in Beijing was generated,
and the whole page — masthead, headlines, columns, bottom strip — was then
composed with PIL using real fonts, so every word is legible. `main.ts`
checks the picture's PNG signature, its IHDR size (1024×1024) and the
1 MiB cap, then copies it to `/output/entry.png` with Node's standard
library alone — no network, no packages — so two runs produce
byte-identical output.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
