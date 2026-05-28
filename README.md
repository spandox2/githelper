# githelper

A bash wrapper for common git workflows. Reduces repetitive git command
sequences to single commands with sensible guardrails.

---

## Installation

```bash
cp githelper ~/bin/githelper
chmod +x ~/bin/githelper
```

Make sure `~/bin` is in your PATH. On most systems add this to `~/.bashrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

---

## Commands

### `init` — Initialize and push a new repo

```bash
githelper init --force <reponame>
```

Sets up a brand new git repo in the current directory and pushes it to
GitHub. The `--force` flag is required to prevent accidental runs.

**Checks before running:**
- Current directory must not already be a git repo
- A `README.md` must exist in the current directory

**What it does:**
```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:spandox2/<reponame>.git
git push -u origin main
```

**Note:** Create the repo on GitHub first (without initializing it) before
running this command.

---

### `pr` — Branch, commit, push, and open a PR

```bash
githelper pr <branch-name> "commit message"
```

Creates a new branch from main, commits all changes, pushes, and prints
the GitHub URL to open a pull request.

```bash
githelper pr fix-led-colors "Fix LED not updating after scan"
```

---

### `status` — Show current state

```bash
githelper status
```

Shows changed files and the last 5 commits.

---

### `diff` — Show uncommitted changes

```bash
githelper diff
```

Line-by-line diff of uncommitted changes.

---

### `showchanges` — Compare to origin/main

```bash
githelper showchanges
```

Shows local uncommitted changes and files that differ from `origin/main`.

---

### `fresh` — Reset to clean copy of main

```bash
githelper fresh
```

Nukes any local changes and resets to a clean copy of `origin/main`.
Equivalent to:
```
git fetch origin
git reset --hard origin/main
git clean -fd
```

---

## License

Do what you want with it.

