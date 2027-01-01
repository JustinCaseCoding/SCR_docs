# SCR_docs

Scrinium is a host for small tools. It brings the frame - a window and a console -
and nothing else: no sorter of its own, no downloader, no bundled tool. Every tool
arrives as a `.tool` package and can be removed again without a trace left in the
host.

This file describes how the app behaves **today**. Where it and the code disagree,
the code is right and this file is the bug.

- [What Scrinium is](#what-scrinium-is)
- [Quick start](#quick-start)
- [Where things are stored](#where-things-are-stored)
- [The big command table](#the-big-command-table)
- [Exit codes](#exit-codes)
- [Step by step: write your own tool](#step-by-step-write-your-own-tool)
- [Step by step: publish it in SCR_index](#step-by-step-publish-it-in-scr_index)
- [Checklist before you publish](#checklist-before-you-publish)

---

## What Scrinium is

* **A host, not a program.** The repository holds the frame: the window, the
  settings page, the bridge, the language tables and the console. Tools live in
  their own repositories and are installed into it.
* **Console first.** Everything the window can do is a command, so a script or an
  agent never has to click. `scrinium commands` prints the whole table.
* **English by default.** Console and window start in English;
  `scrinium settings language=de` switches both.
* **Texts belong to the package that owns them.** Host texts live in
  `scrinium/language/<code>.py`, a tool ships its own `language/<code>.py`. No tool
  text sits in the host.

### The repositories

| Repository | What it holds |
|---|---|
| `scrinium` | The host: window, console, installer, language tables |
| `SCR_index` | The catalogue: one entry per published tool |
| `SCR_docs` | This document |
| `SCR_downloads` | One tool: sort the downloads folder |
| `SCR_screenshots` | One tool: rename screenshots with dates, labels and OCR/Gemma modes |
| `SCR_testtool` | Test tool: exercises the tool contract end to end |

`scrinium` contains no tool. `SCR_downloads` contains no host code. That separation
is the point of the project.

### Screenshots

Nine screenshots of the Material and classic windows live in
[`scrinium/docs/screenshots`](https://github.com/JustinCaseCoding/scrinium/tree/main/docs/screenshots).
They are captured headlessly (no visible window) with
`node scripts/capture_screenshots.mjs` from a Scrinium checkout.

---

## Quick start

Scrinium **0.4.0-alpha.9** is published as a pre-release. There is no
double-click installer for Linux yet; one script does the work, without sudo
and without touching the system python:

```console
$ curl -fsSL https://github.com/JustinCaseCoding/scrinium/releases/download/v0.4.0-alpha.9/install.sh | sh
$ scrinium help
```

It creates a private environment in `~/.local/share/scrinium`, installs the
wheel from the newest published release into it, and drops one launcher in
`~/.local/bin`. `sh install.sh --release v0.4.0-alpha.9` takes that release
instead of the newest. To take it off again: `sh install.sh --uninstall`. If
`~/.local/bin` is not on your `PATH`, the script tells you the full path to the
launcher.

Windows: `v0.4.0-alpha.9` carries `scrinium_x86_64_portable.exe` (one window
app, no install step, no Python needed) and `scrinium_x86_64_installer.exe`
(setup carrying the portable exe). Both come off the `windows-latest` runner in
CI and carry a Windows version resource. They are unsigned, so Windows asks
"unknown publisher" - **More info** -> **Run anyway**. The setup copies the
portable exe into `%LOCALAPPDATA%\Programs\Scrinium`, shows a summary when it
is done, adds a Start menu entry and an uninstall entry under HKCU and starts
the app. `scrinium_x86_64_portable.exe --uninstall` removes the entries and the
folder again (it retries until the exe has exited). The build has a signing
step that signs both files with `signtool` as soon as the repository secrets
`WINDOWS_PFX_BASE64` and `WINDOWS_PFX_PASSWORD` are set; without a certificate
the exes stay unsigned. The older `v0.1.0-alpha.2` carried `Scrinium.exe` and
`v0.0.3-beta.1` still carries the September sorter exe, not Scrinium.

Then:

```console
$ scrinium run                       run every enabled tool
$ scrinium run dry                   what they would do, change nothing
$ scrinium catalog list              what can be installed, merged with what is here
$ scrinium catalog install mytool    from the catalogue
$ scrinium catalog install ./m.tool  from a file you built
$ scrinium catalog upgrade           installed tools to the catalogue version
$ scrinium tool mytool               the settings that tool declares
$ scrinium run mytool action=hello   one button of one tool
$ scrinium settings language=de      switch the whole app to German
$ scrinium settings gui legacy       use the classic window instead of Material
$ scrinium help                      every command, and what it does
$ scrinium update check              is there a newer Scrinium?
```

`scrinium` **with no arguments prints that same help**; no window appears, so a
script can never launch one by accident. The window is `scrinium window`, or the
double-click launcher.

There are no single-letter flags: `help`, `update` and `window` are ordinary
words, and the only flags left are `--json` and `--version`.

---

## Where things are stored

| Path | Holds |
|---|---|
| `~/.config/scrinium/config.json` | language, theme, gui, the tools the user added |
| `~/.config/scrinium/config.json.broken` | a malformed config parked here before the next save instead of being overwritten |
| `~/.config/scrinium/tools/<id>/` | an installed tool, unpacked |
| `~/.config/scrinium/tools/<id>.json` | the values the user set for that tool |
| `~/.config/scrinium/cache/` | catalogue copy and downloaded packages |

`$XDG_CONFIG_HOME` is respected, so
`XDG_CONFIG_HOME=/tmp/try scrinium catalog list` works on a throwaway config.

`scrinium path` prints the config file, `scrinium settings` prints the values,
`scrinium tool <id>` prints where that tool's settings are kept.

---

## The big command table

```
  COMMAND                                                 WHAT IT DOES
  run [dry] [ID] [action=KEY] [key=value]                 run one tool or every enabled tool; dry shows a preview
  settings [key value | key=value] [--json]               show or change language, theme and gui
  catalog list [all|enabled|disabled|available] [--json]  the catalogue merged with what is installed
  catalog install <ID | FILE.tool> [--confirm]            install a tool, confirming a replacement
  catalog upgrade [ID] [--json]                           update installed tools to the catalogue version
  catalog uninstall <ID> [--purge]                        remove a tool
  catalog enable|disable <ID>                             switch a tool on or off
  catalog desc <ID> [--json]                              one entry in detail
  catalog update                                          force-refresh the catalogue from the network
  catalog cache                                           packages kept for offline installs
  tool <ID> [--json]                                      the settings a tool declares
  tool <ID> key=value                                     store one setting, run nothing
  tool <ID> <command> [args]                              call a command the tool declares
  tools pack <FOLDER> [--out FILE] [--version V] [--json]  build a .tool package from a folder
  update check [--json]                                   ask GitHub for a newer release
  update [--json]                                         pull the newer release
  window                                                  open the window
  path                                                    config file location
  commands [--json]                                       this table, for scripts and agents
  help [COMMAND]                                          this table, or one command in detail
```

`commands` is the machine-readable twin of `help`: same rows, `--json` for
scripts and agents.

### `scrinium run` - do the work

```console
$ scrinium run                       every enabled tool, its start()
$ scrinium run dry                   every enabled tool, preview(); nothing changes
$ scrinium run mytool                one tool, start()
$ scrinium run mytool dry            one tool, preview() instead of start()
$ scrinium run mytool action=hello   one tool, run_action("hello")
$ scrinium run mytool folder=/tmp/x  one declared setting, this run only
```

Values are cast to the type the tool declared in `SETTINGS`: `limit=5` arrives as
an integer, `dry=yes`, `true`, `on`, `1` (and `y`/`t`) as true, `no`/`off`/`0`/`false` as
false, and lists or dicts are read as Python literals. Plain strings are taken
literally (`file=.zip` stores `.zip`; quotes around a plain string are kept). A word
the tool did not declare is refused with exit `2` and **nothing runs** - every tool
is checked before the first one starts, so a typo never leaves you with half the
work done.

### `scrinium settings` - the app itself

Only the host's own values are here. A tool's settings are not:

| Setting | Values | Meaning |
|---|---|---|
| `language` | `en`, `de` | console and window language |
| `theme` | `system`, `light`, `dark` | window appearance |
| `gui` | `modern`, `legacy` | window interface; `modern` is the default Material 3 window |
| `console_on_start` | `on`, `off`, `last` | whether the console starts open |
| `console_width` | 0-1200 | saved console width/height, 0 means default |
| `simple_view` | `on`, `off` | hide sidebar and console for a focused window |
| `tools` | - | read-only count of installed tools |

```console
$ scrinium settings
$ scrinium settings language=de
$ scrinium settings theme dark
$ scrinium settings gui legacy
$ scrinium settings gui modern
$ scrinium settings console_on_start last
$ scrinium settings simple_view on
$ scrinium settings export backup.toolcfg
$ scrinium settings import backup.toolcfg
$ scrinium settings --json
```

A value outside the list is refused before anything is written: `settings theme
pink` exits `2` and touches nothing.

`language` is the only language switch there is - no `--lang` flag exists. The
change applies to the window and to the console, including the very output that
reports it: after `settings lang de` the table you are reading is German.
`german`, `deutsch` and `english` are accepted as words too.

### `scrinium catalog` - what can be installed

`list` merges the catalogue with the disk, so an installed tool appears even with
no network. The catalogue is fetched online first; only when that fails does the
last copy on disk get used. `STATE` is:

* `enabled` - on disk, runs with a bare `scrinium run`
* `disabled` - on disk, switched off
* `available` - in the catalogue, not installed

`list all` is the default. `list available` shows only what is missing.
`list enabled` and `list disabled` print one line with the ids, which reads well in
a log:

```console
$ scrinium catalog list
$ scrinium catalog list available
$ scrinium catalog desc mytool
$ scrinium catalog install mytool
$ scrinium catalog install ./mytool.tool
$ scrinium catalog upgrade
$ scrinium catalog upgrade mytool
$ scrinium catalog disable mytool
$ scrinium catalog enable mytool
$ scrinium catalog uninstall mytool           keep the folder
$ scrinium catalog uninstall mytool --purge   delete it too
$ scrinium catalog update
$ scrinium catalog cache
```

A tool answers to its id and to its repo name (`SCR_downloads`), case does not
matter. A name that matches nothing prints the known ids.

An install checks the manifest, unpacks the zip, and only then may the tool be
started. Nothing from the package runs during installation. The package manifest
id must match the requested catalogue row, and replacing an installed tool asks
first (`--confirm` in the console, a confirmation dialog in the window). A
catalogue row may pin a release `tag` and carry a `sha256`; the download is
verified against it before anything is unpacked. `catalog upgrade` prints
`old -> new` for every tool it updates; `--json` returns
`{"updated": n, "tools": [...], "failed": [...]}`. Installed rows in both windows
keep an Update button instead of being greyed out.

### `scrinium tool` - one tool, without running it

`tool` changes what a tool *does next time*. It never starts the tool's main work.

```console
$ scrinium tool mytool                 settings, values, types, and the settings file
$ scrinium tool mytool folder=/tmp/x   store one value
$ scrinium tool mytool hello           a command the tool declares
$ scrinium tool mytool --json
```

The rule for the words is the same everywhere:

- a word with `=` is a **setting** (`limit=5`, `file='.zip'`);
- a word without `=` is a **command the tool declares** (`clean`); anything else is
  refused with the list of commands it does have;
- two tool ids on one `run` line is a usage error.

A tool declares both lists itself, so Scrinium can show them without running code:

```python
SETTINGS = {"limit": (int, 3, "how many at most")}
COMMANDS = {"clean": (clean, "drop the cache")}
```

### `scrinium tools` - the older name, plus the packer

`tools install|remove|enable|disable` still work and forward to `catalog`. One
subcommand lives only here:

```console
$ scrinium tools pack ./mytool --out ./mytool.tool --version 1.0.0
$ scrinium tools pack ./mytool --json
```

`pack` reads the folder, keeps its `tool.json`, overrides the version when asked,
and writes a checked `.tool` file.

### `scrinium update` - asking for a newer Scrinium

```console
$ scrinium update check    asks GitHub, tells you the version, exits 2 if one is there
$ scrinium update          pulls it: a git checkout is fast-forwarded, Windows runs the setup
```

`check` changes nothing. `update` exits `0` when it worked and `1` when it did
not. On Linux and macOS a wheel installation updates its own Python environment
with the release wheel (`pip install --force-reinstall --no-deps`), a Git
checkout is fast-forwarded and Windows runs the setup. After a wheel or pull
update, restart Scrinium so the new version is loaded.

Both settings windows (Material and Legacy) carry the same updater card. It
checks GitHub on click and installs through the same three paths: a Windows
setup, a Git fast-forward or the current venv's wheel. A successful update asks
for a restart and leaves `~/.config/scrinium/` and installed tools untouched.

### What needs the network, what does not

| Needs the network | Works offline |
|---|---|
| `catalog update` | `catalog list`, `desc`, `cache` |
| `catalog install <id>` | `catalog install <file.tool>` |
| `catalog upgrade` | `catalog uninstall`, `enable`, `disable` |
| `update check`, `update` | `run`, `settings`, `tool`, `path`, `commands`, `help`, `window` |

Installing from an id downloads the release file once and keeps it, so the same
version can be installed offline later. The cache only satisfies the exact version
the catalogue lists; a different cached version is never substituted. With no
network, `catalog update` exits `1` and keeps the copy it had, while `catalog list`
silently falls back to the disk copy.

The window is self-contained: no font, icon or script from a third-party server, no
Google Fonts, no CDN. Text is drawn with fonts the system already has
(`system-ui`, then Cantarell, then Noto Sans), so the app looks the same with the
network unplugged.

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | ok |
| `1` | runtime or tool error (network down, tool failed, no enabled tools) |
| `2` | bad usage, unknown name, refused value |
| `130` | interrupted with Ctrl-C |

`--json` exists on `run`, `settings`, `catalog`, `tool` and `commands` and prints
one object on stdout. Errors go to stderr, so stdout stays parseable.

```console
$ scrinium run --json
{"dry": false,
 "tools": [{"id": "mytool", "action": "start", "ok": true,
            "text": "moved 7 files", "actions": []}]}

$ scrinium run mytool nonsense=1 --json
{"dry": false, "error": "bad_request",
 "problems": [{"id": "mytool", "error": "unknown setting: nonsense"}]}
```

---

## Step by step: write your own tool

A tool is a folder. Three things matter: `tool.json` (the name tag), `__init__.py`
(the code) and `start()` (the button Scrinium presses).

### 1. Create the folder

```console
$ mkdir -p ~/projects/mytool
$ cd ~/projects/mytool
```

The folder name becomes the tool id. Lowercase, no spaces, no umlauts.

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
|---|---|---|
| `id` | yes | unique, lowercase, no spaces; the installed folder is named after it |
| `name` | yes | shown in the catalogue and in the window |
| `version` | yes | `major.minor.patch`; a newer number replaces an older install |
| `author` | no | shown in the tool's about line |
| `source` | no | where the code lives |
| `beta` | no | `true` marks the tool as unfinished |

### 3. Write `__init__.py`

The smallest tool that works:

```python
NAME = "My Tool"


def check() -> tuple:
    return True, ""


def start() -> dict:
    return {"text": "My Tool ran and did nothing.", "actions": [], "data": {}}
```

`NAME` is what the window shows. `start()` is what Scrinium calls when the tool is
opened. `check()` is optional: `(True, "")` when the tool can run, `(False, "why
not")` when it cannot.

A tool with buttons:

```python
ACTIONS = [("Do the thing", "go"), ("Say hello", "hello")]


def start() -> dict:
    return {"text": "ready", "actions": ACTIONS, "data": {}}


def run_action(key: str) -> dict:
    if key == "hello":
        return {"text": "hello", "actions": ACTIONS, "data": {}}
    return {"text": "no such button: " + key, "actions": ACTIONS, "data": {},
            "error": True}
```

### 4. Know the return format

`start()`, `run_action()` and every other action return a dict:

| Key | Type | Meaning |
|---|---|---|
| `text` | string | **required**, one sentence for the user |
| `actions` | list of `(label, key)` | optional buttons for the result |
| `data` | dict | optional, free for your own use, JSON friendly |
| `error` | bool | `true` when the action failed |

A missing `text` is not an empty line: Scrinium rejects the whole result with its
own message. `error: True` reddens the line and makes the console exit `1`, but the
text is still shown - that text is the only explanation the user gets, so the
reason belongs in it.

`print()` goes to the console, `stdout` and `stderr` kept apart, so a log line
never mixes into the result text.

### 5. Add the optional functions

`SETTINGS` and `COMMANDS` are documented in
[`scrinium/docs/tool_api.md`](https://github.com/JustinCaseCoding/scrinium/blob/main/docs/tool_api.md).
The same file covers optional `progress(done, total)` and `cancelled()`
callbacks for long runs, `MACROS` (named command sequences) and the full
`ui()` component list including the `rulelist` component and SVG charts with
click-to-command.

You do not have to implement any of these except `start()`.

| Name | Shape | What it does |
|---|---|---|
| `NAME` | `str` | display name, the id when missing |
| `BETA` | `bool` | marks the tool in the list |
| `ACTIONS` | `list[(label, key)]` | buttons the window offers after `start()` |
| `check()` | `(bool, str)` | a reason the tool cannot run |
| `preview()` | `dict` | what `run dry` shows |
| `run_action(key)` | `dict` | one button |
| `COMMANDS` | `{name: (fn, help)}` | extra commands for `scrinium tool <id> <command>` |
| `SETTINGS` | `{key: (type, default, help)}` | declared settings, editable without running |

Keep helpers in a subfolder (`mytool/logic/`) so `__init__.py` stays readable.

### 6. Settings a tool declares

```python
SETTINGS = {
    "folder": (str, "~/Downloads", "folder to look at"),
    "limit": (int, 100, "how many files per run"),
    "dry": (bool, False, "only preview"),
}
```

Stored per tool in `~/.config/scrinium/tools/<id>.json`. `scrinium tool mytool
limit=500` writes a value without running anything; `scrinium run mytool` passes
every declared setting to `start()` as a keyword argument, if that function takes
one. A value the tool did not declare is refused with exit `2` instead of being
ignored.

### 7. Write texts once, in two languages

```
mytool/
  language/
    en.py
    de.py
```

```python
# mytool/language/en.py
TEXTS = {"mytool.ready": "ready", "mytool.hello": "hello"}
```

```python
# mytool/language/de.py
TEXTS = {"mytool.ready": "bereit", "mytool.hello": "hallo"}
```

The host merges both tables when the tool is loaded, so inside the tool:

```python
from scrinium import i18n

text = i18n.t("mytool.hello")
```

A missing key falls back to English, then German, then to the key itself - a tool
never crashes because a translation is missing.

**Every visible text is a key.** No literal German or English sentence in the code,
not in a label, not in an error message. German belongs in `de.py` and nowhere else:
no German function name, no German key, no German comment.

### 8. Pack it

```console
$ scrinium tools pack ./mytool --out ./mytool.tool --version 1.0.0
packed mytool 1.0.0 to /home/you/mytool.tool
```

Or from Python:

```python
from scrinium import package
package.pack("mytool", "mytool.tool", version="1.0.0")
```

`--out` is optional; without it the package lands in the current folder. `--version`
overrides `tool.json` - handy for a quick test, wrong for a release.

A package is a zip with the tool folder at its top level:

| Inside | Meaning |
|---|---|
| `mytool/tool.json` | the manifest, rewritten on pack |
| `mytool/**/*.py` | the code |
| `mytool/**/*.json .md .txt .svg .png .ico .csv` | data and images that come along |

Anything else is refused. `.pyc`, `__pycache__` and `__MACOSX` are dropped, paths
with `..`, a drive letter or a backslash are refused so a zip cannot write outside
the tools folder, and the finished file must stay below 8 MB.

### 9. Test it locally

```console
$ scrinium catalog install ./mytool.tool
installed mytool 1.0.0 (file), enabled
$ scrinium tool mytool
$ scrinium run mytool
$ scrinium run mytool dry
$ scrinium run mytool action=hello
$ scrinium run mytool --json
$ scrinium catalog uninstall mytool --purge
```

Test the file a user will download, not the folder you wrote. Test one error path
too: hand `run_action` a key that does not exist and read the line. Do not believe
the window alone - the console shows the exact text, the error flag and the exit
code.

Installing over an existing id replaces the folder, so iterating is: change, pack,
install, run. `catalog uninstall <id>` keeps the folder for a look, `--purge` is the
clean cut.

---

## Step by step: publish it in SCR_index

`SCR_index` is a repository with one file: `catalog.json`. Each tool is one entry
plus a GitHub release that carries the `.tool` file.

### 1. Put the tool in its own repository

One tool, one repository, so the release asset has a stable home:

```console
$ export PATH=$HOME/.local/bin:$PATH
$ gh auth setup-git
$ gh repo create YourName/SCR_mytool --public --source=. --push
```

The repository README follows `SCR_index/TOOL_README.md`.

### 2. Build the release file

```console
$ scrinium tools pack ./mytool --out ./dist/mytool.tool --version 1.0.0
```

The asset name has to be `<id>.tool`. Scrinium builds the download link from `repo`,
the tag and the asset name, so a renamed asset breaks every install.

### 3. Create the release

```console
$ gh release create v1.0.0 ./dist/mytool.tool --title "mytool 1.0.0" --notes "First release."
```

The tag is `v` + the version, because Scrinium reads
`https://github.com/<repo>/releases/download/v<version>/<id>.tool`. Check that link
in a browser once; if it downloads, the entry will work.

### 4. Add one entry to `SCR_index/catalog.json`

```console
$ cd ~/projects/SCR_index && git pull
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
      "repo": "YourName/SCR_mytool",
      "asset": "mytool.tool"
    }
  ]
}
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | must match the id in `tool.json` |
| `name` | yes | shown in `scrinium catalog` |
| `version` | yes | must match the release tag |
| `description` | no | one sentence, shown in the list |
| `author` | no | your name |
| `repo` | yes | `owner/repository` on GitHub |
| `asset` | yes | file name of the release asset, not a path |
| `sha256` | no | hex SHA-256 of the asset; the download is verified before unpacking |
| `tag` | no | release tag to use instead of `releases/latest` (for example `v1.0.0`) |

Add your entry to the existing `tools` array, do not replace the others.

### 5. Open a pull request

```console
$ git checkout -b tool/mytool
$ git add catalog.json
$ git commit -m "catalog: add mytool"
$ git push -u origin tool/mytool
$ gh pr create --title "catalog: add mytool" --body "New tool, release v1.0.0 is up."
```

One entry per pull request, nothing else in it.

### 6. Check the result as a user

```console
$ scrinium catalog update
$ scrinium catalog desc mytool
$ scrinium catalog install mytool
$ scrinium run mytool
```

If step 4 fails, the asset name and the catalogue `asset` disagree. If your text
never appears in your language, `language/<code>.py` is missing from the package.

### 7. Ship updates

1. Raise `version` in `tool.json`.
2. Build the package with the same version.
3. `gh release create v1.0.1 ./dist/mytool.tool …`
4. Raise `version` in `catalog.json`, open a new pull request.

Never edit an existing release asset in place: users compare versions, and a changed
file under an old tag looks like a broken download.

---

## Checklist before you publish

- [ ] `tool.json` has `id`, `name`, `version`; `id` is lowercase, no spaces.
- [ ] `id` is the same in the folder name, `tool.json` and `catalog.json`.
- [ ] `version` is the same in `tool.json` and `catalog.json`.
- [ ] `__init__.py` defines `start()`, and every result has a non-empty `text`.
- [ ] `check()` answers `(False, "why")` instead of raising an exception.
- [ ] `scrinium tools pack` and `scrinium catalog install` both worked on the file.
- [ ] `run <id>`, `run <id> dry` and one `action=` were tried.
- [ ] Every visible text is a key, in `en.py` **and** `de.py`.
- [ ] No German identifier, no German comment anywhere in the code.
- [ ] Only allowed file types in the folder, package below 8 MB.
- [ ] Release asset is `<id>.tool`, tag is `v<version>`.
- [ ] No absolute paths, no writes outside the folder the user gave, no network
      unless the tool needs it.

---

## License

GNU Affero General Public License v3.0 (AGPL-3.0), see [LICENSE](LICENSE).
Copyright (c) 2026 Justin Case.
