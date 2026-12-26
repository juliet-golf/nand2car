# 02 — Git & GitHub Basics

**Objective:** Clone repositories, inspect changes, and manage branches without breaking working code.

Git is a version-control tool that records snapshots of your files over time. GitHub is just a website that hosts those snapshots so you can share them, download them to a shop laptop, or recover from a bad edit.

## One-Time Identity Setup
Before Git saves your first snapshot, it needs a name and email to stamp onto your commits. This does not log you into GitHub—it just labels your history.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

- `--global` saves the setting for your user account across all repos on this machine.


## Daily Workflow Commands


### 1. Download a Repository
Before doing anything else, grab a local copy of the project source.

1. Open the [source repository](https://github.com/juliet-golf/nand-car-src) on GitHub.
2. Click the green **Code** button, then click the copy icon (two overlapping squares) next to the **HTTPS** URL.

![github_link](../.assets/github_link.png)

3. In your **MSYS2 MINGW32** terminal, clone it and step into the new folder:

```bash
git clone <paste the link you copied>
cd nand-car-src
```

* `git clone <url>` downloads the full project (including its commit history) into a new `nand-car-src/` folder and points `origin` back to GitHub.

### 2. Inspect What Changed

```bash
git status
git diff
```

- `git status` is your safety check before doing anything else. It lists untracked files, modified files, and staged changes—plus which branch you are currently on.

- `git diff` shows line-by-line edits in **unstaged** working-tree files (`-` for removed lines, `+` for added lines). If you already ran `git add`, use `git diff --staged` to see what is queued for the next commit.


### 3. Branch Before Experimenting

```bash
git checkout -b bench-test
```

- A branch is a lightweight pointer to a line of work. Creating `bench-test` lets you tweak compiler flags, registry scripts, or emulator stubs while keeping `main` clean.
- `-b` creates the branch and switches you onto it in one step. To switch back to an existing branch later, run `git checkout main` (or `git switch main` in newer Git builds).


### 4. Stage and Commit a Snapshot

```bash
git add docs/
git commit -m "Add bench test notes"
```

- `git add <path>` moves changes from your working directory into the **staging area** (the "box" of edits you want in the next snapshot). Using `docs/` scopes the snapshot to documentation instead of accidentally pulling in stray files.
- `git commit -m "..."` permanently records that staged box as a numbered snapshot in your local history with a short summary message.


### 5. Pull Upstream Updates

```bash
git pull
```

- `git pull` fetches new commits from the remote branch you are tracking (usually `origin/main`) and merges them into your current branch.
- Run it before starting a new session so you have the latest fixes; if you have local uncommitted edits that collide with upstream changes, Git pauses and asks you to resolve the conflict rather than silently overwriting your work.


## Check Yourself

- Why do we keep compiled `build/` folders out of Git? (Hint: `.gitignore` prevents huge binary files from polluting history.)

- Which command shows line-by-line edits before you commit, and which one only summarizes file states?