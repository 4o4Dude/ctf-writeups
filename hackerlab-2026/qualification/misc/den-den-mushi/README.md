# Den Den Mushi

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | misc |
| Points | 100 (42 solves) |
| Flag | `HLB2026{...}` (a phone number) |

> Sur quel numéro le bot a-t-il essayé d'envoyer le mot de passe du fichier ZIP contenant le lien vers la plateforme ?
>
> Hint: *À un moment donné de la résolution de ce challenge, vous aurez besoin des informations obtenues lors de la mission précédente.*
>
> Hint: *Vous êtes arrivés trop tard. Qu'en est-il de ceux qui ont participé à la campagne ?*

Second step of the mission *Brainiac*, right after [The Trail of D.](../../osint/the-trail-of-d/), which gave us the token of the Telegram bot `@TrvPunisher_bot`. The npm package from that challenge, `tg-broadcast-toolkit`, also explains how the bot works: it sends recruits a ZIP file over Telegram, then the ZIP's password **by SMS**. We need the phone number it tried to text.

A note before going further: the organisers added a warning to this challenge. Some players used the token to **send** messages as the bot, which disrupted the game. Everything below only **reads** data, and the only legitimate bot messages are the two it sends on `/start`.

## Why `getUpdates` gives nothing

With a bot token, the usual way to read what users sent is the Bot API's `getUpdates`. It came back empty. That method only returns updates that are still **pending**: once the bot's own process has received them, they're gone. The recruitment campaign was over, so its process had consumed everything long ago. That's the second hint: we arrived too late.

## Replaying the history with MTProto

The Bot API is a simplified HTTP layer. Underneath, Telegram speaks **MTProto**, and a bot can log in with it too, using its token, with a library like Telethon. MTProto has a method, `updates.getDifference`, that asks the server "what happened since this state?". If we give it a very old starting state, the server replays the old updates, including messages the Bot API had already marked as read.

```python
from datetime import datetime, timezone
from telethon.tl.functions.updates import GetDifferenceRequest

pts, qts = 1, -1
date = int(datetime(2020, 1, 1, tzinfo=timezone.utc).timestamp())
while True:
    diff = await client(GetDifferenceRequest(pts=pts, date=date, qts=qts))
    # read diff.new_messages, then move pts/date forward and ask again
```

- `pts` is the position in the update sequence. Starting at 1 means "from the beginning".
- `date` is set well before the campaign, so nothing is skipped.
- Each call returns a batch of `new_messages` and the next state to ask from.

## The contact the recruits shared

To get the password by SMS, a recruit had to give the bot a phone number. Telegram's usual way of doing that is the "share my contact" button, which sends a `MessageMediaContact`. That object carries the number directly in its `phone_number` field.

The first legitimate exchange in the history contained the same contact twice, on 23 and 27 August 2026. That's the number the bot tried to send the ZIP password to: a Benin number, `+229 01 95 …`. We truncate it here because it may belong to a real person.
