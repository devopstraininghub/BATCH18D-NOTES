# Git Basic Commands

**Topic:** The everyday Git commands to get code, change it, and send it back to GitHub

Friends, today we set up a webhook so that a push to GitHub starts a Jenkins build. To push code, we need a few basic Git commands. Here is the set we use for now.

---

## 1. The Flow

```text
git clone  ->  edit files  ->  git status  ->  git add  ->  git commit  ->  git push
```

---

## 2. Clone the Repository

```bash
git clone <repo-link>
cd <project-folder>
```

**Example:**

```bash
git clone https://github.com/devopstraininghub/mindcircuit18d.git
cd mindcircuit18d
```

**Sample output:**

```text
Cloning into 'mindcircuit18d'...
Receiving objects: 100% (45/45), done.
```

- `git clone` copies the repository from GitHub to your machine.

---

## 3. Add or Modify Files

- Add new files, or change existing files, in the project folder.

```bash
echo "Hello DevOps" > notes.txt
```

**Sample output:**

```text
(no output, the file is created)
```

---

## 4. Check the Status

```bash
git status
```

**Sample output:**

```text
On branch main
Untracked files:
  notes.txt
```

- It shows new and changed files.

---

## 5. Stage the Files

```bash
git add .
git status
```

**Sample output:**

```text
Changes to be committed:
  new file:   notes.txt
```

- `.` means all changes in the current folder.
- Check `git status` before `git add .`, so that unwanted files or passwords are not added.

---

## 6. Commit the Changes

```bash
git commit -m "Add notes file"
```

**Sample output:**

```text
[main abc1234] Add notes file
 1 file changed, 1 insertion(+)
```

- A commit saves the changes in your local repository.

---

## 7. Push to GitHub

```bash
git push origin <branch-name>
```

**Example:**

```bash
git push origin main
```

**Sample output:**

```text
To https://github.com/<github-user>/mindcircuit18d.git
   1a2b3c4..abc1234  main -> main
```

- `origin` is the name of the remote repository.
- You need write access to the repository. Fork it first if it is not yours.
- Names and commit IDs depend on your repository.

---

## 8. Easy memory trick

- **Clone, Change, Check, Add, Commit, Push.**
- **`add` = pack the box. `commit` = seal it. `push` = send it.**

---

## 9. Quick Recap Table

| Command | What it does |
|---|---|
| `git clone <repo-link>` | Copies the repository to your machine |
| `cd <project-folder>` | Enters the project folder |
| `git status` | Shows new and changed files |
| `git add .` | Stages all changes |
| `git commit -m "message"` | Saves the changes locally |
| `git push origin <branch-name>` | Sends the commits to GitHub |
