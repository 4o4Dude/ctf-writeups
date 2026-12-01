# Arrival

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Points | 70 (48 solves) |
| Flag | `HLB2026{...}` (a UTC timestamp) |

> La note interne qui accable VARELCORP n'a pas été tapée sur ce téléphone, elle y est arrivée par la messagerie. Avant de savoir qui l'a envoyée, datez précisément son arrivée.
>
> À quelle date et heure UTC le document a-t-il été reçu sur l'appareil ?

First question of the mission *GhostWriter*. A journalist, Joran Vess, published an internal VARELCORP note. The company says he made it up on his own phone. We get an extraction of that phone's `/data` partition, `temoin_data.tar.gz`, and five questions that all use it:

| Question | Challenge |
|---|---|
| 1. when did the document arrive? | [Arrival](../arrival/) |
| 2. when was the office suite first launched? | [Barton Fink](../barton-fink/) |
| 3. what does the photo hide? | [Memento](../memento/) |
| 4. what is the document's hash? | [Counterfeit](../counterfeit/) |
| 5. who sent it? | [Another Man](../another-man/) |

## Checking the evidence first

The challenge gives the archive's SHA-256. We checked it before touching anything:

```sh
sha256sum temoin_data.tar.gz
# f8cf3820447d63103f1309dbf5ef6fcc8e01934684c12e92e8db5fc8e737ce63
```

## The document and the messaging app

The note is in the phone's downloads:

```text
/storage/emulated/0/Download/Note-interne_VARELCORP_confidentiel.docx
```

The messaging app is KiteChat (`im.kitechat.android`). Its data is a SQLite database, `store.db`, with its `store.db-wal` and `store.db-shm` files. But its active tables don't mention the document any more: the media table only lists two unrelated PDFs, and the WAL doesn't contain the file name either. The conversation was deleted.

## A deleted page that survived

SQLite stores a database in fixed-size pages. When rows are deleted, the bytes often stay on disk until the space is reused. Here the database header says it has **24 pages**, but the file holds a 25th one, past the logical end, intact. It contains the deleted conversation, including this incoming message:

```text
[Note-interne_VARELCORP_confidentiel.docx] voila. signe varga, un de leurs inge.
```

("here it is. signed varga, one of their engineers.")

## Three timestamps, two minutes apart

We now had three times for the same document:

| Source | Time (UTC) |
|---|---|
| file modification time (`mtime`) of the `.docx` | 2026-07-10 08:55:00 |
| Android MediaStore, the index of media files: added to `Download` | 2026-07-10 08:55:29 |
| MediaStore `date_modified` | 2026-07-10 08:55:00 |
| the deleted KiteChat message | 2026-07-10 08:57:00 |

Our first answer was the KiteChat message, **08:57:00**: the note "arrived through messaging", so the message time looked like the arrival time. The platform rejected it.

The question is when the document was received **on the device**. The file was written to storage at 08:55:00, and MediaStore indexed it 29 seconds later. The KiteChat message event is recorded two minutes after that. The file's own timestamp was the accepted answer: **2026-07-10 08:55:00**.

The rest of the timeline fits: at 09:04:00, Joran asks the newsroom group how to open recent DOCX files.

One warning for the next questions: opening `store.db` with a normal SQLite client can **destroy** that 25th page. [Another Man](../another-man/) explains what happened to us.
