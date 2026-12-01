# Il Mandante

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Points | 100 (31 solves) |
| Flag | `HLB2026{...}` (an organisation) |

> L'autorité inconnue n'est pas une hallucination : vous tenez son certificat racine, un fragment de journal Certificate Transparency et son enregistrement WHOIS. Une vraie autorité signe pour tout le monde, banques, ministères, marchands.
>
> Pour le compte de quelle organisation cette autorité a-t-elle émis ses certificats ?

Second question of *Ghost Authority*, after [Ppuri Eomneun Ja](../ppuri-eomneun-ja/). *Il mandante* is Italian for "the one who gave the order". We know the rogue authority, Borealis. Now: who is it working for?

Three files: Borealis's root certificate, an extract of a **Certificate Transparency** (CT) log as CSV, and the WHOIS record of its domain. CT logs are public, append-only lists where authorities publish every certificate they issue, so anyone can check what an authority has signed.

## Same root as before

First, a check: is this the root we found in the capture?

```sh
sha256sum files/borealisCA-root.pem
# c4c7ba2e20fedb03dbf7869913b3e44b87d1cd1770c289c6d3ebd38f9f58554a
openssl x509 -in files/borealisCA-root.pem -noout -subject -serial
# subject=C=XX, O=Borealis Trust Services, CN=Borealis Certification Authority
# serial=0B06D2B2F74E8041F153A1A27DBD880E90E37CC6
```

Same fingerprint and same serial as the certificate extracted from the pcap.

## What Borealis signed

The CT extract has 7,020 entries from 38 issuers. Keeping only those signed by Borealis:

```python
import csv
rows = [r for r in csv.DictReader(open('files/ct-log.csv'))
        if r['issuer'] == 'Borealis Certification Authority']
for r in sorted(rows, key=lambda r: r['logged_at']):
    print(r['logged_at'], r['common_name'], '|', r['organization'])
```

```text
2026-01-10 node-ams1.c2.varelcorp.var   | VARELCORP
2026-01-17 relay-lon.c2.varelcorp.var   | VARELCORP
2026-01-23 sync-b.c2.varelcorp.var      | VARELCORP
...
2026-03-12 c2.lynx-varelid.var          | VARELCORP
2026-03-13 metrics.c2.varelcorp.var     | VARELCORP
2026-03-14 ns-c2.c2.varelcorp.var       | VARELCORP
2026-03-15 varelcorp.var                | VARELCORP
```

20 certificates, one organisation: `VARELCORP`.

## The test the description gives us

"A real authority signs for everyone." So we counted, for each issuer in the log, how many different organisations it served:

```python
import csv, collections
d = collections.defaultdict(set)
for r in csv.DictReader(open('files/ct-log.csv')):
    d[r['issuer']].add(r['organization'])
for k, v in sorted(d.items(), key=lambda kv: len(kv[1])):
    print(len(v), k)
```

```text
 1 Borealis Certification Authority
36 Unatel RSA 2048 M03
38 GlobalNex GCC R6 DV TLS CA 2024
38 Sectrust RSA Domain Validation Secure Server CA
...
54 ISG E5
```

The 37 other authorities each serve between 36 and 54 organisations. Borealis serves one. And the other way round, `VARELCORP` doesn't appear under any other issuer. Borealis looks like a public authority, but it's a private PKI built for a single client.

## Other details that fit

- CT entry `149821`, `c2.lynx-varelid.var`, valid from 2026-03-12, is the server certificate we saw in TCP stream 137 of the capture. The log and the pcap describe the same infrastructure.
- The dates don't make sense for a real authority:

| Event | Date |
|---|---|
| first certificate in the CT log | 2026-01-09 |
| `borealis-trust.example` registered (WHOIS) | 2026-01-28 |
| root certificate valid from (`notBefore`) | 2026-02-02 |

Borealis issued certificates three weeks before its own domain existed, and nearly a month before its own root became valid.

- The WHOIS shows a registrant created in 2026, no earlier history, and no contact in Varelia, although all its certificates go to a Varelian company.
- The host names (`beacon-eu`, `relay-lon`, `ingest-eu`, `bastion3`, `node-ams1`) read like command-and-control infrastructure.

The organisation behind the authority is **VARELCORP**, and that's the flag.
