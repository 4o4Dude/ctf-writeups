# Great Sage Equal to Heaven

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | web |
| Points | 100 (48 solves) |
| Flag | `HLB2026{...}` |

> Sur Sh1nJourney, seul un administrateur peut fermer un compte, et pour l'instant tu n'es qu'un visiteur de plus.

Sh1nJourney is a small site reachable as a Tor onion service, the same one used in [Sphinx](../../misc/sphinx/). The goal is to perform an action only an admin can do: close a reported account.

## Getting an account anyway

The interface says sign-ups are closed. The form is gone, but the route isn't:

```text
POST /register  ->  sets a cookie "token"
```

The cookie is a JWT signed with RS256, and its payload is tiny:

```json
{"username": "<our name>", "role": "user"}
```

So the role lives in the token. If we can sign our own token with `role: admin`, we're in.

## The public key, and the algorithm confusion

The site serves its RSA public key at `/pubkey`. That's normal for RS256: the server signs with its private key and anyone can verify with the public one.

The bug is on the verifying side. The server reads the algorithm from the token's header and uses **the same key variable** whatever the algorithm is. With RS256, that variable is treated as an RSA public key. With HS256, the same variable is used as an HMAC secret. And we know its value: it's the public key the site just gave us.

So we write a token that says `"alg": "HS256"` and sign it with HMAC-SHA256, using the PEM text of the public key as the secret.

One detail matters: the secret has to be **the exact bytes served by `/pubkey`**, including the newline at the end. Strip it and the signature no longer matches.

```python
import base64, hashlib, hmac, json

def b64(data):
    return base64.urlsafe_b64encode(data).rstrip(b"=")

key = open("pub.pem", "rb").read()   # saved as-is from /pubkey, final newline included

header  = b64(json.dumps({"alg": "HS256", "typ": "JWT"}, separators=(",", ":")).encode())
payload = b64(json.dumps({"username": "<our name>", "role": "admin"}, separators=(",", ":")).encode())
signature = b64(hmac.new(key, header + b"." + payload, hashlib.sha256).digest())

print((header + b"." + payload + b"." + signature).decode())
```

- `b64` is the URL-safe base64 JWT uses, without the `=` padding.
- `separators=(",", ":")` produces compact JSON, the way JWT libraries do.
- The signature covers `header.payload`, exactly as the server will recompute it.

We put the printed value in the `token` cookie, and `GET /admin` answers `200`.

## The admin action

The admin panel lists one reported account, `M0r14rTy_P4tr10t`, with a single button:

```text
POST /admin/ban/M0r14rTy_P4tr10t
```

Before pressing it, we looked for the flag somewhere that wouldn't change anything. The panel's HTML doesn't contain it, and `/flag`, `/admin/flag`, `/admin/flags`, `/admin/report`, `/admin/reports` and `/admin/users` all return `404`. The flag only comes out of the ban itself:

```text
Compte M0r14rTy_P4tr10t banni.
HLB2026{...}
```

## Why it works

A JWT says which algorithm signed it, and the server must not trust that choice. Here, the verifier should have accepted RS256 only. Because it accepted HS256 with the same key, a value meant to be public became a signing secret.
