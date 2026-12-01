# Bohemian Rhapsody

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | osint |
| Points | 200 (44 solves) |
| Flag | `HLB2026{...}` |

> Griot a fini par laisser échapper un nom. Sur le darknet, une cellule coordonne l'opération sous ce même pseudonyme. Trouve l'homme derrière le masque, prends sa place, et lis ce qu'il croyait garder pour lui.

Last step of *The Great Pretender*. In [Griot](../../ai-ml/griot/), a chatbot let a pseudonym slip: `HellynxTheBuilder`. The description is a three-part to-do list: find the man behind the mask, take his place, read what he thought was private. Everything happens on the CTF's own darknet, reached through a local Tor proxy (`127.0.0.1:9050`).

## Finding the cell: a search engine with an MD5 login

The darknet has a search engine, *Charon*, run by the in-game CERT. Its login is unusual: it wants a username and a password that are **different but have the same MD5 hash**. In other words, an MD5 collision.

We didn't have to compute one. MD5 collisions have been public since 2004, and there's a well-known pair of 128-byte blocks that differ by a few bytes and share the hash `79054025255fb1a26e4bc422aef54eb4`. We sent both blocks, base64-encoded, as username and password, and got in.

Searching for the pseudonym returned 13 results, all on a forum called *The Masquerade*, an invite-only board for influence operations. The target's profile, `/u/hellynxthebuilder` (karma 318, joined 2021-03-13, PGP verified), lists posts that all read *private post, hidden by the author*. To read them, we'd have to be him.

## The man behind the mask: a leaked database

A public thread on the forum, `/t/94`, is titled `[PSA] The Masquerade user DB is being sold`. It points to another site, *LeakZone*, where `showthread.php?tid=11` gives the whole user table away for free. The format is `username:md5(password)`, without salt. On a forum full of people lecturing each other about OpSec. Our target's line:

```text
hellynxthebuilder:434acf778ef6892374f16ff3702ab8c0
```

## Taking his place: cracking the hash

An unsalted MD5 is fast to test against a wordlist. With `rockyou.txt`:

```python
import hashlib

target = "434acf778ef6892374f16ff3702ab8c0"
for word in open("rockyou.txt", "rb"):
    word = word.rstrip(b"\r\n")
    if hashlib.md5(word).hexdigest() == target:
        print(word.decode())   # ph4nt0m
        break
```

The file is opened in binary because `rockyou.txt` contains lines that aren't valid UTF-8, and `rstrip` removes the line endings so we hash the password alone. The password is `ph4nt0m`. `hellynxthebuilder:ph4nt0m` logs us into The Masquerade, and his private posts become readable.

## Reading what he kept to himself

His private messages hold a conversation with his relay, `l3_r3lais`. The last message gives the flag as a campaign key:

> Everything runs through the bot now: `t.me/TrvPunisher_bot` [...] Campaign key so the bot recognizes you: `HLB2026{...}`. Burn this DM.

The Telegram bot and the relay's handle are the starting point of [The Trail of D.](../the-trail-of-d/).
