# Barton Fink

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Points | 70 (47 solves) |
| Flag | `HLB2026{...}` (a UTC timestamp) |

> VARELCORP soutient que Vess a fabriqué le document sur son propre appareil. L'historique d'usage des applications, lui, ne raconte pas la même histoire. On cherche le premier contact entre le téléphone et une suite bureautique.
>
> À quelle date et heure la suite bureautique a-t-elle été lancée pour la première fois ?

Second question of *GhostWriter*, on the same phone extraction as [Arrival](../arrival/). If Vess wrote the note on this phone, he needed an office suite before the note existed. The film *Barton Fink* is about a writer who can't write.

## The office suite

The only office suite installed is LibreOffice, package `org.documentfoundation.libreoffice`. Android records when each app comes to the foreground in **UsageStats**:

```text
data/system_ce/0/usagestats/
```

The `version` file says the format is protobuf, version 5. The files don't store package names in each event, but numeric IDs. The `mappings` file gives the table: ID `105` is LibreOffice, with its main activity `org.libreoffice.ui.LibreOfficeUIActivity`.

## Decoding the usage events

Daily intervals are named after the start of the day in milliseconds since 1970, and events inside store an offset from that start. Without the `.proto` schema, `protoc --decode_raw` still prints the fields as numbers:

```sh
protoc --decode_raw < <daily file 1783641600000>
```

In the interval for 10 July 2026, the first `ACTIVITY_RESUMED` event for package 105 has an offset of 33,300,000 ms:

```text
1783641600000 + 33300000 = 1783674900000  ->  2026-07-10 09:15:00 UTC
```

At the same moment, there's also a `STANDBY_BUCKET_CHANGED` event for the package. That one is the system changing the app's priority. `ACTIVITY_RESUMED` is the one that means the app was really on screen.

To be sure the time is UTC, we checked the phone's time zone in `data/property/persistent_properties`:

```text
persist.sys.timezone=GMT
```

## Why it's the first launch

- `packages.xml` records LibreOffice's installation at 09:11:18 UTC, the same morning.
- The file for the previous day (`1783555200000`, 9 July) has no event for package 105.
- That first session goes to the background at 09:23:19, after 8 minutes 19 seconds.
- The next launch only starts at 15:10:00.

LibreOffice was installed and opened for the first time **after** the note arrived at 08:55, and after Joran asked his colleagues how to open DOCX files at 09:04. That's the opposite of VARELCORP's story.

## The flag format

The description announces `HLB2026{AAAA-MM-JJ HH:MM:SS}`, but `2026-07-10 09:15:00` was rejected. The platform accepted the same time **without seconds**: `2026-07-10 09:15`.
