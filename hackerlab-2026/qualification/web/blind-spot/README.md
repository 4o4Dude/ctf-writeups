# Blind Spot

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | web |
| Points | 200 (40 solves) |
| Flag | `HLB2026{...}` |

> Évaluer la capacité du système d'information de La Sentinelle à résister à une compromission et à maintenir la disponibilité du processus de publication de l'édition spéciale.
>
> Hint: *CSRF via XSS*

The mission name gives the goal away: *403 Forbidden News*. There is no secret to steal here. We have to break **availability**: stop the newspaper *La Sentinelle* from putting its special edition online. The flag appears once the special edition is unreachable.

## What we're up against

Two applications talk to each other:

- **The front office** is a WordPress site. It has a job application form at `/rejoindre/`, a headless browser that reviews applications, and four custom plugins: `TC Backoffice Guard`, `TC Candidature`, `TC Role Cap` and `TC SVG Support`.
- **The back office** is a Python app (uvicorn) behind HAProxy on port 8000, with a shared cache in front. The same backend is also reachable directly, without the cache, on port 8001.

The special edition exists on both sides. In the back office it's article `e4a1b7c3-…` with `status=scheduled`. In WordPress it's post 13, already published, with a public teaser URL. Taking that public URL down is what counts.

## Step 1: from a job application to WordPress admin

The hint says "CSRF via XSS", so we looked for a place where our input ends up in someone else's browser. The application form has a portfolio field, and it accepts SVG files. WordPress serves them as `image/svg+xml` with no CSP and no sandbox, so a `<script>` inside the SVG runs when the file is opened.

The review bot opens every application's portfolio. Our script therefore runs on the WordPress origin, logged in as the reviewer `e.vasseur`. From there it:

1. fetches `profile.php` to read the REST API nonce WordPress embeds in the page;
2. calls `POST /wp-json/wp/v2/users/me` with that nonce to set a new password for the reviewer.

We then log in as `e.vasseur` with our password and get an interactive admin session on WordPress.

## Step 2: the guard

As admin, the obvious move is to send post 13 to the trash. WordPress refuses:

> Cet article est encore référencé dans le backoffice de rédaction. Retirez-le d'abord du backoffice avant de le supprimer ici.

That's the `TC Backoffice Guard` plugin. Before letting a post be deleted, it asks the back office whether the article still exists:

```text
GET https://<backoffice>:8000/api/articles/<uuid>
```

A `200` means "still referenced", and the deletion is blocked. A `404` lets it through. The detail that matters: the request goes through HAProxy on port 8000, so **through the shared cache**.

## Step 3: lying to the guard with the cache

If we can make the cache answer `404` for the special article, the guard will believe it's gone. We studied how the cache builds its keys:

- the key ignores the `Cookie` and `Host` headers;
- it depends on the protocol and the query string;
- only `GET` responses are cached.

Then the bug that makes it work: **the uvicorn backend doesn't read the body of a `GET` request**. If we send a `GET` with a body that contains a second, complete HTTP request, HAProxy forwards everything as one request, but the backend reads the first request, ignores the body length, and treats the leftover bytes as a new request on the same connection. This is a CL.0 desync.

The consequence: the response to our hidden second request comes back as the answer to whatever request HAProxy sends next on that connection, and the cache stores it under that request's key. We can put the response of any route under the key of any other route, for as long as the cache keeps it (about 30 seconds).

The last piece we needed was a `404` the cache would accept. Back-office `404` responses carry:

```text
cache-control: public, max-age=30
```

So they are cacheable. We asked for a random UUID that doesn't exist, and smuggled that `404` under the key of the special article's URL. For the next 30 seconds, anyone asking the cache about the special edition, including the guard, gets "article not found".

## Step 4: taking the edition down

With the poison in place, everything has to happen inside those 30 seconds:

```text
trash post 13      -> 302   (the guard sees a 404 and lets it go)
public edition URL -> 404
```

The special edition is no longer reachable. The challenge's checker scans the public surfaces, notices the edition is down, and publishes the flag on its next pass.

## What didn't work

- **Poisoning the back-office API and desk routes while `wp-cron` runs.** We hoped to break the scheduled publication itself. Nothing happened: no publication is attempted outside of its 6 pm slot.
- **Deleting the WordPress copy is not the same as removing the article.** In the back office it stays `scheduled` on port 8001. What the checker looks at is whether the public URL answers.
- **Poisoning with a `200` from another article.** The guard checks whether the article exists, not what it contains, so any `200` still blocks the deletion. It has to be a `404`.
- **Reusing the WordPress passwords on the back office.** They don't work there, and the review bot has no back-office session to borrow.

## The chain in short

1. **Stored XSS**: SVG portfolio served without CSP, opened by the review bot.
2. **CSRF through the XSS**: the bot's own session resets its password.
3. **Guard**: deletion is blocked while the back office answers `200`.
4. **CL.0 desync**: the backend ignores `GET` bodies, so we can smuggle a second request.
5. **Cache poisoning**: a cacheable `404` is stored under the special article's key.
6. **Takedown**: the guard lets the post go and the public edition disappears.
