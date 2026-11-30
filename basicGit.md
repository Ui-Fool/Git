# Git basics

## Git vs GitHub

- **Git** is the undo and history tool. It lives on my computer and works without internet.
- **GitHub** is a website that keeps an online copy of my repo. It is my backup, a way to share code, and a portfolio that recruiters and clients look at.

## What each command does (my words)

- `git init`: creates a repo on my computer as a hidden `.git` folder. GitHub is not involved yet.
- `git status`: shows what changed. It lists untracked files, changes not yet staged, and changes staged for commit. When stuck, read it, because it tells me the next step.
- `git add <file>`: chooses which changes go into the next commit. Nothing is uploaded.
- `git commit -m "message"`: saves a snapshot on my computer with a label. The label should say what changed.
- `git push`: sends my commits to GitHub. It only sends what was committed.
- `git restore <file>`: brings the file back to how it was at my last commit. It never touches GitHub. It also throws away unsaved changes, so only use it when I want to discard them.
- `git log --oneline`: shows my list of commits, newest first.

## The states of a file

1. **Edited:** I created or changed the file. `git status` shows "Untracked files" or "Changes not staged for commit".
2. **Staged:** I ran `git add`. `git status` shows "Changes to be committed".
3. **Committed:** I ran `git commit`. `git status` shows "nothing to commit, working tree clean". It is saved on my computer.
4. **Pushed:** I ran `git push`. The commit is now on GitHub too.

Parcel picture: edited = item on my desk, staged = item in the box, committed = box sealed and labelled on my shelf, pushed = box shipped.

## Secrets: .env and .gitignore

- Apps need secrets such as passwords and API keys. They go in a `.env` file, and the code reads them by name.
- `.gitignore` is a list of files Git must never track. It contains `.env` and `node_modules/`.
- Create `.gitignore` **before the first commit**. It only protects files Git isn't tracking yet.
- The file names must be exactly `.env` and `.gitignore`. A name like `secret.env` is not ignored.
- If a secret reaches GitHub, deleting it doesn't fix it, because the old commit still contains it. I must **revoke the key** and make a new one.

## New project checklist

1. `cd C:\Users\Sush4\dev`
2. `mkdir my-project`
3. `cd my-project`
4. `pwd` (check where I am before running Git commands)
5. `git init`
6. `code .`
7. Create `.gitignore` containing `.env` and `node_modules/`
8. `git add .gitignore`
9. `git commit -m "Add .gitignore"`
10. `git branch -M main`
11. On GitHub, create a new **empty** repo with the same name (no README)
12. `git remote add origin https://github.com/Ui-Sushant/my-project.git`
13. `git push -u origin main`
14. `git status` (should say "up to date with 'origin/main'")

## Daily loop

edit, `git status`, `git add <file>`, `git commit -m "..."`, `git push`, `git status`

## Mistakes I made (and what each taught me)

1. **Typed program output as a command** (`Branch 'main' set up to track...`). Output is what the computer tells me. Commands are what I tell the computer.
2. **Ran `mkdir` without `cd` first, and typed the folder name wrong.** The folder landed in the wrong place. Run `pwd` before commands that create or change things.
3. **Named the files `secret.env` and `secret.gitignore`.** Git only reads a file named exactly `.gitignore`, so the secret would have been uploaded.
4. **Ran `git remote add origin` inside the wrong repo.** Each repo has its own remote. Check `pwd` first.
5. **Ran `git branch -M main` before `git init`.** Order matters: init, then rename the branch.
6. **Ran `git push` with no remote.** Git doesn't know where GitHub is until I run `git remote add`.
7. **Mixed up Git and GitHub.** I thought `init` creates a repo on GitHub, `add` uploads, and `restore` pulls from GitHub. They are all local, except `push`.
8. **Push failed with "Authentication failed".** GitHub doesn't accept my account password for pushing. It needs a browser sign-in or a token. A token is like a password, so never paste it into a file or a chat.

## Recall questions (answer with notes closed)

1. What is the difference between `git commit` and `git push`?
2. A file is untracked. What exact commands take it to "pushed"?
3. Why create `.gitignore` before the first commit?
4. I deleted my text and ran `git restore`. Where did it come from? When would it fail?
5. My API key reached GitHub. What do I do?
6. I'm in the wrong folder and run `git init`. What have I done?
