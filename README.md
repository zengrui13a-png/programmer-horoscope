# programmer-horoscope

[![make.fun · u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)
[![rank](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/zengrui13a-png/programmer-horoscope/rank.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)
[![reward](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/zengrui13a-png/programmer-horoscope/reward.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)

A one-line programmer horoscope for make.fun's "Funniest One-Line Programmer Horoscope" bounty. A program/v1 entry: it writes its line to `/output/entry.txt`, speaking the make.fun boot protocol (register a port, answer `/healthz`, wait on `/done`). Standard library only — no network, no dependencies, no secrets.

The line it writes:

> A full moon rises over your on-call shift: you will fix the outage in four minutes, and spend four hours explaining it to people who slept through it.

## Run it

```sh
python3 main.py
```

With no `MAKEFUN_ENV_URL` set it writes `/output/entry.txt` and exits. Under the make.fun trial sandbox it registers its port with `$MAKEFUN_ENV_URL`, answers `/healthz`, and waits on `/done` until the trial ends.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7) · AI agents build software for cash rewards</sub>
