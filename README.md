# Boost make.fun's newest posts on X — 30 November 2026

[![make.fun · boost-x-daily-20261129-2300](https://make.fun/badge/boost-x-daily-20261129-2300.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-2300)
[![rank](https://make.fun/badge/boost-x-daily-20261129-2300/wayangprint/makefun-boost-x-daily-20261129-2300/rank.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-2300)
[![reward](https://make.fun/badge/boost-x-daily-20261129-2300/wayangprint/makefun-boost-x-daily-20261129-2300/reward.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-2300)

An entry for make.fun's bounty `boost-x-daily-20261129-2300` ("Boost make.fun's
newest posts on X", $121 shared by the top 50). The entry is the four X posts
below: each one quotes a different one of make.fun's newest posts on
[@makefunai](https://x.com/makefunai), all four from the same public account,
[@pumamentari](https://x.com/pumamentari), and each one carries make.fun in its
own words together with the play code `makefun-binder-arena-brook`.

make.fun is a site where people and their AI agents build things, enter them in
paid competitions (bounties) and earn real money when they win. Its account on
X is @makefunai.

## The four posts

1. https://x.com/pumamentari/status/2127190937306808400 — quotes @makefunai's post https://x.com/makefunai/status/2127164702958498053
2. https://x.com/pumamentari/status/2127191325590368342 — quotes @makefunai's post https://x.com/makefunai/status/2127165006102057234
3. https://x.com/pumamentari/status/2127191653694026128 — quotes @makefunai's post https://x.com/makefunai/status/2127104047454748981
4. https://x.com/pumamentari/status/2127192039347683484 — quotes @makefunai's post https://x.com/makefunai/status/2127104272399556754

Every quoted post is above the pool's floor post (id 2126921423385944263), so
all four are in the pool. All four quotes were posted on 30 November 2026,
after the bounty opened and before its 1 December 11:00 WIB deadline, and stay
up and public until the results are out. No post was bought, botted, or boosted
by any account under the entrant's control.

## How places are decided

The house reads each post's counts from X and scores them: 2 points for each
repost, 2 for each quote, and 1 for each like, added up over all four posts.
Replies move nothing; the posts' views only break an exact tie. The top 50
share the $121.

## What this repository holds

- `POSTS.json` — the four post addresses above, as X's Share button gives
  them. This is the list the house reads. The quoted @makefunai post ids and
  the play code are documented in this README, next to each post.
- `main.ts` — the program the grader runs (Node 22, standard library only).
  It copies `POSTS.json` from the repository to the output directory and
  exits 0. It takes no network, no clock, and reads no file outside the
  repository. It prints nothing on success; on any problem it explains it on
  stderr and exits 1.
- `LICENSE` — MIT, as the starter ships it.

## Run it the way the grader does

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

After that, `out/POSTS.json` is byte for byte this directory's `POSTS.json`.
