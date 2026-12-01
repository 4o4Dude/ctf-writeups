# Ppuri Eomneun Ja

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Points | 100 (31 solves) |
| Flag | `HLB2026{...}` (the authority's name) |

> Un poste analyste a été placé sous écoute toute une matinée. Des dizaines de sessions TLS, toutes banales, une seule semble suspecte. Son certificat ne chaîne à rien de connu.
>
> Parmi toutes les sessions TLS de la capture, une seule s'appuie sur une autorité que rien ne reconnaît. Quelle est cette autorité ?

First question of the mission *Ghost Authority*. The title is Korean for "the one without roots", and that's the question: a certificate whose chain leads to no known root.

We get two files: `capture-poste.pcap`, a morning of traffic from an analyst's workstation, and `trusted-cas.pem`, the workstation's trust store (5 certificate authorities).

## The method

During a TLS handshake, the server sends its certificate chain in a `Certificate` message, in clear text (up to TLS 1.2). The capture has 336 TCP sessions and 335 `Certificate` messages. So we can list the **issuer** of every server certificate, and look for the one that isn't in the trust store.

A first `strings` on the pcap looking for `HLB2026` found nothing: the flag isn't in the traffic, it's the authority's name.

## Listing the issuers

```sh
tshark -r files/capture-poste.pcap -Y "tls.handshake.type==11" \
       -T fields -e tcp.stream -e x509sat.uTF8String \
  | awk -F'\t' '{split($2,a,","); print a[1]}' | sort | uniq -c | sort -rn
```

- `tls.handshake.type==11` keeps only `Certificate` messages (11 is their type number in the TLS spec).
- `x509sat.uTF8String` extracts the text fields of the certificates. The first one is the issuer's name.

```text
     67 Unatel RSA 2048 M03
     67 Sectrust RSA Domain Validation Secure Server CA
     67 ISG E5
     67 cPortal
     66 GlobalNex GCC R6 DV TLS CA 2024
      1 Borealis Trust Services
```

The first five match the five subjects of the trust store:

```sh
openssl storeutl -noout -text -certs files/trusted-cas.pem | grep "Subject:"
```

The sixth appears **once** in 335 sessions.

## The suspicious session

```sh
tshark -r files/capture-poste.pcap -Y "tcp.stream==137" \
       -T fields -e ip.src -e ip.dst -e tls.handshake.extensions_server_name
```

TCP stream 137 goes from the workstation to `203.0.113.47:443`, with the SNI `c2.lynx-varelid.var`. The SNI is the host name the client asks for, sent in clear before encryption starts. A host name starting with `c2.` already says a lot.

We extracted the two certificates of the chain (`tls.handshake.certificate` gives them in hex, `xxd -r -p` turns them back into binary):

```sh
tshark -r files/capture-poste.pcap -Y "tcp.stream==137 && tls.handshake.type==11" \
       -T fields -e tls.handshake.certificate | tr ',' '\n' \
  | while read h; do echo "$h" | xxd -r -p; done
```

The server certificate:

```text
Subject: C=VR, O=VARELCORP, OU=Engenharia, CN=varelcorp.var,
         emailAddress=mateus.varga@varelcorp.var
Issuer:  C=XX, O=Borealis Trust Services, CN=Borealis Certification Authority
X509v3 Subject Alternative Name:
    DNS:lynx-varelid.var, DNS:c2.lynx-varelid.var,
    DNS:node47.c2.varelcorp.var, DNS:varelcorp.var
```

The authority that signed it:

```text
Subject: C=XX, O=Borealis Trust Services, CN=Borealis Certification Authority
Issuer:  C=XX, O=Borealis Trust Services, CN=Borealis Certification Authority
Validity: Feb  2 06:32:00 2026 GMT -> Feb  2 06:32:00 2029 GMT
Basic Constraints: critical, CA:TRUE
```

Subject and issuer are identical: it's a **self-signed root**. And it isn't in the trust store, so the chain stops there.

## Checking with OpenSSL

```sh
openssl verify -CAfile files/trusted-cas.pem -untrusted cert2.pem cert1.pem
```

```text
error 19 at 1 depth lookup: self-signed certificate in certificate chain
```

- `-CAfile` is what we trust: the workstation's store.
- `-untrusted cert2.pem` gives the intermediate we found, without trusting it.
- Error 19 says the chain ends on a self-signed root that isn't trusted.

The other 334 sessions chain normally to one of the five authorities of the store. The unknown authority is the CN of that root, **Borealis Certification Authority**, and the flag is its name.

The server certificate also names `lynx-varelid.var`, `varelcorp.var` and the country code `VR`, which point to the nation of Varelia. [Il Mandante](../il-mandante/) follows that thread.
