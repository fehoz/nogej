# nogej

`depsweep.py` cleans up stale dependency folders (`node_modules`, virtual environments, `target`, `vendor`) in projects you have not touched for a while, to win back disk space.

**Nothing is deleted unless you add `--delete`.** Even then it asks you to type `yes`, unless you also pass `--yes`. Deletion is permanent; no trash can is involved.

## The routine

**1. Look.** Point it at the folder that holds your projects.

```
$ python3 depsweep.py ~/projects
```

```text
    2.4 MB    356d  old-shop/node_modules
  800.0 KB    356d  old-api/.venv
2 stale folder(s), 3.2 MB; 1 recent one(s) left alone
dry run: add --delete to remove them
```

(This run was on a small throwaway tree made for testing.) The columns are size, days since the project last changed, and location. Largest comes first.

**2. Read the list.** Anything you cannot rebuild should not go. A virtual environment with packages you installed by hand, but never wrote down, cannot be recreated from its requirements file.

**3. Delete.** Repeat the command with `--delete`. Answering anything but `yes` prints `nothing deleted` and exits 1.

**4. Rebuild when you return**, with your usual `npm install`, `pip install`, `cargo build` and so on.

## What qualifies

A folder is only considered when a file beside it shows how it was made:

| Folder | Needs one of |
|---|---|
| `node_modules` | `package.json` |
| `.venv`, `venv` | `requirements.txt`, `pyproject.toml`, `Pipfile` |
| `target` | `Cargo.toml`, `pom.xml` |
| `vendor` | `composer.json`, `go.mod`, `Gemfile` |

A `target` directory full of your own files, with none of those next to it, is ignored. So are symlinked dependency folders.

"Stale" means the newest modification time among the project's own files, leaving out dependency folders and version control data, is older than `--days` (default 90).

## Flags

- `--days N`: change the age threshold; `0` lists everything that qualifies
- `--only NAME`: restrict to one folder name, repeatable
- `--delete`: remove what is listed
- `--yes`: skip the question, for scheduled jobs

## Running it unattended

A monthly job could be as short as:

```
python3 depsweep.py /home/me/projects --days 180 --only node_modules --delete --yes
```

Run the same line without `--delete --yes` first and check the list. Once the search reaches a dependency folder it does not look inside it, so packages nested within `node_modules` are removed with their parent and never listed separately.

## Cautions

Age is judged from edits, not use. A service you run daily but have not changed in months will look stale.

`vendor` is sometimes committed on purpose and patched by hand. The tool does not consult git, so use `--only` to leave it out if that applies to you.

Sizes are sums of file lengths in decimal units; the space actually freed can differ, for example where package managers hard-link files.

A folder that cannot be removed is reported, the others are still processed, and the exit status is 1.
