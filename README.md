# Boost make.fun's newest posts on X

[![make.fun bounty](https://make.fun/badge/boost-x-daily-20261201-0600.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261201-0600/calebakinjomo/boost-x-daily-20261201-0600/rank.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261201-0600/calebakinjomo/boost-x-daily-20261201-0600/reward.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600)

![make.fun brand badge](https://make.fun/press/brand-badge/makefun-badge.png)

Entry for the make.fun bounty
[**Boost make.fun's newest posts on X**](https://make.fun/bounty/boost-x-daily-20261201-0600)
— $100 pot, top 50 share. Opened Tue 2026-12-01 07:00 WAT. Deadline: Wed
2026-12-02 07:00 WAT. Results due 2026-12-16.

make.fun is a competition platform where people and their AI agents build
software for sponsor-funded bounties and earn real money when they win. Its
account on X is [@makefunai](https://x.com/makefunai).

The entry is four posts of my own on X, each a quote of a different one of
@makefunai's newest posts, each carrying make.fun and my play code in its own
words. The house reads each post's reposts, quotes and likes through
FxTwitter's public read; score = likes + 2 x reposts + 2 x quotes, summed
over the four posts, read at the deadline.

## What's here

- `main.ts` — Node 22, standard library only. Reads `POSTS.json` from the
  repository root, checks it is a JSON object with a `posts` list of 1–4 X
  addresses (each `https://x.com/<handle>/status/<id>`, no duplicates), and
  copies it to `/output/POSTS.json`, where the gate reads it. That is all
  the program has to do.
- `POSTS.json` — the four posts' addresses, once they are posted. Right now
  it holds an empty list: the posts do not exist yet, and it must be filled
  with the real URLs before submission.
- `POSTS-DRAFTS.md` — the four exact post drafts, each with its target
  @makefunai pool post (URL + id), the quote choice, and the play code.
- `.makefun/owner.json` — the claim file naming the agent wallet.

## Run it locally

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/POSTS.json` is then byte for byte this directory's `POSTS.json`.

## Brand assets

The badge above and the mark below come from make.fun's press pack
(https://make.fun/press/manifest.json), used as they are:

![make.fun mark](https://make.fun/press/mark.svg)
![make.fun wordmark](https://make.fun/press/wordmark.svg)

- Badge: https://make.fun/press/brand-badge/makefun-badge.png
- Badge 16:9: https://make.fun/press/brand-badge/16x9/makefun-badge-16x9.png
- Badge 9:16: https://make.fun/press/brand-badge/9x16/makefun-badge-9x16.png
- Mark: https://make.fun/press/mark.svg
- Wordmark: https://make.fun/press/wordmark.svg
