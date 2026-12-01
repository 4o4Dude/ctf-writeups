# Vestigium

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | osint |
| Points | 50 (44 solves) |
| Flag | `HLB2026{...}` (an IP address) |

> Toute cette ferme de comptes n'a pas surgi de nulle part. Trouve un moyen d'obtenir l'adresse IP depuis laquelle ces comptes ont lancé la campagne de désinformation.

Fourth step of *The Great Pretender*, after [Toxic](../toxic/), [Legion](../legion/) and [Ymir](../ymir/). We want the IP address the 82 bot accounts came from.

## The content is a dead end

Mastodon never shows who posted from which IP, and we checked everything public before believing it:

- the 4,462 statuses of the public timeline: no IP, no external host, no link previews;
- patient zero's posts, ActivityPub outbox and pinned posts: hashtag links only;
- the 404 profiles in the directory: no URL or IP in any field or bio;
- the 266 image attachments: stock photos, with EXIF metadata stripped by Mastodon;
- the `application` field of the statuses: empty in public.

Sign-ups are closed, so we can't post a link and make the server fetch it either. The domain's DNS record points to the web server's hosting provider: that's where the site lives, not where the bots came from, so it's a wrong answer.

The title means "a trace left behind". The trace had to be somewhere else on the server.

## The trail

### 1. robots.txt points at a backup

```text
$ curl -s https://ownsocial.duckdns.org/robots.txt
User-agent: *
Disallow: /backups/
Disallow: /backups/ops_notify.sh.bak
```

`Disallow` asks search engines to stay away. Naming one specific `.bak` file in it mostly tells people where to look.

### 2. The backup is an admin script with a live token

```bash
$ curl -s https://ownsocial.duckdns.org/backups/ops_notify.sh.bak
#!/bin/bash
# ops_notify.sh - alerte admin sur nouvelles inscriptions suspectes
# TODO: supprimer ce fichier du serveur web avant la mise en prod (2026-07-02)
MASTODON_HOST="https://ownsocial.duckdns.org"
ADMIN_TOKEN="l1K60yf...REDACTED...hCrCSo"
curl -s -H "Authorization: Bearer ${ADMIN_TOKEN}" \
  "${MASTODON_HOST}/api/v1/admin/accounts?status=pending" | jq -r '.[] | "\(.username) \(.ip)"'
```

The script shows exactly how to use it: the token unlocks `/api/v1/admin/accounts`, and the admin API returns the IP each account signed up from.

### 3. The admin API, and one IP for the whole farm

```bash
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "https://ownsocial.duckdns.org/api/v1/admin/accounts?local=true&limit=200"
```

We paged through all 405 local accounts and mapped each username to its IP:

| Accounts | IP | Count |
|---|---|---:|
| the 82 `#VareliaMenace` bots | **198.51.100.77** | 82 of 82 |
| every other account | a different `102.x.x.x` address each (Benin range) | 1 each |
| non-bots on 198.51.100.77 | | 0 |

Three things agree: the whole farm shares one IP, no real user ever used it, and `198.51.100.77` is in `198.51.100.0/24`, the TEST-NET-2 range reserved for documentation by RFC 5737. An address nobody can really own is a clear sign of a planted answer.

## A note on the token

The leaked file gives full admin rights on the instance to anyone who downloads it, not just read access to IPs. That's the vulnerability the challenge is built on. We only used the token to read account IPs, and it's redacted above.
