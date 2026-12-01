# Ymir

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | osint |
| Points | 50 (44 solves) |
| Flag | `HLB2026{...}` (a username) |

> Avant la foule, il y a toujours un premier. Le tout premier compte à avoir lancé la campagne sur Own Social, avant que la ferme ne prenne le relais. Retrouve le patient zéro.

Follows [Toxic](../toxic/) (the hashtag `#VareliaMenace`) and [Legion](../legion/) (82 bot accounts). The question is about time: who posted first, before the farm took over.

## Creation dates are useless

The natural move is to sort the 82 accounts by `created_at`. It doesn't work, because Mastodon returns the date truncated to midnight:

```sh
curl -s 'https://ownsocial.duckdns.org/api/v1/accounts/lookup?acct=patriote1er'
# "created_at": "2026-08-19T00:00:00.000Z"
```

Two accounts were created on 19 August, the other 80 on 20 August. That narrows it down to two, no further. We had to look at when they **posted**.

## Walking the tag timeline back to the start

We paged the hashtag's timeline backwards with `max_id` until it returned an empty page: 1,293 statuses from all 82 accounts.

```sh
curl -s 'https://ownsocial.duckdns.org/api/v1/timelines/tag/VareliaMenace?limit=40&max_id=<id>'
```

Then we kept each account's first tagged post:

| # | First `#VareliaMenace` post | Account |
|---|---|---|
| 1 | **2026-08-19 19:10:37** | **`patriote1er`** |
| 2 | 2026-08-19 20:51:49 | `acidBurn_fisher` |
| 3 | 2026-08-20 19:14:26 | `reveil15_libre` |
| 4 | 2026-08-20 19:21:32 | `patriote7922` |
| 5 | 2026-08-20 19:24:36 | `reveil42_real` |

The shape of the campaign shows up at once: one post, an hour and 41 minutes of silence, a second post, then about 22 hours of nothing before 80 accounts start posting within minutes of each other on 20 August. Those 80 are the farm. Only two accounts come before it, and `patriote1er` is first.

## A second check: the only original sentence

Timestamps alone are thin evidence in data built for a CTF, so we looked at the texts. Across the 1,293 campaign posts, every sentence is a template reused 40 to 67 times, except six that appear exactly once. Five of them share the exact same timestamp, four days later: a batch added for the story. The sixth is the launch:

> On me dit de me taire. Je ne me tairai pas. Varelia sait ce qu'elle a fait a Tervalis.
> (`patriote1er`, 2026-08-19 19:10:37)

First person, defiant, never repeated: someone starting something before the copy-paste machine kicks in. The handle says the same thing: `patriote1er`, the first patriot.

## The trap: `acidBurn_fisher`

Coming out of Legion, `acidBurn_fisher` is the account you want to pick. It's the only handle that doesn't follow the templates, it's a nod to the film *Hackers* (1995), and it's one of the two accounts that predate the farm. It looks exactly like the person behind the keyboard.

It isn't patient zero. It posts second, and its opening line, *"Encore un silence radio des medias officiels sur Varelia. Interessant."*, is a template the farm reuses 67 times. The interesting name is bait. The question is who spoke first, not who looks most like a hacker.

One of the five one-off posts, from `resistance39`, reads *"Regardez les dates. Regardez les IP. Tirez vos propres conclusions."*: a nudge toward the next challenge, [Vestigium](../vestigium/), which asks for an IP.
