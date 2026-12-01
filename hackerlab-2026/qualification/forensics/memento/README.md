# Memento

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | forensics |
| Points | 70 (47 solves) |
| Flag | `HLB2026{...}` (a timestamp) |

> Une photo est jointe au dossier, présentée comme une prise de vue récente du site. Elle n'est pas ce qu'elle prétend. Une trace d'un autre moment y subsiste, à un seul endroit de ses métadonnées, absente de l'image telle qu'elle s'affiche.
>
> Quel horodatage est incrusté dans cette trace ?

Third question of *GhostWriter*. The challenge has no file of its own: the photo is in the phone extraction from [Arrival](../arrival/).

## Finding the photo

The archive holds 18 JPEG images. Rather than look at each one, we compared their metadata, looking for something only one of them has. The difference was in **IFD1**.

A JPEG's EXIF metadata is organised in blocks called IFDs. IFD0 describes the main image. IFD1 is optional and holds a small **thumbnail**, a reduced copy of the picture that file managers show in previews. Only one photo has an IFD1:

```text
data/media/0/DCIM/Camera/IMG_20260709_1407.jpg
```

## Two versions of the same image

ExifTool extracts the thumbnail:

```sh
exiftool -b -ThumbnailImage IMG_20260709_1407.jpg > thumbnail.jpg
```

`-b` writes the raw binary value, here a complete little JPEG.

- The main image, 1600 by 1200 pixels, shows a warehouse, with no date on it.
- The thumbnail, 320 by 240 pixels, shows the same scene with a timestamp printed in the pixels: **2025-11-23 08:41:07**.

The main image's metadata says something else: it was taken on 9 July 2026 at 14:07:33 (+02:00), and the `Software` field says `GIMP 2.10.36`.

## What it means

The main image was edited (GIMP) and carries a recent date, but its old thumbnail stayed in IFD1, still showing the scene with its original date. That's the "trace of another moment" that isn't visible in the displayed image, and its timestamp is the flag.
