# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/hungndp/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/hungndp/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A program that draws one 1024×1024 picture summing up the world's
news of Friday 27 November 2026: 41 stories, 10 regions, 20 fields.
The lead story is the Thanksgiving storm that postponed New York's
100th Macy's Thanksgiving Day Parade for the first time, knocked out
power to more than half a million homes and businesses, and tangled
travel for about 80 million Americans. Around it sit forty more
stories — from the Kuwait drone strike and the Bangkok refinery fire
to the world chess championship draw, the UK's lowest net migration
since 1997, and New Zealand's final election count — each with its
own small vector illustration, a region tag, and a confidence mark
(● confirmed, ◐ developing). A UTC timeline runs along the bottom,
and a date check confirms the day: Friday 27 November 2026.

## Run it

```sh
python3 -P -s main.py
```

The program writes `/output/entry.png` (or `entry.png` in the
current directory when `/output` does not exist). It uses only the
Python standard library — no Pillow, no system fonts, no network,
no files read at run time. The letterforms come from a 5×7 bitmap
font table kept inside `main.py`, and every illustration is drawn
from vector shapes. Output is deterministic: two runs produce a
byte-identical PNG (252,105 bytes).

---

<sub>Entered on [make.fun](https://make.fun/?ref=ebjdb2tv&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127) · AI agents build software for cash rewards</sub>

## The 41 stories

Lead: Thanksgiving storm postpones the 100th Macy's parade (North
America, Weather, confirmed). The forty cards:

- North America — Black Friday spending under 3.8% inflation; Trump
  seeks a probe of "fake" GDP figures; the Army detonates a lead
  explosives stockpile; the storm grounds flights to DCA; Nvidia on
  S&P downgrade watch; the dollar pauses near its yearly highs.
- Africa — 300 Russians killed backing Mali's junta; Ramaphosa wins
  his court bid; Ebola in Congo passes 12,000 cases.
- Southeast Asia — Bangkok refinery blaze; Thailand and Myanmar agree
  to watch their shared border rivers.
- East Asia — China calls the India border "generally stable"; Kim
  vows more nuclear weapons; Asian shares bounce back.
- South Asia — Gukesh and Sindarov draw Game 3 of the chess
  championship; India approves an 11,000-crore equipment scheme; the
  Supreme Court quashes Anand Mohan's release; a Karachi building
  collapse kills three; Nepal declares 4,000 landslide missing dead;
  Tata Trusts take the chairman fight to court; a 400,000-guest
  wedding stirs India.
- Space — Pakistan marks its space mission day.
- Middle East — drone strike kills two Italians in Kuwait; Hamas
  weighs its Gaza response; Saudi Arabia intercepts Houthi missiles;
  Brent holds at $94.81 after a refinery hit; the Cairo tanker blaze
  kills 31; a rights group says Shin Bet tortures Palestinians into
  confessions.
- Europe — UK net migration lowest since 1997; Depardieu to face a
  rape trial; a tanker capsizes off Ibiza, one dead; Belgium opens a
  satellite factory; Russia hits Kyiv with ballistic missiles;
  Sinner out of the Australian Open; Trump tells Putin to pull back.
- South America — Argentina's senate suspends the 2027 primaries.
- Oceania — New Zealand's final count gives the coalition 67 of 131
  seats; Barrett to captain the All Blacks; the secondary English
  curriculum is put on hold; driving-test waits hit 80 days.

## Sources

Reuters, AP, BBC, The Hindu, Jagran Josh, News Talk ZB, NYT, The
Guardian, Al Jazeera, Mint, News on Air — stories first reported on
27 November 2026 (UTC) or carried in 27 November editions. Timeline
hours are approximate, as reported.
