# lgit

A lightweight Git written in Python. It covers the everyday basics (staging, committing, viewing history) plus simple branches and stash. Everything is stored in a `.lgit` folder, the way Git uses `.git`.

It's a learning project, not a Git replacement. Read [Known issues](#known-issues) before using it on files you care about.

## Setup

You need Linux or macOS with Python 3. No extra packages.

lgit works on the folder that contains `lgit.py`, so copy it into the project you want to track:

```bash
git clone https://github.com/dtran2108/lgit.git
cp lgit/lgit.py path/to/your-project/
cd path/to/your-project
./lgit.py init
```

From a subfolder, point back to it: `../lgit.py status`. If the file isn't executable, use `python3 lgit.py` instead.

## Commands

Run each one as `./lgit.py <command>`.

| Command | What it does |
| --- | --- |
| `init` | Start tracking the folder |
| `config --author "Name"` | Set the commit author (defaults to your login name) |
| `add <path>...` | Stage files. Folders are added with everything inside. |
| `rm <file>...` | Delete a file and stop tracking it |
| `commit -m "message"` | Commit everything that's staged |
| `status` | Show staged, changed and untracked files |
| `ls-files` | List tracked files |
| `log` | Show commits, newest first |
| `branch` | List branches (`*` marks the current one) |
| `branch <name>` | Create a branch |
| `checkout <branch>` | Switch branches and update your files to match |
| `stash` | Set staged changes aside and reset files to the last commit. Unstaged changes are lost. |
| `stash list` | List stashes. There's no `stash apply` yet. |

## Example

```text
$ ./lgit.py init
$ ./lgit.py config --author "An Nguyen"
$ echo "hello" > hello.txt
$ ./lgit.py add hello.txt
$ ./lgit.py commit -m "first commit"
$ ./lgit.py log
commit 20261203124206.890128
Author: An Nguyen
Date: Thu Dec 03 12:42:06 2026

    first commit
```

## How it works

Everything lives in `.lgit/`:

```text
.lgit/
├── HEAD          the current branch
├── config        the author name
├── index         the staging area, one line per tracked file
├── objects/      file contents, saved under their SHA-1 hash (objects/f5/72d3...)
├── commits/      one file per commit: author, time and message
├── snapshots/    one file per commit: the hash and path of every file in it
├── refs/heads/   one file per branch, holding its latest commit ID
└── stashes       the stash list
```

Commit IDs are timestamps (like `20261203124206.890128`), not hashes.

Each line in `index` has five fields:

```text
<modified time> <current hash> <staged hash> <committed hash> <path>
```

`status` compares them. If the current hash differs from the staged one, the file has unstaged changes. If the staged hash differs from the committed one, it has changes to commit.

`core.py` is the first version, with only the core commands (no branches or stash). The full tool is `lgit.py`.

## Known issues

- `checkout` and `stash` break on files inside subfolders. They delete the folder, can't recreate it, and every command crashes after that.
- Deleting a tracked file by hand (instead of with `rm`) also makes every command crash until the file is back.
- `add .` also stages lgit's own files (`.lgit/` and `lgit.py`). Add files and folders by name instead.
- `status` only checks files in the top folder, lists every subfolder as untracked, and always says "On branch master".
- Only text files work. Binary files like images crash `add`.
- `init` crashes if the `LOGNAME` environment variable isn't set (common in Docker). Delete the half-made `.lgit` folder and run `LOGNAME=yourname ./lgit.py init`.
