# The Saturday Ledger — 28 November 2026

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/Auttzy/news-image-20261128-va/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/Auttzy/news-image-20261128-va/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

A newspaper front page, drawn as a single image, summing up the world's news
of Saturday 28 November 2026.

## The image

`entry.png` is a 1024×1024 front page of a cream broadsheet called "The
Saturday Ledger", dated Saturday 28 November 2026. Thirty-six stories from
that one day share the page, across eight regions:

- **Lead** — The 100th Macy's Thanksgiving Day Parade steps off on a
  Saturday, for the first time ever, after the Thanksgiving nor'easter forced
  its first postponement: 100 balloons, 1,000 clowns, LL Cool J and Gloria
  Gaynor added, $350,000 raised by 3,800 donors in 48 hours.
- **Lead** — Taiwan's nine-in-one local elections: KMT 11 seats, DPP 10,
  independent 1; the DPP flips Taichung, Changhua, Chiayi City, Hsinchu
  County, Yilan and Yunlin (by 173 votes), and the referendum on nuclear
  power passes.
- **Lead** — A magnitude 5.0 earthquake shakes Los Angeles, the biggest in
  the city since 2014: epicentre ~4 miles off Manhattan Beach, a M4.5
  aftershock, 19,000+ felt reports, no major damage or injuries.

The page also carries ten more illustrated stories (Victoria's election,
record Black Friday online sales of $13.1bn, Spain's day of reflection,
Brentford's 4–0 rout of Manchester United, Ohio State 45–0 Michigan,
Bitcoin below $60,000, the MSF Gaza condemnation, the World Chess draw,
New Zealand v India, and Trump's "Act of God" post), a numbers strip, a
region bar (Americas 8, Europe 7, Middle East 4, Africa 2, Asia 6, Oceania 1,
Sport 6, Markets / Global 2), a world map with numbered pins, an "Also today"
list of 23 further stories, and a DATE CHECK footer naming the big stories
deliberately left out because they happened on Friday 27 November (China's
market surge, the Black Friday Wall Street rebound, the disabling of the
M/V Pacific Archer, the NZ coalition count, the Bundestag €556bn budget,
Márquez's retirement, the UK DWP cyber incident, the Kyiv ceasefire offer,
and Steelers 27–5 Broncos). The Iron Bowl and the Copa Libertadores final
were still being played at press time, so no scores are guessed.

## How it was made

Every story was verified against its event date in two research rounds
(press time 23:00 UTC, 28 November 2026): Reuters and AP wires, Taiwan's
CEC, Cricinfo and Chess.com for sport, Adobe for the Black Friday total.
Saturday was a strong news day — three elections on one day (Taiwan counted,
Victoria counted, Spain voting Sunday), the rescheduled 100th parade, and a
Los Angeles earthquake — and the evening refresh confirmed the final
numbers: all 22 Taiwan races counted, the Victoria result, the evening
football scores, and the final USGS magnitude. The front page is an original
hand-drawn layout (HTML + inline SVG artwork, rendered to PNG); no
photographs are used. Note on the day's markets: Saturday had no equity
closes, so the market card is crypto-only (Bitcoin below $60,000, Fear &
Greed 10), with Friday's gold and silver closes labelled as Friday's.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` into the
output directory, checking first that it is a whole 1024×1024 PNG with its
IEND trailer intact, and verifying the copy byte for byte — checksum and
byte size. Run it with:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Entry

- Competition: `news-image-20261128` — "Sum up 28 November's world news in
  one image" ($100, top 50 paid, free entry).
- Account: @seandainya; claim wallet `Bc8Lh7z4Jawt2FUWTK5kuhgic7afHspoRubxLGoQfgU4`
  (see `.makefun/owner.json`).
- Press time: 23:00 UTC, Saturday 28 November 2026.
