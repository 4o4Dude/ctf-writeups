# Eshu

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | misc |
| Points | 100 (48 solves) |
| Flag | `HLB2026{...}` |

> L'outil est identifié. Reste à trouver où il tourne. Charon, l'index darknet du CERT-Tervalis, croise ce genre de plateformes au fil de ses indexations.
>
> Encore faut-il pouvoir y entrer. L'accès n'est pas ouvert à tout le monde.

Second step of the mission *Eidolon*. [Simulacrum](../../osint/simulacrum/) told us the fake recording was made with *Sh1nJourney*. Now we want the address of that platform, and the in-game CERT runs a darknet search engine, *Charon*, that might have indexed it. The catch is getting in.

## The login condition is in the page

Charon sends unauthenticated visitors to `/login`. The HTML source of that page contains the login check itself:

```python
u_raw = base64.b64decode(username)
p_raw = base64.b64decode(password)
if u_raw != p_raw and md5(u_raw) == md5(p_raw):
    login_ok()
```

Both fields are base64-decoded, and the login succeeds if the two decoded values are **different** but have the **same MD5 hash**. That's the definition of an MD5 collision.

## A known collision

Finding a collision used to be the hard part, but MD5 has been broken for collisions since 2004 and pairs are published. The classic pair is two 128-byte blocks that differ in only a few bytes. This script checks the pair and writes both values, base64-encoded, to files:

```python
import base64
import hashlib
from pathlib import Path

h1 = (
    "d131dd02c5e6eec4693d9a0698aff95c2fcab58712467eab4004583eb8fb7f89"
    "55ad340609f4b30283e488832571415a085125e8f7cdc99fd91dbdf280373c5b"
    "d8823e3156348f5bae6dacd436c919c6dd53e2b487da03fd02396306d248cda0"
    "e99f33420f577ee8ce54b67080a80d1ec69821bcb6a8839396f9652b6ff72a70"
)
h2 = (
    "d131dd02c5e6eec4693d9a0698aff95c2fcab50712467eab4004583eb8fb7f89"
    "55ad340609f4b30283e4888325f1415a085125e8f7cdc99fd91dbd7280373c5b"
    "d8823e3156348f5bae6dacd436c919c6dd53e23487da03fd02396306d248cda0"
    "e99f33420f577ee8ce54b67080280d1ec69821bcb6a8839396f965ab6ff72a70"
)

username = bytes.fromhex(h1)
password = bytes.fromhex(h2)

assert username != password
assert hashlib.md5(username).digest() == hashlib.md5(password).digest()

Path("/tmp/eshu-username").write_bytes(base64.b64encode(username))
Path("/tmp/eshu-password").write_bytes(base64.b64encode(password))
```

The two `assert` lines check both halves of the login condition before we send anything. Both blocks hash to `79054025255fb1a26e4bc422aef54eb4`.

## Logging in through Tor

Charon is an onion service, so the request goes through a Tor SOCKS proxy. Ours listened on `127.0.0.1:19050`:

```bash
curl --socks5-hostname 127.0.0.1:19050 \
  --cookie-jar /tmp/eshu-cookies \
  --location \
  --data-urlencode username@/tmp/eshu-username \
  --data-urlencode password@/tmp/eshu-password \
  http://<charon>.onion/login
```

- `--socks5-hostname` lets the proxy resolve the `.onion` name. Plain `--socks5` would try to resolve it locally and fail.
- `--data-urlencode username@file` reads the value from the file and URL-encodes it, which matters because base64 contains `+` and `/`.
- `--cookie-jar` keeps the session cookie for the next request.

The authenticated page shows the flag.

## Finding Sh1nJourney

With the session, we searched Charon for the watermark from Simulacrum:

```bash
curl --socks5-hostname 127.0.0.1:19050 \
  --cookie /tmp/eshu-cookies \
  --get --data-urlencode 'q=Sh1nJourney_' \
  http://<charon>.onion/search
```

Charon returned four indexed pages on the Sh1nJourney onion service. That's the platform attacked in [Sphinx](../sphinx/) and [Great Sage Equal to Heaven](../../web/great-sage-equal-to-heaven/). The same Charon login comes back in [Bohemian Rhapsody](../../osint/bohemian-rhapsody/).
