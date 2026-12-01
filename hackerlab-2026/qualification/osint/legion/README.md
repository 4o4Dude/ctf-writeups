# Legion

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | osint |
| Points | 50 (44 solves) |
| Flag | `HLB2026{...}` (a number) |

> Derrière le hashtag, une armée de comptes identiques poste en rafale sur notre propre plateforme, toujours depuis la même origine. Combien sont-ils exactement ?

Follows [Toxic](../toxic/), which found the campaign hashtag `#VareliaMenace` on the Mastodon instance `ownsocial.duckdns.org`. Now we need the exact size of the bot army.

## Don't trust the tag's counter

The tag endpoint has an account counter:

```sh
curl -s 'https://ownsocial.duckdns.org/api/v1/tags/VareliaMenace'
# history[0] -> {"accounts": "78", "uses": "247"}
```

78 looks like an answer, but `history` is per day: it counts the distinct accounts that used the tag **today**, and it changes when the day rolls over. It isn't the size of the farm.

## Counting from the timeline

We reused the full dump of the public timeline from Toxic: 4,462 statuses from 404 distinct accounts. The instance has no federation, which matches the description's "sur notre propre plateforme, toujours depuis la même origine": every bot is a local account.

We counted the farm three different ways:

| Definition | Accounts |
|---|---:|
| posted with `#VareliaMenace` | **82** |
| `bot: true` on the account | **82** |
| bio exactly `Citoyen engage. #Tervalis` | **82** |

The three sets contain **the same 82 accounts**. No bot posts without the tag, nobody uses the tag without being a bot, and the bio matches no one outside the group. When three independent filters agree account for account, the number isn't an accident of one filter.

## "Identical accounts", literally

All 82 share the same bio byte for byte, an empty display name, `bot: true`, zero accounts followed, the default `missing.png` avatar, and a creation date on 20 August 2026 (80 of them) or 19 August (2). The only thing that varies is the follower count: 0 for 74 of them, 1 for the other 8.

Their handles come from 13 templates: `reveil` (11), `tervalis` (10), `national` (9), `eveil` (7), `lucide`, `patriote` and `souverain` (6 each), `libre` and `vigilant` (5 each), `citoyen`, `resistance`, `sentinelle` and `verite` (4 each). Plus one odd one out: `acidBurn_fisher`.

## The trap: `acidBurn_fisher`

It's tempting to set `acidBurn_fisher` aside as "the operator" and answer 81. But the only thing that sets it apart is its handle. It has the same bio, the bot flag, the empty display name, the same empty follow graph, the same creation window, and it falls into all three sets above. It's one of the 82.

[Ymir](../ymir/) comes back to this account.
