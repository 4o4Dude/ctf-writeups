# Col D. Trail

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | brainfuck |
| Points | 200 (42 solves) |
| Flag | `HLB2026{...}` |

> Malheureusement, vous arrivez trop tard. Le bot a déjà terminé son recrutement et ne partage plus le lien vers la plateforme.  Vous devrez absolument trouver un moyen de récupérer le lien.

Mission *Brainiac*, right after [The Trail of D.](../../osint/the-trail-of-d/). That challenge ended with two things: the npm package `tg-broadcast-toolkit`, the code of the recruitment bot, and access to the bot's Telegram history. The bot no longer hands out the link to the platform. We have to recover it from what it sent earlier.

## What the bot used to send

The package's code shows how onboarding worked. The bot builds an archive, `onboarding-package.zip`, with two files:

- `readme.txt`, a fixed welcome text;
- `platform-access.txt`, with the link we want.

The archive is protected with a password, and the password is sent separately, by SMS. We don't have it.

## Getting the archive

The onboarding message, with the ZIP attached, is still in the Telegram history. Telethon, a Python Telegram client, downloads the attachment:

```python
await client.download_media(message, file="onboarding-package.zip")
```

## Why we don't need the password

Two details in the archive made the password useless:

1. It uses **ZipCrypto**, the old ZIP encryption. ZipCrypto is broken by a **known-plaintext attack**: if you know 12 bytes or more of one encrypted file, you can recover the internal state of the cipher (three 32-bit keys), and decrypt every file encrypted with the same password.
2. The files are **stored**, without compression. So the encrypted bytes correspond directly to the original text.

And we know the original text of one file: the npm package contains the exact template of `readme.txt`, all 1,144 bytes of it. We saved that template as `known_plain.txt`.

`bkcrack` implements the attack:

```sh
bkcrack -C onboarding-package.zip -c readme.txt -p known_plain.txt
```

- `-C` is the encrypted archive, `-c` the file inside it we know the content of, `-p` that known content.

It prints the three internal keys: `34805e73 416a2c2c 50462de6`. With them, bkcrack writes a decrypted copy of the archive, still without the password:

```sh
bkcrack -C onboarding-package.zip \
  -k 34805e73 416a2c2c 50462de6 -D decrypted.zip
unzip decrypted.zip -d extracted
```

## The link

`extracted/platform-access.txt` contains the platform URL, and the flag is in its path:

```text
http://<instance>:8080/HLB2026{...}
```

The bot's own code gave away the plaintext that broke its encryption.
