# Strange

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | misc |
| Points | 70 (10 solves) |
| Flag | `HLB2026{...}` |

> Vous avez trouvé ce fichier sur l'une des machines de l'infrastructure C2. Quel est le secret qu'il renferme ?

We get one text file, `Spectre.txt`, and an instance with a web service. With only 10 solves, this was one of the least solved challenges of the qualifiers. The secret isn't in the file: the file is the key to a login, and the flag is behind it.

## Two alphabets in one file

Opened in an editor, `Spectre.txt` looks like 35 lines of the letters of the word "Spectre", repeated and mixed. Looking at the characters one by one shows two sets that never overlap:

- **visible**: exactly the letters `S p e c t r E`;
- **invisible**: three characters that take no space on screen, U+2062 (INVISIBLE TIMES), U+2063 (INVISIBLE SEPARATOR) and U+200D (ZERO WIDTH JOINER).

Two alphabets usually means two messages. We decoded the invisible one first.

## Layer 1: the invisible characters give a key

Keeping only the invisible characters gives 240 of the first two, cut into 30 groups by 29 zero width joiners. 240 / 30 = 8: each group is a byte. Reading U+2062 as `0` and U+2063 as `1`, the 30 bytes are ASCII:

```text
S=3 p=5 e=7 c=11 t=13 r=17 E=2
```

A table that gives each visible letter a prime number.

## Layer 2: the visible letters give a message

Then we used that table on the visible letters. For each of the 35 lines, we added up the primes of its letters. Every sum lands in the printable ASCII range, which already told us the mapping was right. One line, one character:

```text
Gh0st_1n_Th3_Sp3ctR3_R3v0lut3_mybad
```

The whole decoder fits in a few lines:

```python
data = open("Spectre.txt", encoding="utf-8").read()

ZERO, ONE, SEP = "⁢", "⁣", "‍"
groups = "".join(c for c in data if c in (ZERO, ONE, SEP)).split(SEP)
key = "".join(chr(int("".join("0" if c == ZERO else "1" for c in g), 2)) for g in groups)

prime = {k: int(v) for k, v in (p.split("=") for p in key.split())}
message = "".join(
    chr(sum(prime[c] for c in line if c in prime))
    for line in data.split("\n")
    if any(c in prime for c in line)
)
print(key)
print(message)
```

- The first part keeps only the invisible characters, splits on the joiner, and turns each group of 8 into a byte.
- The second part reads the key as `letter=number` pairs.
- The third part sums the primes of each line and turns the sum into a character.

The `_mybad` at the end looks like a mistake, but it's part of the passphrase. The shorter version was refused.

## Logging in to the forum

The instance runs a forum, *Spectre Underground*, with a single password field. The passphrase is the password:

```bash
curl -c cookies.txt -X POST http://<instance>/login \
     --data-urlencode "password=Gh0st_1n_Th3_Sp3ctR3_R3v0lut3_mybad"
```

A wrong password gets `403 Forbidden`. The right one gets `303 See Other` and a `session` cookie.

## The flag hidden in plain sight

Logged in, `GET /` returns the forum. All the threads are in a JavaScript array, `var T = [...]`, in the page source. The flag is in a post by `N1ghtf0x` dated 2026-08-28 03:30 (thread 4), inside:

```html
<span class="redacted">HLB2026{...}</span>
```

The `redacted` class gives the text and its background the same red, so on screen it's a red bar. It isn't removed, only painted over: it's right there in the HTML source.
