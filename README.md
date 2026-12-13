# SCR_docs

Documentation for Scrinium: every command, and how to write your own tool and
publish it in `SCR_index`.

Scrinium sorts a download folder into category folders. It ships as a small
window *and* as a full console program: everything the window can do can also
be done from a terminal, without opening any window.

- [Quick start](#quick-start)
- [Where things are stored](#where-things-are-stored)
- [The big command table](#the-big-command-table)
- [Exit codes and `--json`](#exit-codes-and---json)
- [Step by step: write your own tool](#step-by-step-write-your-own-tool)
- [Step by step: publish it in SCR_index](#step-by-step-publish-it-in-scr_index)
- [Checklist before you publish](#checklist-before-you-publish)

---

## Quick start

```console
$ scrinium --dry-run                 # what would happen, nothing is moved
$ scrinium --once                    # sort once
$ scrinium --history                 # what the last runs did
$ scrinium --undo 20261213-101500-abc  # take one run back
$ scrinium --stats                   # lifetime numbers
$ scrinium catalog install downloadsorter
$ scrinium tool downloadsorter start
```

`scrinium` without arguments sorts once, like `--once`.

---

## Where things are stored

| Path | Holds |
| --- | --- |
| `~/.config/scrinium/config.json` | settings file, shared by window and console |
| `~/.config/scrinium/tools/<id>/` | installed tools |
| `~/.config/scrinium/history.json` | runs, used by `--undo` and `--history` |
| `~/.config/scrinium/cache/` | downloaded packages |
| `~/Scrinium/` | old location, only read once to adopt old runs |
| `SCR_index/catalog.json` | the public list of installable tools (online) |

`$XDG_CONFIG_HOME` is respected, so `XDG_CONFIG_HOME=/tmp/try scrinium config show`
works on a throwaway file.

---

## The big command table

### Sorting (top-level flags)

| Command | What it does | Example |
| --- | --- | --- |
| `scrinium` | sort once, using the saved settings | `scrinium` |
| `--once` | same thing, explicit | `scrinium --once` |
| `--dry-run` | show the plan, move nothing | `scrinium --dry-run` |
| `--source DIR`, `-s DIR` | use another download folder for this run | `scrinium -s ~/tmp/inbox` |
| `--lang de\|en` | message language for this run | `scrinium --lang en` |
| `--min-age SEC` | only move files older than SEC seconds | `scrinium --min-age 300` |
| `--recursive` | also sort files in subfolders | `scrinium --recursive` |
| `--collide POLICY` | what to do when the target name is taken: `skip`, `rename` or `replace` | `scrinium --collide skip` |
| `--category KEY`, `-c KEY` | only this category, repeatable | `scrinium -c image -c video` |
| `--json` | machine readable output | `scrinium --dry-run --json` |
| `--history` | list the last 20 runs and exit | `scrinium --history` |
| `--undo RUN_ID` | undo one run and exit | `scrinium --undo 20261213-101500-abc` |
| `--stats` | lifetime statistics and exit | `scrinium --stats` |
| `--check-update` | ask GitHub for a newer Scrinium and exit | `scrinium --check-update` |
| `--version`, `-V` | print the version and exit | `scrinium -V` |
| `--help`, `-h` | list all flags | `scrinium --help` |

### `scrinium config` — settings

| Command | What it does | Example |
| --- | --- | --- |
| `config` / `config show` | print the current settings and the file used | `scrinium config show` |
| `config show --json` | the same as one JSON object | `scrinium config show --json` |
| `config set KEY=VALUE…` | write one or more settings | `scrinium config set language=en downloads_min_age=60` |
| `config path` | print the path of `config.json` | `scrinium config path` |

Editable keys for `config set`:

| Key | Type | Meaning |
| --- | --- | --- |
| `language` | `de` or `en` | message language |
| `downloads_folder` | path | the folder that gets sorted |
| `downloads_interval` | number | minutes between automatic runs |
| `downloads_on_new_files` | `true` / `false` | run when new files arrive |
| `downloads_min_age` | number | seconds a file must be untouched |
| `downloads_auto_apply` | `true` / `false` | move without asking |

`rules`, `own_tools` and `tools_enabled` are *not* editable here; they have
their own commands (see below) and `config set` says so with exit code 2.

### `scrinium rules` — custom extensions

| Command | What it does | Example |
| --- | --- | --- |
| `rules` / `rules list` | list your own extension rules | `scrinium rules` |
| `rules add KIND VALUE [TARGET]` | add a rule, `TARGET` defaults to `other` | `scrinium rules add ext pdf doc` |
| `rules remove KIND VALUE` | delete a rule | `scrinium rules remove ext pdf` |
| `rules targets` | list every valid target key | `scrinium rules targets` |

`KIND` is `ext` (a file extension, with or without the dot) or `pattern` (a glob like `*.zip` or `project_*`). `TARGET` must be one of
`image, video, music, audio, doc, sheet, slides, book, archive, disk, app,
code, font, design, model3d, game, other, !skip`. `!skip` means *leave this
file alone*. An unknown target exits with code 2 and prints the list, so a typo
never writes a broken rule.

### `scrinium tools` — installed tools

| Command | What it does | Example |
| --- | --- | --- |
| `tools` / `tools list` | list installed tools and whether they are on | `scrinium tools list` |
| `tools list --json` | the same as JSON | `scrinium tools list --json` |
| `tools install PATH` | install a local `.tool` package | `scrinium tools install ./mytool.tool` |
| `tools pack FOLDER [--out FILE] [--version X]` | build a `.tool` package from a folder | `scrinium tools pack ./mytool --version 1.0.0` |
| `tools enable ID` | turn a tool on | `scrinium tools enable downloadsorter` |
| `tools disable ID` | turn a tool off, files stay | `scrinium tools disable downloadsorter` |
| `tools remove ID [--purge]` | uninstall, `--purge` deletes the folder too | `scrinium tools remove downloadsorter --purge` |

### `scrinium catalog` — the online list

| Command | What it does | Example |
| --- | --- | --- |
| `catalog` / `catalog --json` | list the tools published in `SCR_index` | `scrinium catalog` |
| `catalog install ID` | download, check and install a published tool | `scrinium catalog install downloadsorter` |
| `catalog install ID` on an installed tool | refuses with `already_installed`, exit 1; remove it first to update | `scrinium tools remove downloadsorter && scrinium catalog install downloadsorter` |

`catalog` needs internet. When it cannot reach GitHub it exits with code 1 and
prints the reason on stderr.

### `scrinium tool` — run a tool

| Command | What it does | Example |
| --- | --- | --- |
| `tool ID ACTION [ARGS…]` | call any function of a tool by name | `scrinium tool downloadsorter check` |
| `tool ID start` | run the tool's main action | `scrinium tool downloadsorter start` |
| `tool ID preview` | ask the tool what it would do | `scrinium tool downloadsorter preview` |
| `tool ID history [N]` | the tool's own run list | `scrinium tool downloadsorter history 5` |
| `tool ID undo RUN_ID` | undo one of the tool's runs | `scrinium tool downloadsorter undo 20261213-101500-abc` |
| `tool ID ACTION --json` | raw result as JSON | `scrinium tool downloadsorter check --json` |

`ACTION` is literally the name of a function inside the tool, so every command
a tool author writes is reachable from the console without any registry. The
old German name `starte` still works as an alias for `start`.

Real output:

```console
$ scrinium tools list
    on   downloadsorter       downloadsorter               user
$ scrinium tool downloadsorter check
ok
$ scrinium tools disable downloadsorter
downloadsorter disabled
```

---

## Exit codes and `--json`

| Code | Meaning |
| --- | --- |
| `0` | fine, nothing failed |
| `1` | the action failed: offline, download broken, tool returned an error |
| `2` | the input is wrong: unknown field or target, missing argument, folder does not exist |
| `130` | stopped with Ctrl-C |

Every subcommand takes `--json`; the table output becomes a JSON object or
array and nothing else is printed to stdout. Errors always go to stderr, so
`scrinium tools list --json | jq` stays parseable.

---

## Step by step: write your own tool

A tool is a folder. Three things matter: `tool.json` (the name tag),
`__init__.py` (the code) and a `start()` function (the button Scrinium presses).

### 1. Create the folder

```console
$ mkdir -p ~/Dokumente/GitHub/mytool
$ cd ~/Dokumente/GitHub/mytool
```

Keep the folder name lowercase without spaces: it becomes the tool id and the
name of the installed folder.

### 2. Write `tool.json`

```json
{
  "id": "mytool",
  "name": "My Tool",
  "version": "1.0.0",
  "author": "Your Name",
  "source": "https://github.com/YourName/mytool"
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | unique, lowercase, no spaces; the installed folder is named after it |
| `name` | yes | shown in the window and in `scrinium tools list` |
| `version` | yes | `major.minor.patch`; a newer number replaces an older install |
| `author` | no | shown in the tool's about line |
| `source` | no | where the tool comes from; helps users find the code |
| `beta` | no | `true` marks the tool as unfinished |

### 3. Write `__init__.py`

The smallest tool that works:

```python
NAME = "My Tool"


def check() -> tuple:
    return True, ""


def start() -> dict:
    return {
        "text": "My Tool ran and did nothing.",
        "actions": [],
        "data": {},
    }
```

`NAME` is what the window shows. `start()` is the function Scrinium calls when
someone presses the tool's button. `check()` is optional: return
`(True, "")` when the tool can run, `(False, "why not")` when it cannot.

### 4. Know the return format

`start()`, `preview()` and every other action return a dict:

| Key | Type | Meaning |
| --- | --- | --- |
| `text` | string | **required**, one sentence for the user |
| `actions` | list of `(label, run_id)` | optional buttons for the result |
| `data` | dict | optional, free for your own use |
| `error` | bool | `true` when the action failed |

If `text` is missing or empty, Scrinium rejects the result with *"tool returned
no text"* – that is the one mistake every first tool makes.

### 5. Add the optional functions

You do not have to implement any of these. If a function exists, Scrinium uses
it; if not, the button stays away.

| Function | Purpose |
| --- | --- |
| `check() -> (bool, str)` | can the tool run right now? |
| `start() -> dict` | do the work |
| `preview() -> dict` | describe what `start()` would do, change nothing |
| `history(limit=20) -> list` | your own run list |
| `undo(run_id) -> dict` | take one run back |
| `categories() -> list` | category keys your tool adds |
| `run_action(run_id) -> dict` | run a stored action from a previous result |

Keep helpers in a subfolder (`mytool/logic/`) so `__init__.py` stays readable.

### 6. Write texts once, in two languages

Look how the shipped tool does it, then copy the idea:

```python
# mytool/texts.py
TEXTS = {
    "en": {"done": "Moved {count} files."},
    "de": {"done": "{count} Dateien verschoben."},
}


def say(key: str, **tokens) -> str:
    lang = "en"
    try:
        from scrinium import settings
        lang = settings.Settings.load().language or "en"
    except Exception:
        pass
    table = TEXTS.get(lang, TEXTS["en"])
    return table.get(key, TEXTS["en"].get(key, key)).format(**tokens)
```

```python
# mytool/__init__.py
from .texts import say


def start() -> dict:
    return {"text": say("done", count=3), "actions": [], "data": {}}
```

German belongs only in those text tables – never in function names, keys or
comments. If you skip the translation entirely and hard-code English, the tool
still works.

### 7. Pack it

```console
$ cd ~/Dokumente/GitHub
$ scrinium tools pack ./mytool --out ./mytool.tool
packed mytool 1.0.0 to /home/you/Dokumente/GitHub/mytool.tool
```

`--out` is optional; without it the package lands next to you in the current
folder. `--version` overrides the version from `tool.json` – useful for a quick
test, dangerous for a release.

A package is a zip with exactly these parts:

| Inside the package | Meaning |
| --- | --- |
| `mytool/tool.json` | the manifest, always rewritten on pack |
| `mytool/**/*.py` | your code |
| `mytool/**/*.json .md .txt .svg .png .ico .csv` | data and images that come along |

Anything else is refused at install time. `.pyc`, `__pycache__` and
`__MACOSX` are dropped automatically. The finished file must stay below 8 MB.

### 8. Test it locally

```console
$ scrinium tools install ./mytool.tool
installed mytool 1.0.0 from /home/you/Dokumente/GitHub/mytool.tool
$ scrinium tools list
    on   mytool               My Tool                      user
$ scrinium tool mytool check
ok
$ scrinium tool mytool start
My Tool ran and did nothing.
```

Do not believe the window alone – `scrinium tool mytool <action>` shows exactly
what the function returned, including the error text and the exit code.

### 9. Iterate

```console
$ scrinium tools remove mytool --purge   # throw the old copy away
$ scrinium tools pack ./mytool --version 1.0.1
$ scrinium tools install ./mytool.tool
```

Without `--purge` the folder stays and the install refuses with
`already_installed` – that is the safe default, not an error.

---

## Step by step: publish it in SCR_index

`SCR_index` is nothing more than a repository with one file:
`catalog.json`. Every tool in it is one entry together with a GitHub release
that carries the `.tool` file.

### 1. Put the tool in its own repository

One tool, one repository, so the release asset has a stable home:

```console
$ cd ~/Dokumente/GitHub/mytool
$ git init
$ git add .
$ git commit -m "tool: first version"
$ export PATH=$HOME/.local/bin:$PATH
$ gh auth setup-git
$ gh repo create YourName/mytool --public --source=. --push
```

### 2. Build the release file

```console
$ scrinium tools pack ./mytool --out ./dist/mytool.tool --version 1.0.0
```

The asset name must be `<id>.tool`. Scrinium builds the download link from
`repo`, the tag and the asset name – a renamed asset breaks every install.

### 3. Create the release

```console
$ gh release create v1.0.0 ./dist/mytool.tool \
    --title "mytool 1.0.0" \
    --notes "First release."
```

The tag is `v` + the version, because Scrinium downloads from
`https://github.com/<repo>/releases/download/v<version>/<id>.tool`.

Check the link in a browser once. If it downloads, the entry will work.

### 4. Add one entry to `SCR_index/catalog.json`

```console
$ cd ~/Dokumente/GitHub/SCR_index
$ git pull
```

```json
{
  "schema": 1,
  "tools": [
    {
      "id": "mytool",
      "name": "My Tool",
      "version": "1.0.0",
      "description": "One sentence about what it does.",
      "author": "Your Name",
      "repo": "YourName/mytool",
      "asset": "mytool.tool"
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | must match the id inside `tool.json` |
| `name` | yes | shown in `scrinium catalog` |
| `version` | yes | must match the release tag |
| `description` | no | one sentence, shown in the list |
| `author` | no | your name |
| `repo` | yes | `owner/repository` on GitHub |
| `asset` | yes | file name of the release asset |

Add your entry to the existing `tools` array, do not replace the others.

### 5. Open a pull request

```console
$ git checkout -b tool/mytool
$ git add catalog.json
$ git commit -m "catalog: add mytool"
$ git push -u origin tool/mytool
$ gh pr create --title "catalog: add mytool" --body "New tool, release v1.0.0 is up."
```

### 6. Check the result as a user

Before you tell anybody, install your own tool the way a stranger would:

```console
$ scrinium catalog
     mytool               1.0.0    My Tool
$ scrinium catalog install mytool
installed mytool 1.0.0 from https://github.com/YourName/mytool/releases/download/v1.0.0/mytool.tool
$ scrinium tool mytool start
```

If that works on a clean machine, the publication is done.

### 7. Ship updates

1. Bump `version` in `tool.json`.
2. Build the package with the same version.
3. `gh release create v1.0.1 ./dist/mytool.tool …`
4. Change `version` in `catalog.json`, open a new pull request.

Never edit an existing release asset in place: users compare versions, and a
changed file under an old tag looks like a broken download.

---

## Checklist before you publish

- [ ] `tool.json` has `id`, `name`, `version`; `id` is lowercase without spaces.
- [ ] `__init__.py` defines `NAME` and `start()`.
- [ ] `start()` always returns a dict with a non-empty `text`.
- [ ] `check()` returns `(False, "why")` instead of raising an exception.
- [ ] No absolute paths, no writes outside the user's folder, no network unless the tool needs it.
- [ ] Only allowed file types inside the folder (`.py .json .md .txt .svg .png .ico .csv`).
- [ ] Package below 8 MB.
- [ ] Tested with `scrinium tools install`, `scrinium tool <id> start` and `scrinium tools remove`.
- [ ] Release asset is named `<id>.tool` and the tag is `v<version>`.
- [ ] `catalog.json` entry matches id and version exactly.

---

## License

GNU Affero General Public License v3.0, see [LICENSE](LICENSE).
