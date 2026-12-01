# Gingembre

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | web |
| Points | 500 (30 solves) |
| Flag | `HLB2026{...}` |

> Faites flancher le C2.
>
> Hint (roadmap): *bypass auth → find reset token → XSS 2nd order (avatar filename) → ???*
>
> Hint (after the reset token): *Le bot admin tourne sous jsdom.*

The target is the web panel of an attacker's command-and-control server, *Spectre*. "Make the C2 give in": we have to take it over. The roadmap hint lays out the steps, and the last one is left as `???`. This writeup follows that roadmap.

## Step 1: logging in without a password

The login form sends `username` and `password` as JSON. Behind it, the server builds a MongoDB `$where` predicate by pasting our values into JavaScript, roughly:

```javascript
this.username == '<username>' && this.password == '<password>'
```

Since our input lands inside a quoted string, we can close the quote and add our own logic. This username makes the whole condition true:

```text
' || true || '
```

The predicate becomes `this.username == '' || true || '' && ...`, which matches the first document, and we get an operator session.

## Step 2: reading the reset token through an error message

Being logged in isn't enough. The roadmap points at a password-reset token, and the account we want is `analyst`. The token sits in that user's MongoDB document, in `reset_token`, and the app never shows it.

The same injection gives us a way to read it. MongoDB runs the `$where` code as JavaScript, so we can **throw an error whose message is the value we want**. The login page then prints the database error, value included.

The script `nosql-error-extract.py` builds this username:

```python
payload = (
    "' || (this.username=='" + user + "' && "
    "(function(){throw new Error(String((" + expression + ")))})()) || '"
)
```

- `this.username=='analyst' && ...` limits the trick to the `analyst` document.
- `(function(){ throw new Error(String(this.reset_token)) })()` throws as soon as MongoDB evaluates that document, with the token as the message.
- The page shows the error in `<div class="err">`. The script extracts that text and keeps what follows `caused by :: Error: `.

```bash
TOKEN=$(python3 nosql-error-extract.py 'this.reset_token' --user analyst)
```

The same command can read any field of any user: change the expression or the username.

## Step 3: a second-order XSS through the avatar filename

With the token, we can go through the reset flow for `analyst`: `POST /reset` with the token, then `POST /reset/submit` to create the request. The form also lets us upload an avatar.

The avatar's **filename** is the injection point. On the admin side, `/admin/reset-requests` lists pending requests, and the EJS template prints the filename with:

```ejs
<%- r.avatar %>
```

In EJS, `<%=` escapes HTML and `<%-` doesn't. So a filename containing HTML is rendered as HTML when an admin opens the list. That's the "second order" part of the hint: the payload is stored on our request and only fires later, on someone else's page.

## Step 4: the admin bot runs jsdom

The second hint says the admin bot runs under **jsdom**, a JavaScript implementation of the browser DOM that runs inside Node.js. Two things follow:

1. Scripts in our HTML run in the bot's page, and its `window.fetch` sends the admin's cookie with each call.
2. jsdom isn't a real browser sandbox. From the page's `window`, we can climb up to Node.js itself.

The first point gives us the promotion. Our filename's payload calls:

```javascript
fetch('/operators/promote', {
  method: 'POST',
  headers: {'Content-Type': 'application/x-www-form-urlencoded'},
  body: 'username=analyst'
})
```

The request reaches `/operators/promote` with the admin's rights, and `analyst` becomes `admin`. We checked it two ways: the user's role in the database, read with the error trick from step 2, and `200` responses on `/admin/operators` and `/admin/agent-import`.

The second point is the `???` at the end of the roadmap:

```javascript
window.constructor.constructor('return process')()
```

- `window.constructor` is a function, so its `constructor` is `Function`.
- `Function('return process')` builds a new function in jsdom's Node.js context, where `process` exists.
- Calling it returns Node's `process` object, and from there `child_process` and command execution.

We wrote the output of `id` to a file under `/uploads/` and fetched it. The C2 runs as `uid=0` from `/opt/spectre`.

## The flag

Our notes stop at the takeover: admin promotion and command execution as root on the C2. They don't record which value the platform accepted for Gingembre. The `user.txt` we read on that machine belongs to another challenge in the same mission, [The Projection](../../pwn/the-projection/), so it isn't used here.

## The chain in short

1. **NoSQL injection** in a `$where` predicate: login as an operator.
2. **Error-based extraction**: throw the `reset_token` as an error message.
3. **Second-order XSS**: HTML in the avatar filename, printed unescaped by `<%-`.
4. **Privileged fetch**: the jsdom bot promotes `analyst` to admin.
5. **jsdom escape**: `window.constructor.constructor('return process')()` reaches Node.js and gives code execution as root.
