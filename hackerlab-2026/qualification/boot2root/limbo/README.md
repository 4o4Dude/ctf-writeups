# Limbo

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | boot2root |
| Points | 500 (11 solves) |
| Flag | `HLB2026{...}` |

> Le subconscient brut. Aucune architecture, aucune règle. Seuls ceux qui arrivent jusqu'ici peuvent y enfouir une idée et découvrir un secret.

The last level of *Inception* (see [Le Rêve Lucide](../le-reve-lucide/) for the map). In the film, limbo is raw subconscious, the deepest place you can fall to. Here it's the domain controller of `CORP.C2`. Worth 500 points, and only 11 teams got there, but the last step itself is short: all the work was in the levels above.

## What we brought down from the Totem

[The Totem](../the-totem/) ended with an entry from `toma`'s KeePass vault:

```text
Domain   : CORP.C2
Username : toma
Password : <toma's password>
URL      : smb://dc.corp.c2/killswitch
```

The URL names a SMB share, `killswitch`, on the domain controller.

## Reading the share

The share shows up when listing the server, but anonymous access to it is refused. It has to be opened as `toma`, with the domain given explicitly:

```bash
smbclient //dc.corp.c2/killswitch \
  -U 'CORP/toma%<password>' \
  -c 'ls; get killswitch.flag'
```

- `-U 'DOMAIN/user%password'` sets the domain, the user and the password in one argument.
- `-c` runs SMB commands without opening an interactive prompt: list the share, then download the file.

The share holds a single file, `killswitch.flag`, and it contains the flag. Reading it also confirmed that the password from the vault is accepted by the domain controller.
