# Sphinx

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | misc |
| Points | 100 (48 solves) |
| Flag | `HLB2026{...}` (the author's name) |

> L'enregistrement n'a rien d'authentique : il a été fabriqué avec Sh1nJourney. Reste la vraie question : qui l'a produit ?
>
> La plateforme garde son secret comme un Sphinx garde son passage : elle répond, mais seulement à qui sait comment demander.

In [Simulacrum](../../osint/simulacrum/), the fake recording's watermark gave away the tool that made it, *Sh1nJourney*. Now we want the person who used it. Sh1nJourney is a small web platform reachable as a Tor onion service.

This challenge is built around **decoys**: three things that look like the way in and aren't.

## Decoy 1: the file's metadata

The recording's WAV metadata looks like a phone voice memo:

```text
IART: Enregistreur vocal
ICMT: Sauvegarde auto - SM-G998B
INAM: Nouvel enregistrement 47
ISFT: Lavf63.1.101
```

`SM-G998B` is the model number of a Samsung Galaxy S21 Ultra. But the last field, `Lavf63.1.101`, is the signature of **libavformat**, the library behind ffmpeg. A phone's voice recorder doesn't write that. The metadata was forged to look like a phone recording, and it says nothing about who made the file.

## Decoy 2: a NoSQL injection with nothing at the end

The platform's search field is injectable. It builds a MongoDB `$where` predicate, so we can run JavaScript in the query, the same family of bug as in [Gingembre](../../web/gingembre/). By breaking out of the string and throwing an error that contains the current document, we can make the server print whole records:

```javascript
throw new Error(JSON.stringify(this))
```

We enumerated everything: exactly 50 private creations, all with bland, generic prompts. None of them is the political recording. A real vulnerability, used as bait.

## Decoy 3: the watermark again

The AudioSeal watermark, decoded in Simulacrum, spells `Sh1nJourney_`. That's the tool's name, not the author's.

## The real path: forging an admin JWT

The rest is the same bug as [Great Sage Equal to Heaven](../../web/great-sage-equal-to-heaven/), on the same platform:

1. Sign-ups are announced as closed, but `POST /register` still creates an account and sets a `token` cookie: a JWT signed with RS256, with `{"username": ..., "role": "user"}`.
2. `/pubkey` serves the server's RSA public key.
3. The server verifies HS256 tokens with the same key variable. So we sign a token with `"alg": "HS256"` and `"role": "admin"`, using the exact bytes of the public key (final newline included) as the HMAC secret.
4. With that token, `GET /admin` returns the moderation panel.

The forging script is explained step by step in the Great Sage writeup.

The panel shows one reported account, `M0r14rTy_P4tr10t`, with a button to ban it. That's the user who produced the fake recording, and their name is the flag. "Only to those who know how to ask": the platform answers an admin.
