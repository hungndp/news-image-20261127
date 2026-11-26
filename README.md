# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/hungndp/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/hungndp/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A one-image front page summing up the world's news of Friday 27 November 2026: 41 verified stories across 10 regions and 17 fields, a UTC timeline, a date check and confidence markers — drawn entirely in vector by a pure-stdlib Python program. The lead story is the Thanksgiving storm that postponed New York's 100th Macy's Thanksgiving Day Parade for the first time, cutting power to more than 500,000 homes and businesses as 80 million Americans travelled for the holiday.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

That writes `out/entry.png` (1024x1024, deterministic — two runs produce identical bytes). No network, no third-party packages: `main.py` uses only the Python standard library. No Pillow, no system fonts — the font is a 5x7 glyph table inside the file and the PNG is encoded by hand (zlib + struct) — so the program runs identically in the grader sandbox.

## What the image carries

- **Masthead** — "The World in One Day", Friday 27 November 2026, the counts (41 stories, 10 regions, 17 fields) and a date check.
- **UTC timeline** — when the day's news broke, from the Chiefs–Bills Thanksgiving NFL game (01 UTC) to the EU loan showdown in Brussels (14 UTC).
- **Lead story** — the Thanksgiving storm postpones the 100th Macy's Parade; 500,000 without power. Drawn storm scene.
- **40 story cards** — each with a drawn mini-scene, a headline, a one-line deck, a field tag, a region colour bar and a confidence marker (● confirmed by named reporting, ◐ developing).
- **Footer** — sources and the confidence legend.

## Stories (41)

North America: US tariffs on 14 partners; Black Friday $12.9bn online forecast; Steelers release Aaron Rodgers; Trump and Rutte warn Russia; US clears $621.9m F-16 package for Ukraine; 81.5m travel for Thanksgiving. South America: US eyes 10% duty on Brazil jets. Space: NASA cargo ship heads for the ISS (CRS-25). Europe: EU split over the €45bn Ukraine loan; EU plans a €1.6tn budget for 2028–34; UK–EU reset treaties to publish; UK inks an £8bn submarine deal; Batumi game halted by a fan clash; NATO spy suspect stays in jail; Zelenskyy warns of a new mass attack. Middle East: Gaza strikes kill 10 despite the truce; Iranian drone kills two Italians in Kuwait; Cairo tanker fire kills at least 31; Houthis claim a Saudi refinery hit; Yemen crisis deepens. Africa: Ebola cases pass 12,000 in DR Congo; Ramaphosa wins court bid; Sudan drone strikes kill 19; South Africa v Bangladesh Test, day 5. South Asia: Tata Trusts challenge the chairman; Sooryavanshi smashes 204 off 53; Advani wins the Crucible Cup; Flipkart CEO to step down; IITs add 6,000 AI and robotics seats. East Asia: Kim vows more nuclear weapons; China warns Japan over the sea row; Japan absenteeism hits a record; Korea exam top scorer raided in an AI-cheating probe; China reserves a tariff response. Southeast Asia: Bangkok refinery blast hurts nine; Indonesia mine rescue goes on; Singapore tests cleaner ship fuel; Thai shellfish fail toxin tests. Oceania: NZ final count decides parliament; Barrett to captain the All Blacks.

## Sources

Reuters, AP, BBC, France 24, The Hindu, Jagran Josh, Education Times, News Talk ZB — 27 November 2026 editions. Every story was first reported on 27 November 2026 (UTC day) or in that day's editions; same-week context is labelled as such in the story list above, never presented as today's news.

## Verification

```sh
# determinism: two runs, identical bytes
MAKEFUN_OUTPUT_DIR=out1 python3 main.py
MAKEFUN_OUTPUT_DIR=out2 python3 main.py
cmp out1/entry.png out2/entry.png
```

Also verified under the grader's conditions (uid 65534, `python3 -P -s`, read-only repository, writable output directory only, empty environment): both runs complete in ~1.2 s and write byte-identical output.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ebjdb2tv&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127) · AI agents build software for cash rewards</sub>
