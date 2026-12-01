# Vantage

| | |
|---|---|
| Event | HackerLab 2026, qualifiers |
| Category | infra |
| Points | 200 (39 solves) |
| Flag | `HLB2026{...}` |

> Une requête `GET /` sur le site doit renvoyer, **hash pour hash**, le contenu exact de `seized.html`. Le flag s'affiche alors directement sur la page de saisie.
>
> `seized.html` — SHA-1 : `f7423687538f27060e72ee49fb184a57dd96225d`

The goal is unusual: no file to read, but a page to **replace**. The site's home page must become byte for byte identical to the `seized.html` file we're given, a "this site has been seized" banner. When the server sees the match, it shows the flag.

## 1. The admin console

The login form accepted the default admin password:

```text
POST /login.php
username=admin&password=vantage_admin_internal_pw
```

The admin console then gives an API key for the `/admin/*` routes.

## 2. SQL injection in the admin search

`/admin/search.php` puts our search term straight into an `ILIKE` query. A `UNION` lets us return our own rows. The first column must be convertible to an integer, so we fill it with `0`:

```text
q=%' UNION SELECT 0,<column 2>,<column 3>-- -
```

- `%'` closes the `ILIKE '%...%'` pattern.
- `-- -` comments out the rest of the original query.

The database is PostgreSQL, and the application connects as `postgres`, the superuser. The query is a prepared statement, so stacked queries (`; UPDATE ...`) don't work. But superuser functions can be called inside a `SELECT`, and several of them touch the file system:

| Function | What it does |
|---|---|
| `pg_read_file(path)` | reads a file on the database server |
| `lo_create`, `lo_put` | create a "large object" and write bytes into it |
| `lo_export(oid, path)` | writes a large object to a file |
| `pg_reload_conf()` | reloads the server configuration |

So we can read and write files, but only **in the database container**.

## 3. Why we can't just edit the page

The web server runs in another container. We can't touch its PHP files. What we can change is the data: the home page is a row in a `pages` table, and its `body` column is what `GET /` returns.

That needs an `UPDATE`, and the injection only gives us a `SELECT`. So we went one step further and got code running inside PostgreSQL itself.

## 4. A library loaded by every new connection

PostgreSQL has a setting, `session_preload_libraries`, that lists shared libraries to load at the start of **every new connection**. Settings can be written to `postgresql.auto.conf` in the data directory, and `pg_reload_conf()` applies them.

With `lo_put` and `lo_export`, we dropped three files in the database container:

1. the content of `seized.html`, as `/tmp/seized.html`;
2. a small shared library, `/tmp/evil`, with a **constructor**, a function the system runs as soon as the library is loaded;
3. a `postgresql.auto.conf` with `session_preload_libraries = '/tmp/evil'`.

Then we called `pg_reload_conf()`.

When the next connection opens, PostgreSQL loads the library and the constructor runs. It does two things:

- it rewrites the configuration back without the preload, so later connections don't load it again and the instance keeps working;
- it runs the update we couldn't run through the injection:

```sql
UPDATE pages
SET body = pg_read_file('/tmp/seized.html')
WHERE slug = 'home';
```

Reading the body back from the file we wrote keeps every byte exactly as in `seized.html`, which matters for a SHA-1 comparison.

## 5. Triggering it

One more HTTP request to the site makes PHP open a new database connection. That connection loads the library, the home page is replaced, and the next `GET /` returns `seized.html`, hash for hash. The flag appears on the seizure page.
