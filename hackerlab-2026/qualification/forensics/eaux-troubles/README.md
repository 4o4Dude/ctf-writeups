# Eaux Troubles

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Challenges | 10, from Prémices (70 points, 178 solves) to Tic Tac Backdoor (100 points, 84 solves) |
| Flags | `HLB2026{...}` |

An attack on AquaTerv, the water utility of Tervalis. The evidence comes from the administrator's Windows workstation: a memory image (`DESKTOP.raw`, 2 GB), a logical disk acquisition (`admin_desktop.ad1`), then a 321 MB network capture and an archive of a Linux server for the later questions.

| Question | Challenge | Covered |
|---|---|---|
| 1. host name and admin user | Prémices | [yes](#1-prémices-whose-machine) |
| 2. the two malicious processes | Under Pressure | [yes](#2-under-pressure-two-processes-that-dont-belong) |
| 3. C2 address and port | Submerged | [yes](#3-submerged-the-c2) |
| 4. C2 framework | Wet Memory | [yes](#4-wet-memory-the-framework) |
| 5. persistence technique | Can't Kill Me | [yes](#5-cant-kill-me-persistence) |
| 6. attack on an internal service | Go or Bust | [yes](#6-go-or-bust-the-internal-target) |
| 7. credentials and uploaded file | Mr. Host | [yes](#7-mr-host-decrypting-the-sliver-traffic) |
| 8. decrypt the traffic | Secret Echo | [partly](#8-secret-echo) |
| 9. accounts and persistence on the server | Deep Layer | [yes](#9-deep-layer) |
| 10. a second compromised machine | Tic Tac Backdoor | no |

The addresses `10.10.10.x` below are part of the challenge's evidence, and `198.51.100.0/24` and `203.0.113.0/24` are documentation ranges.

## 1. Prémices: whose machine?

Windows keeps the environment variables of each process in memory, in UTF-16. `strings -el` reads 16-bit little-endian strings:

```bash
strings -el DESKTOP.raw | rg 'COMPUTERNAME=|USERNAME=|USERDOMAIN=|C:\\Users\\'
```

```text
COMPUTERNAME=DESKTOP-8MOGHIA
USERDOMAIN=DESKTOP-8MOGHIA
USERNAME=simon
USERPROFILE=C:\Users\simon
```

The flag is `hostname_username`: `DESKTOP-8MOGHIA_simon`.

## 2. Under Pressure: two processes that don't belong

Volatility 3 lists the processes:

```bash
python3 volatility3/vol.py -f DESKTOP.raw windows.pslist.PsList
```

Two lines stand out:

| Process | PID | Parent | Created (UTC) | Image path |
|---|---|---|---|---|
| `smss.exe` | 532 | 4 | 2026-08-01 12:17:25 | `C:\Windows\System32\smss.exe` |
| `smss.exe` | 10096 | 3416 | 2026-08-02 20:07:34 | `E:\smss.exe` |
| `chrome.exe` | 1396 | 1060 | 2026-08-02 20:37:07 | `C:\Users\simon\AppData\Local\Temp\chrome.exe` |

The real `smss.exe`, the session manager, starts at boot from `System32`, with the kernel (PID 4) as parent, and there's only one long-lived copy. The second one was started a day later from `E:\`, another drive, and its parent is `explorer.exe` (PID 3416): it was launched from the user's desktop session. Half an hour later, a `chrome.exe` runs from the user's `Temp` folder, where no real browser lives.

In order: `smss.exe_10096_chrome.exe_1396`.

## 3. Submerged: the C2

```bash
python3 volatility3/vol.py -f DESKTOP.raw windows.netscan.NetScan | rg 'Offset|\t10096\t'
```

```text
198.51.100.20:59053  ->  203.0.113.15:80  CLOSED  10096
198.51.100.20:59213  ->  203.0.113.15:80  CLOSED  10096
198.51.100.20:62474  ->  203.0.113.15:80  CLOSED  10096
```

The fake `smss.exe` talks to `203.0.113.15` on port 80. Its memory also contains that address, generated HTTP paths, and a cookie `campaignID=81bb6e3760377cb8f7bfe3e29d2fb3d2`. The flag is `203.0.113.15_80`.

## 4. Wet Memory: the framework

Go programs keep a lot of type and package names in clear. Searching the image for C2 framework names:

```bash
strings -a DESKTOP.raw | rg 'sliverpb|bishopfox/sliver|SliverHTTPClient|commonpb'
```

```text
sliverpb/sliver.proto
github.com/bishopfox/sliver/protobuf/commonpb
SliverHTTPClient
```

It's **Sliver**, the open-source C2 by Bishop Fox, with its HTTP transport.

## 5. Can't Kill Me: persistence

```bash
strings -el -t d DESKTOP.raw | rg 'schtasks\.exe|chrome\.exe|/sc minute|/mo 4'
```

```text
/tr C:\Users\simon\AppData\Local\Temp\chrome.exe /sc minute /mo 4 /ru SYSTEM /rl HIGHEST /f
```

A scheduled task that starts the fake `chrome.exe` every 4 minutes, as `SYSTEM`, with the highest privileges. In MITRE ATT&CK that's Scheduled Task/Job, sub-technique `T1053.005`. The flag format is `TXXXX`, so the expected answer is the parent technique, `T1053`.

## 6. Go or Bust: the internal target

The same `smss.exe` also opens repeated connections to an internal address, and one is still established in the image:

```text
TCPv4  10.10.10.101  62352  10.10.10.50  5000  ESTABLISHED  10096  smss.exe
```

The workstation's internal address is `10.10.10.101`, and the target is a web service on `10.10.10.50:5000`. The network capture of the next questions confirms it: the attacker logs in to that application and uploads a file. Flag: `10.10.10.101_10.10.10.50_5000`.

## 7. Mr. Host: decrypting the Sliver traffic

The next questions come with `capture.pcap`, 793,812 frames over about an hour, and a file with two 32-byte keys, A and B.

### Finding the C2 stream

```bash
tshark -r capture.pcap -Y "http.request" -T fields -e ip.dst -e http.host \
  | awk '{print $1}' | sort | uniq -c | sort -rn
```

`203.0.113.15` receives 95,113 HTTP requests, far more than anything else. The URLs fit Sliver's style: paths like `/scripts/`, `/bundles/`, `/javascripts/`, with a one-letter query parameter carrying a number.

### Which key?

Two 32-byte keys suggest a Curve25519 key pair. They aren't one: neither is a properly clamped private key, and computing the public key of one never gives the other. So we tested each key directly as the **ChaCha20-Poly1305** key Sliver uses for its HTTP traffic. Poly1305 is an authentication tag: with the wrong key, decryption fails every time, so it tells us for sure. Key A validated thousands of messages, key B none. B turned out to be a value the operator pasted into a browser during the intrusion (it shows up in the keylogger output).

### Undoing Sliver's encoders

Sliver disguises each message with an encoder chosen from the number in the URL (`nonce % 101`): base64, base32, base58, hex, English words, gzip, or PNG. The PNG encoder makes a real image where each pixel carries 3 bytes of data, read column by column. The public tool we started from, [SliverC2-Forensics](https://github.com/Immersive-Labs-Sec/SliverC2-Forensics), doesn't handle it, so we wrote the decoder:

```python
img = Image.open(BytesIO(raw_png)).convert('RGB')
buf = bytearray()
for x in range(img.width):
    for y in range(img.height):
        buf += bytes(img.getpixel((x, y))[:3])
data = bytes(buf).strip(b'\x00')
data = data.replace(b'\x01\x01\x01', b'\x01').replace(b'\x01\x00\x01', b'\x00')
```

Two problems with the original tool on a file this size:

- its parser uses `pyshark`, which was too slow and too memory-hungry on 321 MB. We extracted requests and responses separately with `tshark -T fields -e http.file_data`;
- the number in the URL doesn't reliably predict the encoder. So for each body we tried the five encoders that appear, and kept the one whose Poly1305 tag verified.

After decoding: ChaCha20-Poly1305 with key A (the first 12 bytes are the nonce), then gzip, then the protobuf `sliverpb.Envelope`. Results:

| Direction | Decrypted | Failed |
|---|---|---|
| implant to server (command results) | 36,810 | 9,200 |
| server to implant | 0 | 46,988 |

None of the server's answers ever verified, with any key or encoder. One we checked by hand is a real decorative PNG. The return channel is camouflage: fake web pages, normal JS and CSS, random English text. Only the implant's results can be read.

### What the operator did

Those results tell the story (times UTC+1):

| Time | Event |
|---|---|
| 21:12 | first check-in: `DESKTOP-8MOGHIA\simon` |
| 21:12 to 21:17 | privileges, network connections, processes (including the analyst's Wireshark) |
| ~21:28 | tries to rename the implant to `C:\Windows\System32\dwm.exe`: access denied |
| 21:29 to 21:31 | keylogger: `netsh advfirewall set allprofiles state off`, a Notepad reminder "mettre à jour l'exécutable sur aquaterv.trv", a failed `ssh admin@10.10.10.50` |
| ~21:36 | keylogger: `schtasks /create /tn "MicrosoftUpdate" ... /sc minute /mo 4 /ru SYSTEM /rl HIGHEST /f` |
| 21:37 | keylogger: browses to `http://10.10.10.50:5000` and logs in as `aquaterv-admin` |
| 21:52 to 21:56 | on `/admin` of *AquaCtrl, plateforme de gestion des centrales d'eau*, uploads a file: the list goes from `[aqua.exe, smss.exe]` to `[aqua.exe, aquactrl.exe, smss.exe]` |

The keylogger caught the password in clear. Mr. Host's flag is `username_password_filename`: `aquaterv-admin`, that password, and `aquactrl.exe`.

## 8. Secret Echo

> Déchiffrez le traffic et trouver le flag.

This is the decryption above. We searched all the decrypted messages, both directions, both keys and all encoders, before and after gzip, for `HLB`, `HLB2026` and the base64 of `HLB2026`: nothing. Our notes list two leads left at that point: very short protobuf messages filtered out by our "printable strings of 5 characters or more" extraction (Sliver's `Ping` message has a single integer `Nonce` field, which would fit the name "Echo"), and the cleartext HTTP traffic to `10.10.10.50:5000`. The challenge was solved, but our notes don't keep the final step or the flag, so we stop here.

## 9. Deep Layer

The last questions come with an archive of the AquaTerv server (SHA-256 `33c4ddc7…`). The flag format is `username1_username2_binaire`:

- the administration account on the server, the one used to connect, is `adminterv`;
- the privileged account the attacker added is `varelia`, the name of the attacking nation in the scenario;
- the persistence is a systemd service, `aquaterv-update.service`, that runs `/root/aquaterv-update` as root with `Restart=always`, so systemd starts it again whenever it stops.

## 10. Tic Tac Backdoor

This question is about a second compromised machine, with its own evidence. We have no notes on how it was solved, so it isn't covered here.
