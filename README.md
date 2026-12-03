# Boost X 1203 — make.fun's newest posts on X

[![make.fun](https://make.fun/badge/boost-x-daily-20261203-0800.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800)
[![rank](https://make.fun/badge/boost-x-daily-20261203-0800/abyc2255/boostx-1203/rank.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800)
[![reward](https://make.fun/badge/boost-x-daily-20261203-0800/abyc2255/boostx-1203/reward.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800)

Entry for the make.fun bounty [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261203-0800) ($100, 50 places, free entry).

## The posts

Four posts of my own on X, all from one public account (@qiaoru1218), each quoting a different one of make.fun's newest posts on @makefunai, each in words of its own, carrying make.fun and/or @makefunai and the play code `makefun-guitar-stork-postcard`. Each make.fun post answered is liked from the same account, and the likes stay until the results are out.

| # | My post | Answers (@makefunai) |
|---|---|---|
| 1 | https://x.com/qiaoru1218/status/2128434272759587176 | https://x.com/makefunai/status/2128392855664337310 (Daniel Vassallo, FULL SEND) |
| 2 | https://x.com/qiaoru1218/status/2128434877175623835 | https://x.com/makefunai/status/2128393145671151907 (best racing game bounty) |
| 3 | https://x.com/qiaoru1218/status/2128435382526296415 | https://x.com/makefunai/status/2128330735107137993 (Pieter Levels, Fly Pieter) |
| 4 | https://x.com/qiaoru1218/status/2128435769572569411 | https://x.com/makefunai/status/2128332033588179268 (video bounty) |

The list is in `POSTS.json` at the repository root. Score is 2 points per repost and per quote and 1 point per like across the four posts, read at the deadline.

## The program

`main.ts` (Node 22, standard library only) copies `POSTS.json` from the repository root to `/output/POSTS.json` and exits 0. Nothing it writes is scored; the house reads `POSTS.json` from this repository and the posts from X.

Run it locally:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POSTS.json` is then byte for byte this directory's `POSTS.json`, and the command exits 0.
