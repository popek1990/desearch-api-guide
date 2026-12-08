# Desearch vs Grok (xAI `x_search`) for X research

A paid side-by-side test of two ways to pull recent X (Twitter) posts about crypto projects into an LLM report:
**Grok** (xAI Responses API, model `grok-4.3` with the `x_search` tool, which searches X and curates the results
with an LLM) and **Desearch** (`GET /twitter`, raw posts with X operators).

As of: 2026-12-08 (one run, ~23:12 UTC). Endpoints and prices: [API.md](API.md). Query pitfalls: [X-SEARCH.md](X-SEARCH.md).

## Setup

- **What was compared:** the X step of our Telegram group analysis tool. For each group it sends one sub-query per
  trusted account, one per ticker and one for the project name, then feeds the posts into the report prompt.
- **Sample:** 4 crypto projects (Bittensor, Neptune Privacy, Quantus, Re), 13 sub-queries, the same 24-hour window
  for both services.
- **Grok:** our production prompt (asks for curated `top_posts` with a credibility label, verbatim text and a real
  post URL). Cost from `usage.cost_in_usd_ticks`.
- **Desearch:** `GET /twitter`, `count=20`, `start_date`/`end_date` as ISO date-times, `sort=Latest` for accounts and
  `Top` for names and tickers. Cost from the `X-Desearch-Cost-Usd` header.
- **Link check:** every URL from Grok was checked with the free FxTwitter API: does the post exist, does the author
  match, is the date inside the window.

## Cost and speed

| | Grok (xAI `x_search`) | Desearch `GET /twitter` |
|---|---|---|
| 13 sub-queries | **1.57 USD** | **0.022 USD** (~70× cheaper) |
| One sub-query | 0.07–0.23 USD (model tokens + search) | 0.0015 USD (10-post minimum), 0.003 USD for 20 posts |
| One project scan | 0.24–0.62 USD | 0.003–0.010 USD |
| Latency per sub-query | 13–47 s | usually 1–2 s (one call 17 s) |

At 4 scans a day of one project like Bittensor (6 sub-queries) that is ~75 USD a month with Grok and ~1.20 USD with
Desearch.

## Quality

| | Grok | Desearch (tuned queries, see below) |
|---|---|---|
| Posts returned | 20 with a link (+3 without) | 67 |
| Posts outside the 24 h window | 3 of 23 | 0 (the API applies the dates) |
| Posts without a link | 3 (all posts of one official account) | 0 |
| Invented links | 0 of 20 | n/a (raw X data) |
| Grok's good in-window posts also found by Desearch | – | 10 of 20 (50 %) |
| Likes, followers, exact timestamp per post | no (free-text "metrics") | yes |
| Credibility label / spam filtering | yes (HIGH_SIGNAL, VALID_HYPE, …) | no: raw posts, your LLM has to judge them |

**Where Grok is better:** it searches by meaning. It found the project's real official account although our config
had a wrong handle, picked up a partner's listing announcement and ecosystem recap accounts, and dropped spam.

**Where Desearch is better:** price, speed, complete metadata on every post and a strict time window. Posts of the
accounts you name come back complete. For one official account Grok returned 3 posts without links, while Desearch
returned 5 with links.

**Where Desearch needs help:** it matches literally and returns everything, noise included.

- `"Quantus quantusnetwork"` (a multi-word name built from a group title) returned **0** posts. `(Quantus OR
  @quantusnetwork)` returned 19.
- `from:<account>` without `-filter:replies` returned mostly replies (15 of 20 for one account, plus 4 self-retweets). With the filter
  and self-retweets dropped it returned 4, all real posts.
- Bots (calendar and alert bots), accounts with a few dozen followers and self-retweets come through. Filter them
  yourself.
- `Top` with `count=20` misses some important posts for big projects. Ask for more (up to 100) for the project-name
  query.

## Query rules that fixed the first run

| Sub-query | First try | Better |
|---|---|---|
| Trusted account | `from:<account>` | `from:<account> -filter:replies`, `sort=Latest` |
| Ticker | `$TICKER` | `$TICKER -filter:replies`, `sort=Top` |
| Project name | `"Name handle"` (literal phrase) | `("Multi Word Name" OR @handle OR $TICKER) -filter:replies`, `sort=Top`, larger `count` |

Plus, after the call: drop self-retweets (`is_retweet` with the same author), dedupe by post ID, filter by
`created_at`, apply a follower/like threshold except for accounts you trust.

## Verdict

- **Use Desearch** when you feed X posts into your own LLM anyway (a report model can judge credibility from author,
  followers and engagement). It is about 70× cheaper and 10× faster, and its data is exact.
- **Grok's extra value** is semantic search and curation. Desearch recovered only half of Grok's best posts in this
  test. Close the gap with better queries (OR groups, larger `count` for the name query, correct handles), not by
  paying for Grok on every scan. Even five times more Desearch calls still cost an order of magnitude less.
- One run, 4 projects: treat the numbers as a snapshot, not a benchmark suite.

---

Found this useful? Sign up to Desearch with the author's referral link: https://console.desearch.ai/signup?ref=542D2C7D
