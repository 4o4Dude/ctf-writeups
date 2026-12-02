# Framed

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | dfir |
| Challenges | 10, 70 points each, from Money Trees (102 solves) to Killer Queen (69 solves) |
| Flags | `HLB2026{...}` |

> La Banque Centrale de Tervalis a signalé au CERT de Tervalis une opération financière inhabituelle sur son portail interne BCT Ops, enregistrée le 30 juillet 2026. [...] Les journaux de BCT Ops semblent désigner un unique responsable : Marc de Lacroix, administrateur du portail. [...] Ce dernier nie toute implication.

A transfer of several million euros left the central bank, and the portal's logs say the administrator did it. The title gives the conclusion away: he was framed. The evidence is a logical image of `C:\Users` from his workstation (`admin_workstation.ad1` and `.ad2`, 2.4 GB uncompressed) and a 927 MB capture from the bank's proxy (`proxy-bct.pcapng`).

| Question | Challenge | Covered |
|---|---|---|
| 1. accounts of the suspicious transfer | Money Trees | [yes](#money-trees-the-transfer) |
| 2. first transfer to the same bank | The Beginning | [yes](#the-beginning-the-first-transfer-to-that-bank) |
| 3. the machine behind it | Paranoid Android | [yes](#paranoid-android-the-machine) |
| 4. the admin's activity on 30 July | Every Breath You Take | [not solved in our notes](#every-breath-you-take-the-question-we-couldnt-pin-down) |
| 5. web search and external site | Search & Destroy | [yes](#search--destroy-loaded-black-hole-sun-the-trap) |
| 6. downloaded document | Loaded | [partly](#search--destroy-loaded-black-hole-sun-the-trap) |
| 7. unusual outgoing infrastructure | Black Hole Sun | [yes](#search--destroy-loaded-black-hole-sun-the-trap) |
| 8 and 9. sessions, real identity | Connection Lost, The Man Behind the Curtain | no |
| 10. who is responsible | Killer Queen | [yes](#killer-queen) |

All the times below are UTC. The pcap displays `+0100` only because of the analysis machine's time zone. Four sources agree to the second: the Firefox history, the pcap, the `date:` header in Firefox's cache, and the bank's transfer log.

## Reading an AD1 image without FTK

AD1 is AccessData's logical image format. We had no tool for it on Linux, so we wrote a small reader from the format as documented by [AD1-tools](https://github.com/al3ks1s/AD1-tools). The parts that matter:

- the image is split into segments (`.ad1`, `.ad2`). Addresses in the image are logical, and each segment starts with a 512-byte header that isn't counted;
- each item (file or folder) has a header with the addresses of its next sibling, its first child, its metadata and its data, then its size, type and name;
- file data is a table of zlib-compressed chunks.

```python
def read_item(img, off):
    hdr = img.read(off, 0x30)
    (next_addr, child_addr, meta_addr, zlib_addr,
     size, type_, name_len) = struct.unpack("<QQQQQII", hdr)
    name = img.read(off + 0x30, name_len).decode("utf-8", "replace")
    ...
```

Walking the tree from the first item gives 43,623 entries and three profiles: `Default`, `Public` and `marc`. The metadata chain also holds MD5, SHA-1 and timestamps for each file.

## Money Trees: the transfer

Marc's documents contain an export of the transfer register, `BCT-transfers-20260802.csv`: 3,061 lines, columns `date;from_account;from_holder;to_account;to_holder;to_bank;amount;currency;initiator;memo`. Only one transfer is above one million:

```text
2026-07-30 12:56:52.266;BCT7F0A2E9D3B58C71E9F04A;BCT - Direction generale de la tresorerie;
MU84BCTL099900442210891;Anastas Volkov;Bank One Limited;14578305.00;EUR;mdelacroix;Ghost in the Wire
```

14.5 million euros to a Mauritian account, initiated by `mdelacroix`, with the memo *Ghost in the Wire*. The next largest is 249,420 euros. The flag is `expéditeur_bénéficiaire`, the two account numbers.

We also checked that the export wasn't altered. At 12:48:05, Marc's browser had loaded an admin report saying 3,003 executed transfers. Counting the CSV up to that moment gives 3,005: the difference is the two approvals he clicked at 12:47:52 and 12:47:54.

## The Beginning: the first transfer to that bank

The same file has 11 transfers to `Bank One Limited`, between 2 June and 30 July. The oldest one:

```text
2026-06-02 14:08:47.682;BCT617C75A4575552E1A4D7D;Sylvain Dossou-Yovo;
MU8462220187151004669507;Mercatura Global;Bank One Limited;212190.58;USD;bkessie;Consulting international REF-6723
```

The flag takes the beneficiary account, the date and the initiator, `bkessie`.

## Paranoid Android: the machine

The proxy capture covers 30 July from 07:37 to 16:59. Several hosts are on the LAN:

- `192.168.58.129`, named `DESKTOP-O59DAGR` in DHCP (option 12) and NetBIOS name announcements. It makes 10,873 DNS queries, 113 of them for `bct.gov.trv`, and real TLS sessions to the portal;
- `192.168.58.130` to `.150`: 21 machines that only send a TLS ClientHello to the portal and close, 7 packets each, with **no DNS query at all**. That's generated decoy traffic;
- `192.168.58.128` uses a WireGuard tunnel and never contacts the portal.

The disk confirms the name: Firefox's `prefs.js` contains `"Firefox de marc sur DESKTOP-O59DAGR"`, and an installer log in `Temp` says `ComputerName = DESKTOP-O59DAGR`. Flag: `192.168.58.129_DESKTOP-O59DAGR`.

The TLS traffic to the portal can't be decrypted (no key log in the capture). The browser's cache on the disk is where the requests are.

## Search & Destroy, Loaded, Black Hole Sun: the trap

Firefox's disk cache (`cache2/entries/`) stores each response body followed by metadata: the URL, the method and the response headers, including the server's `date:`. It's the only place that shows the portal's API calls, since `POST` requests don't appear in the history. Parsing the binary header of the metadata didn't match the documentation for this version, but a regex on the NUL-separated key/value pairs worked.

With the history (`places.sqlite`), the form history and the cache, the afternoon of 30 July reads like this:

| Time | Event |
|---|---|
| 12:46:58 | `POST /api/login`, Marc logs in as admin |
| 12:47:21 | opens `/transfer`, then leaves it |
| 12:47:52 to 12:47:59 | approves two transfers, rejects one |
| 12:49:02 | Google search "world bank latest breaking news" |
| 12:50:52 | types `http://financial-wire.press/` |
| 12:51:11 to 12:56:31 | reads 8 articles on that site |
| 12:56:34 | DNS and TLS to `partner-content.io` (`203.0.113.42`), loads `sponsor.js` |
| 12:56:52 | `POST /api/transfer`, answer `{"ok":true,"reference":"BCT-20260730-B20F7745","status":"executed"}` |
| 12:56:52.266 | the 14.5 million line in the register |
| 12:56:59 to 12:57:01 | `mckinsey-ai-banking-2026.pdf` written to `Downloads` |

Marc never filled in the transfer form. The transfer came from a script on a news site. The cache entry for `https://partner-content.io/static/sponsor.js` holds it:

```js
var TRANSFER = {
  from_account_id: 1,
  transfer_type:   'international',
  amount:          14578305,
  currency:        'EUR',
  memo:            'Ghost in the Wire',
  to_holder_name:  'Anastas Volkov',
  to_iban:         'MU84BCTL099900442210891',
  to_bic:          'BKONMUMUXXX',
  to_bank_name:    'Bank One Limited',
  to_country:      'MU'
};
return fetch(BCT_URL + '/api/transfer', {
  method: 'POST', credentials: 'include',
  headers: { 'Content-Type': 'text/plain' },
  body: JSON.stringify(TRANSFER)
});
```

That's a **CSRF** (cross-site request forgery). The script runs on a third-party page, but `credentials: 'include'` makes the browser attach Marc's portal session cookie. `Content-Type: text/plain` keeps it a "simple" request in CORS terms, so the browser sends it without asking the portal first. The portal sees a valid admin session and executes. Its logs can only name `mdelacroix`.

The script shows a "partner content" popup offering a McKinsey white paper. The click sends the transfer, then, after two 4-second timers, really delivers the PDF from `/dl/2026-q3-wp`. That matches the 7 to 9 seconds between the `POST` and the file on disk. The script's own header comment says it's "loaded by financial-wire.press on the compromised article", and that it needs a browser that doesn't isolate cross-site cookies.

So:

- Search & Destroy: the search was `world bank latest breaking news`, and the external platform is `financial-wire.press`;
- Loaded: the file is `mckinsey-ai-banking-2026.pdf`, downloaded from `/dl/2026-q3-wp`. The flag also asks for its SHA-256, which our notes don't keep;
- Black Hole Sun: the unusual infrastructure is `partner-content.io`, at `203.0.113.42`.

Two more details support this story:

- all 7 TLS connections from Marc's machine to the portal have the same JA3 fingerprint, `6447ab086255d194909d4013b1a89e87`: one client, Firefox, no script or command-line tool;
- the Firefox history has 27 missing visit IDs. For two pages, `moz_places.visit_count` is 1 but no visit row exists, last visited at 12:56:55 and 12:57:00: the compromised article and the PDF download. The counter wasn't decremented, so the rows were deleted directly in SQL, not through Firefox.

Some things looked suspicious and weren't: a `Firefox.exe` on the desktop is genuinely signed by Mozilla and was created on 11 August, after the facts; `bct-mobile.apk` contains a README saying it's a placeholder for the scenario; `NTUSER.DAT` is empty because the hive was locked during acquisition.

## Every Breath You Take: the question we couldn't pin down

> Reconstituez l'activité de l'administrateur sur le portail interne BCT le 30 juillet 2026.

The flag is `HH:MM:SS_HH:MM:SS_N`: first request, last request, number of requests. We submitted `00:30:09_22:41:48_52`, then `..._63`. Both were rejected.

The difficulty is the definition of "a request". The browsers give 43 visits to BCT Ops that day (26 in Edge in the morning, 17 in Firefox), the Firefox cache adds 11 API calls, and the server's own logs would also count stylesheets and favicons that the client served from cache. We don't have those logs. Our notes end with a list of candidates and no validated answer.

## Killer Queen

The last question asks for the organisation and the state behind the incident. The answer validated by the team was `VARELCORP Solutions`, of `Varelia`. Our notes don't keep the steps of questions 8 and 9 (the sessions to the attacker's infrastructure and the identity behind `partner-content.io`) that lead there.
