# Shutter Island

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Challenges | 5 of the questions after [Dead Drop](../../osint/dead-drop/), from Under the Root (500 points, 59 solves) to Exfil (70 points, 54 solves) |
| Flags | `HLB2026{...}` |

The rest of the mission that starts with [Dead Drop](../../osint/dead-drop/): data stolen from AquaTerv, the water utility. It goes through three machines: the workstation of an employee, Jon Varek (Windows user `Zenith`), the DNS server that sent him to a fake site, and the AquaWatch web server that let the attacker in.

| Question | Challenge | Section |
|---|---|---|
| 4 | Under the Root | [link](#under-the-root-a-script-that-never-touched-the-disk) |
| 5 | The Man Who Wasn't There | [link](#the-man-who-wasnt-there-the-poisoned-copy-button) |
| 10 | Oh My DNS | [link](#oh-my-dns-the-dns-server) |
| 11, 12 | AquaWatch is Down, Exfil | [link](#aquawatch-how-the-attacker-got-in) |

`192.168.222.0/24` is the lab's internal network. One public address in the evidence is masked.

## The workstation

The image is an EWF set (`dump.E01` to `E14`) of Jon Varek's Windows machine, `DESKTOP-D0NSMDE`, mounted read-only:

```bash
ewfmount dump.E01 /mnt/ewf
mount -o loop,ro /mnt/ewf/ewf1 /mnt/windows
```

There is no memory image, no hibernation file, and the Linux `ntfs3` driver hides the USN journal and alternate data streams. What's left for anything "fileless" is `pagefile.sys` (6.4 GB), the MFT and the registry hives.

### Under the Root: a script that never touched the disk

A sweep of the MFT for scripts finds one, `C:\Users\Zenith\windows-network-diagnostic.ps1`. It's a decoy, a real diagnostic tool, and submitting it was rejected.

The Chrome history shows seven visits to an internal-looking portal, `updates.centrale.local`, with no download. The page bodies are in Chrome's disk cache, but **gzip-compressed**, so `strings` and `grep` see nothing. We carved every gzip stream by its magic bytes and inflated it:

```python
import zlib, re, glob
pat = re.compile(rb'\x1f\x8b\x08')
for f in glob.glob('/mnt/windows/Users/Zenith/AppData/Local/Google/Chrome/User Data/Default/Cache/Cache_Data/*'):
    d = open(f, 'rb').read()
    for m in pat.finditer(d):
        try:
            dec = zlib.decompressobj(31).decompress(d[m.start():m.start()+400000])
        except Exception:
            continue
        if b'Mises' in dec and b'Centrale' in dec:
            open('page_%d.html' % m.start(), 'wb').write(dec)
```

`decompressobj(31)` means "gzip header, maximum window". It gave four versions of the portal page, an "Update Manager" for a power plant, with commands to copy. Two versions are poisoned: they add an invisible `IEX` line that downloads and runs `update-helper.ps1`. PowerShell's history file keeps a single line, `Get-WindowsUpdate`: the last *visible* line of the pasted block. The flag is the script name.

### The Man Who Wasn't There: the poisoned copy button

The two clean versions of the page call `copyCode` 27 times and `copyPoisoned` never. In the poisoned ones, one card's copy button calls `copyPoisoned`, which appends the hidden line to what goes in the clipboard. Jon pasted it into PowerShell himself.

Searching the pagefile for `function Verb-Noun` also finds names like `Run-RemoteScript` or `Hide-Console`. They come from Windows Defender's signature database paged into memory, not from the attack.

## Oh My DNS: the DNS server

The fake portal was reached because the DNS server answered for `updates.centrale.local` with the attacker's address. On the live DNS instance, the first commands on the instance failed with `fork: Resource temporarily unavailable`: the attacker's processes had filled the container's limit of 128 PIDs. Listing `/proc` directly showed many MOTD and `curl` processes. Once those were stopped, we found:

| Mechanism | What it does |
|---|---|
| `/etc/dnsmasq.d/centrale.conf` | the DNS redirection |
| `/etc/update-motd.d/99-system-health` | runs at each login, decodes `203.0.113.99` from hex bytes, starts a root beacon on port 8443 |
| `/etc/cron.d/sysstat-collect` | the same beacon every 15 minutes |
| account `svc_update` | created on 15 and 16 July, passwordless sudo, SSH key, used from `203.0.113.42` |
| `/home/water_technician/.vim/plugin/defaults.vim` | loads `.vim/.vibindings`, which copies every saved file to `/dev/shm/.editor_swap`: a keylogger for Vim |
| `/tmp/.c` | a loop that reports the `liblzma` version to the C2's `/api/drop` every 15 minutes |

One trap: `/tmp/.c` makes `liblzma` look backdoored, with a `5.6.1` version next to the normal `5.4.1` (5.6.1 is the version of the real 2024 xz backdoor). But the two library files have exactly the same SHA-256. The library is legitimate and shouldn't be deleted.

For Oh My DNS, the initial access was the account `water_technician`, logged in from `203.0.113.42` on 15/07/2026 at 14:15:07 GMT+1, and the keylogger is `.vibindings`.

## AquaWatch: how the attacker got in

The only server reachable from the internet with a way to the DNS server is AquaWatch, a site where field staff report incidents with photos. Its logs tell the story of 15 July 2026 (times UTC):

| Time | Event |
|---|---|
| before 09:47 | `203.0.113.42` explores the site (AquaWatch is Down: that's the attacker's IP) |
| 09:47:31 and 09:52:18 | two reports with a PNG attached: `IMG_20260810_094731.png` as "M. Dossou", `photo_compteur_nord.png` as "A. Koura" |
| 10:07 to 11:05 | SSH session as `water_technician` from `203.0.113.42` |
| 10:30:44 | `/opt/report-processor/config.yml` modified |
| 10:32:01 | a root job starts `process_reports.sh` |
| 10:32:02 | the injected command runs as root |
| 10:40:25 | key added to `/home/water_technician/.ssh/authorized_keys` |
| 11:02:45 | an archive is sent to `203.0.113.99:8443`, then `auth.log` and the shell history are cleaned |

- **Exfil**: the PNGs exploit **CVE-2022-44268**, a bug in ImageMagick: a PNG with a `tEXt` chunk named `profile` makes ImageMagick embed the content of the named file into the image it produces. The attacker read `/etc/passwd` and an AquaWatch configuration with credentials this way.

With those credentials the attacker opened SSH as `water_technician`. Then `config.yml` turned out writable by the technical account's group, and the root job runs whatever is in its `post_command` field: that's how the attacker became root.
