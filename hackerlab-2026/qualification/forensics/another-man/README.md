# Another Man

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Points | 100 (47 solves) |
| Flag | `HLB2026{...}` (a handle) |

> Le document n'a pas été produit par Vess, il l'a reçu. De qui ?
>
> Quel est le handle du contact extérieur qui a transmis le document ?

Last question of *GhostWriter*. In [Arrival](../arrival/) we found the deleted KiteChat message that carried the note, in a SQLite page past the end of the database:

```text
[Note-interne_VARELCORP_confidentiel.docx] voila. signe varga, un de leurs inge.
```

"Varga" is the note's author (Mateus Varga, in the `.docx` metadata), not the person who sent it. We needed the sender.

## Reading the deleted record

A SQLite row starts with a header that gives the type of each column, followed by the values. Decoding the header of the deleted row gave two useful fields:

- `tid=23`: the conversation (thread) the message belongs to;
- `dir=0`: the direction, 0 for incoming.

So the message was received, in thread 23. The message is deleted, but the thread still exists in the active tables, and it says who's on the other side:

```sql
SELECT t.tid, t.peer, p.display
FROM z_threads AS t
JOIN z_peers AS p ON p.handle = t.peer
WHERE t.tid = 23;
```

```text
23|mstrand|mstrand
```

The external contact's handle is `mstrand`, and it's the flag.

## The mistake that wiped our evidence

The first time, we ran that query on the copy of `store.db` we had extracted for Arrival, with a normal `sqlite3` session. Afterwards, the 25th page was gone.

Opening a database in WAL mode lets SQLite run a **checkpoint**: it copies the changes from `store.db-wal` into the database and can resize the file. The page past the logical end was cut off. The evidence we had been reading in Arrival no longer existed in that copy.

So we extracted fresh copies of `store.db`, `store.db-wal` and `store.db-shm` from the archive, and opened the database **read-only and immutable**:

```sh
sha256sum store.db*
sqlite3 'file:store.db?immutable=1' \
  "SELECT t.tid, t.peer, p.display FROM z_threads t
   JOIN z_peers p ON p.handle = t.peer WHERE t.tid = 23;"
sha256sum store.db*
```

`immutable=1` tells SQLite the file can't change: no lock, no WAL processing, no write. The hashes before and after the query were identical.

Keeping the original archive untouched is what let us start again from clean copies.
