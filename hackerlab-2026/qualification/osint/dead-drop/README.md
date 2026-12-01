# Dead Drop

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | osint |
| Points | 200 (67 solves) |
| Flag | `HLB2026{...}` |

> Retrouvez les données qui ont été exfiltrées.

First challenge of the mission *Shutter Island*, about attacks on *AquaTerv*, a water utility. Someone stole data from it, and we have to find where it ended up.

## A post on X

We started by searching the hashtag `#AquaterV` on X. One post talked about a potentially big leak and pointed to the profile `gh0st_s1ph0n`. Its bio held nothing but a long hexadecimal string:

```text
96F84D3EB56CCD93896FEBB9628587265601F3EB77981F1DFDFC4C2744A3C2653881161FF0A0
```

Our first guess was a Session messenger ID. It wasn't. The string is 76 hexadecimal characters long, the length of a **Tox ID**: a public key, a 4-byte anti-spam value and a 2-byte checksum. Adding it in a Tox client worked.

## A bot with a quiz

The Tox contact was a bot called `DarkVolt`. After sending it `START`, it asked five multiple-choice questions. We found the answers by trying, one question at a time:

```text
1 - C
2 - C
3 - C
4 - C
5 - B
```

With all five right, it gave us an onion address:

```text
http://uhf5y6tpzy7uubklzmicrewmufcslvhsh7ckbxdrpypkq6b3nfpszpid.onion/
```

Reaching it needs Tor. Our local proxy was listening on a different port than the one we first configured, which gave us a few confusing errors before it worked.

## A data market with predictable links

The site is a market for stolen data, under the same `gh0st_s1ph0n` name. Some leaks have free samples, others are paid. On 10 August 2026 it listed two AquaTerv samples (`Network Scan Results` and `Employee Directory Extract`), then a SCADA sample the next day.

One technical note on the page gave the game away: the download reference of a file is **the MD5 of its ID**. IDs are small numbers, so the references are easy to compute:

```sh
echo -n 7 | md5sum
# 8f14e45fceea167a5a36dedd4bea2543
```

We computed the MD5 of a few small numbers and requested each reference through Tor with `curl`. Several answered, including an archive that wasn't offered for free:

```text
http://<onion>/files/W1/8f14e45fceea167a5a36dedd4bea2543.zip
```

That's an IDOR: the server hands out a file to anyone who knows its reference, and the references can be computed.

## What was in the archive

The archive (285,306 bytes, SHA-256 `a0185e7f…dd964d`) contains a folder, `projet_averis/`, with 24 files about the water network: spreadsheets, PDFs, Word documents, AutoCAD plans, an internal network diagram and two **EPANET** models. EPANET is the standard software for simulating water distribution networks, so these files describe how the network works.

The network diagram, `Architecture_Reseau_Interne.png`, maps the internal web server `SRV-WEB-INT` (`updates.centrale.local`) and a separate DNS server running `dnsmasq`. Those names come back later in the mission.

The flag was in the EPANET model `projet_averis/Reseau_Eau_EPANET.inp`, at line 70, as a `maintenance_key`.

## What the leak means

Network architecture, hydraulic models, plans and field data are exactly what an attacker needs to understand a water system before targeting it. The data is confirmed to be on this market, and `gh0st_s1ph0n` advertises it and runs the Tox channel that leads there. Who is really behind that name is left for the rest of the mission.
