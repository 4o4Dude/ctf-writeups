# Toxic

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | osint |
| Points | 50 (44 solves) |
| Flag | `HLB2026{...}` (the hashtag) |

> Le flux d'Own Social déborde d'un seul mot-clé, répété jusqu'à l'écœurement. Une rumeur ne devient pas virale toute seule.
>
> Trouvez le hashtag qui porte toute la campagne.
>
> https://ownsocial.duckdns.org/

First challenge of the mission *The Great Pretender*, which continues with [Legion](../legion/), [Ymir](../ymir/), [Vestigium](../vestigium/), [Griot](../../ai-ml/griot/) and [Bohemian Rhapsody](../bohemian-rhapsody/).

## The platform

`ownsocial.duckdns.org` is a Mastodon 4.7.0 instance called *Own Social*. Its public API answers without an account:

```sh
curl -s 'https://ownsocial.duckdns.org/api/v1/instance'
# 406 users, 5963 statuses, 0 federated peers
```

No federation means every post on it was written by a local account. Whatever campaign is running, it runs here.

## The trap: trending tags

The obvious first stop is the trends endpoint:

```sh
curl -s 'https://ownsocial.duckdns.org/api/v1/trends/tags?limit=50'
```

It only returns ten tags. `#StopVarelia` sits in 6th place with 120 uses, and the real campaign tag isn't in the list at all. Mastodon's trends are filtered and moderated, so they're not a count. Stopping there would mean submitting the wrong hashtag.

## Counting by hand

So we counted ourselves. The local public timeline can be paged from the newest post to the oldest with `max_id`:

```sh
curl -s 'https://ownsocial.duckdns.org/api/v1/timelines/public?local=true&limit=40&max_id=<id>'
```

Each status comes with a `tags` array. A small script (`fetch_timeline.py`) walked all 4,462 statuses and tallied them. The whole instance only uses 18 hashtags:

| Tag | Uses | Accounts | Uses per account |
|---|---:|---:|---:|
| **VareliaMenace** | **1278** | **82** | **15.59** |
| Cotonou | 252 | 178 | 1.42 |
| GTA6 | 182 | 135 | 1.35 |
| ReveilCitoyen | 176 | 72 | 2.44 |
| Guepards | 154 | 120 | 1.28 |
| Foot | 154 | 120 | 1.28 |
| StopVarelia | 120 | 63 | 1.90 |
| JeuxVideo | 82 | 75 | 1.09 |
| Tervalis | 54 | 39 | 1.38 |
| 9 others | 35 or less | | about 1 |

`#VareliaMenace` has five times the volume of the next tag, from only 82 accounts posting about 16 times each. Everything else is everyday chatter: football, video games, street food, weather, religion.

## Checking it really carries the campaign

The campaign uses three tags together. Among the 82 accounts that take part:

- `#VareliaMenace` appears on 82 of 82 accounts;
- `#ReveilCitoyen` on 72;
- `#StopVarelia` on 63.

Only one tag is used by every member of the campaign. The other two are side tags.

The accounts behind it also look like a sockpuppet farm: all created on 19 or 20 August 2026, no followers, default avatars, templated handles (`reveil429`, `vigilant559`, `sentinelle91_real`…), and the same sentences pasted 40 to 50 times each. [Legion](../legion/) counts them precisely.

## Flag format

The flag keeps the `#` inside the braces. The version without it was rejected.
