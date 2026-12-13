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
$ scrinium                          # sort the downloads folder once
$ scrinium run dry                  # show what would happen, move nothing
$ scrinium settings                 # every setting and its value
$ scrinium catalog list             # what can be installed, what is on
$ scrinium catalog install downloadsorter   # or its repo name, SCR_downloads
$ scrinium tool downloadsorter      # that tool's settings and commands
$ scrinium run downloadsorter       # run it now
$ scrinium history                  # what the last runs did
$ scrinium undo 20261213-101500-abc # take one run back
$ scrinium commands                 # every command, everything above
```

No window is involved: each of these works in a terminal, over SSH, and without
asking any third-party server for a font or a script. `scrinium` without arguments sorts once, like
`--once`.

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

Every row works in a terminal, offline, without a window. Column output is for
people; add `--json` and the same command prints only JSON for scripts and
agents.

### Sorting and runs

```console
$ scrinium                       sort once, like --once
$ scrinium run                   run every enabled tool
$ scrinium run scr_downloads     run one tool
$ scrinium run dry               show what every enabled tool would do
$ scrinium run dry scr_downloads preview one tool
$ scrinium run scr_downloads limit=5    run with a setting for this run only
$ scrinium run scr_downloads action=u1  press one button the tool offered
```

`run dry` calls the tool's `preview()` when it has one, otherwise `start()`
with `dry=True`. Nothing is moved in a dry run. Settings saved with
`scrinium tool <id>` are applied automatically; settings written on the `run`
line win.

| Command | Does |
| --- | --- |
| `scrinium` / `scrinium --once` | sort the downloads folder once |
| `scrinium --dry-run` | sort nothing, print the plan |
| `scrinium --history` | list finished runs |
| `scrinium --undo <run id>` | put back what one run moved |
| `scrinium --stats` | lifetime counters |
| `scrinium history` / `undo <id>` / `stats` | the same, as subcommands; the labels follow the language setting |
| `scrinium folder` | print the downloads folder |
| `scrinium folder open` | open it in the file manager |
| `scrinium path` | print the config file path |

### `scrinium settings` — the app itself

```console
$ scrinium settings                      show everything
$ scrinium settings theme dark           one value
$ scrinium settings min-age 60 auto on   several at once
$ scrinium settings language=german      key=value works too
$ scrinium settings --json               machine readable
```

```console
$ scrinium settings
  SETTING                 VALUE
  language                de
  theme                   dark
  downloads_folder        /home/you/Downloads
  downloads_interval      30
  downloads_on_new_files  True
  downloads_min_age       30
  downloads_auto_apply    False
  rules                   2
  tools                   1

file  /home/you/.config/scrinium/config.json
```

| Setting | Meaning | Short form |
| --- | --- | --- |
| `language` | `de` or `en` | `lang` |
| `theme` | `system`, `dark` or `light` | — |
| `downloads_folder` | folder to watch and sort | `folder` |
| `downloads_interval` | seconds between scans | `interval` |
| `downloads_on_new_files` | react to new files | `on-new` |
| `downloads_min_age` | ignore files younger than N seconds | `min-age` |
| `downloads_auto_apply` | sort without asking | `auto` |

Bad values are refused before anything is written: `settings theme pink` exits
`2` and touches nothing. `scrinium config show` still works as the old name.

### `scrinium rules` — where files go

A rule sends a file to one **category**, not to a path. Categories are the same
ones the sorter already uses.

```console
$ scrinium rules                                    list the rules
$ scrinium rules add ext .zip archive               every .zip into the archive category
$ scrinium rules add pattern "^invoice" doc         names starting with invoice into doc
$ scrinium rules add ext .zip                       no target: sort the usual way
$ scrinium rules remove ext .zip                    drop one
$ scrinium rules targets                            the categories you may use
```

```console
$ scrinium rules
  KIND     VALUE  GOES TO
  ext      .zip   archive
  pattern  ^inv   doc

$ scrinium rules add ext .pdf doc
added ext .pdf -> doc
$ scrinium rules remove ext .pdf
removed ext .pdf
```

`targets` prints every category plus `!skip`, which leaves the file where it
is. An unknown target is refused with the list of valid ones, so a typo cannot
silently invent a folder.

### `scrinium catalog` — what can be installed

```console
$ scrinium catalog list                  the whole list, merged with what you have
$ scrinium catalog list available        only what is not installed yet
$ scrinium catalog list enabled          one line: Enabled: a, b
$ scrinium catalog list disabled         one line: Disabled: c
$ scrinium catalog install downloadsorter  from the catalogue
$ scrinium catalog install SCR_downloads   the repo name works as well
$ scrinium catalog install ./mytool.tool   from a file you built
$ scrinium catalog enable downloadsorter   switch on
$ scrinium catalog disable downloadsorter  switch off
$ scrinium catalog uninstall downloadsorter        keep the files
$ scrinium catalog uninstall downloadsorter --purge delete them too
$ scrinium catalog desc downloadsorter     one entry in detail
$ scrinium catalog update                refresh the list from the network
$ scrinium catalog cache                 packages kept for offline installs
```

```console
$ scrinium catalog list
  ID                VERSION  STATE      NAME
  downloadsorter    2.0.0    enabled    Downloads-Sortierer
  scr_screenshots   1.2.0    disabled   Screenshots
  scr_backg...      0.4.0    available  Background Randomizer
```

A tool answers to three names, case does not matter: its id
(`downloadsorter`), its repo name (`SCR_downloads`) or the full repo
(`JustinCaseCoding/SCR_downloads`). `install`, `desc`, `enable`, `disable`,
`uninstall`, `tool` and `run` all take any of them, and a name that matches
nothing prints the known ids.

`STATE` is `enabled`, `disabled` (installed but off) or `available` (not
installed). `list enabled` and `list disabled` print exactly one line with the
ids, so they are easy to read in a log.

### `scrinium tool` — one tool, without running it

`tool` only ever changes what a tool *does*, next time it runs. It never
executes the tool's main work; `scrinium run <id>` does that.

```console
$ scrinium tool scr_downloads                        list its settings
$ scrinium tool scr_downloads file='.zip'            change one
$ scrinium tool scr_downloads file='.zip' limit=5    change several
$ scrinium tool scr_downloads clean                  call a command the tool declares
```

```console
$ scrinium tool scr_downloads
scr_downloads

  SETTING  VALUE  TYPE  WHAT IT DOES
  file     .zip   str   extension to collect
  limit    3      int   how many at most

  COMMAND  WHAT IT DOES
  clean    drop the cache

file  /home/you/.config/scrinium/tools/scr_downloads.json
```

The rule for the arguments is simple and the same everywhere:

- a word with `=` is a **setting** (`limit=5`, `file='.zip'`);
- a word without `=` is a **command the tool declares** (`clean`), anything
  else is refused with the list of commands it does have;
- two tool ids on one `run` line is a usage error.

A tool declares both lists itself, so Scrinium can show them without running
any code:

```python
SETTINGS = {"limit": (int, 3, "how many at most")}
COMMANDS = {"clean": (clean, "drop the cache")}
```

### What needs the network, what does not

Installing is a network job: `catalog install <id>` downloads the release file
once and keeps it in `cache/`. Everything else runs on the machine as it is.

| Command | Network |
| --- | --- |
| `catalog install <id>` | yes, downloads the package the first time |
| `catalog install <id>` again | no, the kept package is used |
| `catalog update` | yes; with no network it exits `1` and keeps the old copy |
| `catalog list` | no, uses the copy in `~/.config/scrinium/cache/catalog.json` |
| `run`, `settings`, `tool`, `rules`, `history`, `undo`, `stats` | no |
| the window | no outside requests at all |

The window is self-contained: no font, icon or script is fetched from a third
party server, no google fonts, no CDN. Text is drawn with the fonts the system
already has (`system-ui`, then Cantarell, then Noto Sans), so the window looks
the same with the network unplugged.

---

## Exit codes and `--json`

| Code | Meaning |
| --- | --- |
| `0` | ok |
| `1` | runtime or tool error (network down, tool failed, no enabled tools) |
| `2` | bad usage, unknown name, refused value |
| `130` | interrupted with Ctrl-C |

`scrinium commands` prints this same overview; `scrinium commands --json` gives
it as data, together with the exit codes:

```console
$ scrinium commands --json
{
  "commands": [
    {"name": "run", "usage": "scrinium run [dry] [ID] ...",
     "purpose": "run one tool or every enabled tool; dry shows a preview"}
  ],
  "exit": {"0": "ok", "1": "runtime or tool error",
           "2": "bad usage or unknown name", "130": "interrupted"}
}
```

Every command takes `--json` and then prints nothing but that JSON on stdout;
errors go to stderr. Examples:

```console
$ scrinium run --json
{"dry": false,
 "tools": [{"id": "scr_downloads", "action": "start", "ok": true,
            "text": "moved: 7 files with .pdf",
            "actions": [{"label": "Undo", "key": "u1"}]}]}

$ scrinium run scr_downloads nonsense=1 --json
{"dry": false, "error": "bad_request",
 "problems": [{"id": "scr_downloads",
               "error": "unknown setting: nonsense"}]}
```

A refused `run` exits `2` and **runs nothing** — every tool is checked before
the first one starts, so a typo never leaves you with half a sorted folder.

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
installed mytool 1.0.0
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
$ scrinium catalog list
  ID      VERSION  STATE      NAME
  mytool  1.0.0    available  My Tool
$ scrinium catalog install mytool
installed mytool 1.0.0 (catalogue), enabled
$ scrinium tool mytool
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
