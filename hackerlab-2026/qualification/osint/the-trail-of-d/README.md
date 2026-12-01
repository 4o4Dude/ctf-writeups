# The Trail of D.

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | osint |
| Points | 100 (42 solves) |
| Flag | `HLB2026{...}` (the bot token) |

> Quel est le token du bot ?

A one-line question. It follows [Bohemian Rhapsody](../bohemian-rhapsody/), where a private message named a relay, `l3_r3lais`, and a Telegram bot, `@TrvPunisher_bot`. We need that bot's API token.

## The relay on public Mastodon

The handle `l3_r3lais` also exists on the public instance `mastodon.social`. One of its posts asks for a way to send files containing a platform's link to 30 or 40 trusted people, which is exactly what the bot does. Further down the thread, `l3_r3lais` says they automated it with a Telegram bot, and a third account, `puppeteer_`, replies that they worked on the project.

`puppeteer_`'s bio presents them as a Python and full-stack developer. Another of their posts mentions having just deleted an old module, with a commit prefix, `7f3a`.

## From Mastodon to npm

`puppeteer_` can't be a GitHub username (GitHub usernames only allow letters, digits and hyphens), but it is a maintainer name on the **npm** registry. That account published `tg-broadcast-toolkit` version `1.3.7` on 23 August 2026, described as a utility for broadcasting Telegram messages and files automatically. Its metadata declares a repository, `github.com/puppeteer-ops/tg-broadcast-toolkit`, which no longer exists.

Deleting the GitHub repository doesn't remove what was published to npm: the registry keeps every published version's tarball. We downloaded it and read the files **without installing or running anything**:

```sh
npm pack tg-broadcast-toolkit@1.3.7
tar -xOzf tg-broadcast-toolkit-1.3.7.tgz package/examples/config.example.js
```

- `npm pack` downloads the package as a `.tgz` without running its install scripts.
- `tar -xOzf` prints one file from the archive to the screen (`-O`) instead of extracting it.

The example config contained a real token:

```javascript
const bot = new BroadcastBot('8926711281:AAHH…', {   // token truncated here
  maxRecipients: 35,
  zipPassword: null,
  platformUrl: '{{PLATFORM_URL}}',
  templateDir: '../templates'
});
```

## Checking the token

A Telegram bot token is `<bot id>:<secret>`. To check it without changing anything, we called the read-only `getMe` method, which returns the bot the token belongs to:

```json
{
  "id": 8926711281,
  "is_bot": true,
  "first_name": "TrvPunisher",
  "username": "TrvPunisher_bot"
}
```

It's the bot from the private message, and its ID matches the token's prefix. The full token is the flag. It's truncated here because it still controls a live bot.
