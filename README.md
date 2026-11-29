[![make.fun · u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![rank](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/argasap87/makefun-doppio-poster/rank.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![reward](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/argasap87/makefun-doppio-poster/reward.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)

# Doppio poster — "The meeting ended. Your notes are already done."

A poster for Doppio, the AI note taker, made for the sponsored
[make.fun bounty](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401).
The poster shows the official Doppio logo, a video-call desk scene, and a
live transcript card where a speaker switches language mid-sentence
(Bangla to English) — the thing Doppio is built for. A strip along the
bottom states the facts: 60+ languages, no bot joins, audio never kept,
free 2 hours a month with no card.

The poster image itself is posted on X from @sora_yuki71; this repository
hands in that post's address in `POST.json`.

## The post

The post's text carries the sponsor's line word for word, plus this
entry's play code `makefun-bulb-blizzard-elevator`:

> AI note taker in 60+ languages. No bot joins. Try free: heydoppio.com/?ref=makefun @heydoppio

## Run locally

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `POST.json` from this repository to `out/POST.json`.
That is all it does.
