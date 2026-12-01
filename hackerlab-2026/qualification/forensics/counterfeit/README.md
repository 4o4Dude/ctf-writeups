# Counterfeit

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Points | 70 (47 solves) |
| Flag | `HLB2026{...}` (a SHA-256) |

> Pour lier formellement le fichier retrouvé sur le téléphone au dossier publié, il faut l'identifier par son empreinte cryptographique.
>
> Quels est le hash SHA-256 du document reçu ?

Fourth question of *GhostWriter*. The document is the note found in [Arrival](../arrival/):

```text
data/media/0/Download/Note-interne_VARELCORP_confidentiel.docx
```

The only trap is changing the evidence while measuring it. So we never extracted the file to disk: `tar -O` sends an archive member to standard output, and we hashed that stream directly:

```sh
tar -xOzf temoin_data.tar.gz \
  data/media/0/Download/Note-interne_VARELCORP_confidentiel.docx \
  | sha256sum
# 1b1d18f9ce1e78a2…
```

- `-x` extracts, `-O` writes to stdout instead of a file, `-z` decompresses gzip, `-f` names the archive.

We listed the archive first to make sure only one member has that path. The file is 6,580 bytes, and the hash came out the same with `openssl dgst -sha256`. The full 64-character hash is the flag.
