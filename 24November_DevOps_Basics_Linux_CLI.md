# DevOps Basics and Linux Command Line

**Topic:** DevOps scenario, class prerequisites, and basic Linux commands in Git Bash

Friends, this is our first class. Today we see the big picture of a DevOps pipeline. Then we list the tools you must set up. Then we practise the basic Linux commands you will use every day on servers.

---

## 1. DevOps Basic Scenario

- Developers push their code to GitHub.
- Jenkins is a CI/CD automation server.
- A job in Jenkins clones the code into its workspace.
- The job builds the artifact.
- The job deploys the artifact to the production application server.

```text
Developer --> GitHub --> Jenkins job --> Workspace (clone)
                                              |
                                              v
                                        Build artifact
                                              |
                                              v
                                  Production application server
```

| Stage | Tool | What happens |
|---|---|---|
| Code | GitHub | Developer pushes code |
| Automation | Jenkins | Job starts |
| Clone | Jenkins workspace | Code is downloaded |
| Build | Jenkins job | Artifact is created |
| Deploy | Application server | Artifact goes live |

---

## 2. Pre-requisites / Preparation

- Install Git Bash.
- Create a GitHub account.
- Create a GitHub repository.
- Create an AWS Free Tier account.
- Learn the Linux foundation (CLI commands).

| Item | Why we need it |
|---|---|
| Git Bash | Gives us a Linux-style terminal on Windows |
| GitHub account + repo | Stores the application source code |
| AWS Free Tier account | Gives us a free Linux server to install Jenkins |
| Linux CLI | Servers have no mouse; we work with commands |

---

## 3. Linux CLI Commands

- Open Git Bash on your laptop.
- Type each command and press Enter.

### 3.1 `pwd` — print the current directory

```bash
pwd
```

**Sample output:**

```text
/c/Users/Madhukiran/Desktop
```

- The path depends on your machine and your folder.

### 3.2 `touch` — create files

- You can create many files in one command.

```bash
touch chiru balayya nagababu
ls
```

**Sample output:**

```text
balayya  chiru  nagababu
```

### 3.3 `mkdir` — create directories

- You can create many directories in one command.

```bash
mkdir venky naga AA
ls
```

**Sample output:**

```text
AA  balayya  chiru  naga  nagababu  venky
```

### 3.4 `rm -rf` — remove files or directories

```bash
rm -rf naga
rm -rf kiran
ls
```

**Sample output:**

```text
AA  balayya  chiru  nagababu  venky
```

- `rm -rf` on a name that does not exist (like `kiran`) prints no error.
- `rm -rf` deletes without asking and without a recycle bin.
- Check the name twice before you press Enter.

| Flag | Meaning |
|---|---|
| `-r` | Recursive: go inside directories |
| `-f` | Force: do not ask, ignore missing names |

### 3.5 `clear` — clean the screen

```bash
clear
```

**Sample output:**

```text
(the terminal screen becomes empty; no text is printed)
```

### 3.6 Viewing files: `ls`, `ll`, `ls -la`, `ls -lrth`

```bash
ls
```

**Sample output:**

```text
AA  balayya  chiru  nagababu  venky
```

```bash
ll
```

**Sample output:**

```text
total 4
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:15 AA/
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 balayya
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 chiru
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 nagababu
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:15 venky/
```

```bash
ls -la
```

**Sample output:**

```text
total 4
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:16 ./
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:10 ../
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:15 AA/
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 balayya
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 chiru
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 nagababu
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:15 venky/
```

```bash
ls -lrth
```

**Sample output:**

```text
total 0
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 balayya
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 chiru
-rw-r--r-- 1 Madhukiran 197121 0 Dec  2 10:14 nagababu
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:15 AA/
drwxr-xr-x 1 Madhukiran 197121 0 Dec  2 10:15 venky/
```

- User name, dates, and times in the output depend on your machine.

| Command | What it shows |
|---|---|
| `ls` | Names only |
| `ll` | Long list: permissions, owner, size, date |
| `ls -la` | Long list including hidden files (names starting with `.`) |
| `ls -lrth` | Long list, oldest first, readable sizes |

| Letter in `-lrth` | Meaning |
|---|---|
| `l` | Long format |
| `r` | Reverse the order |
| `t` | Sort by time |
| `h` | Human-readable sizes (KB, MB) |

### 3.7 `cd` — change directory

```bash
cd chiru/
pwd
```

**Sample output:**

```text
/c/Users/Madhukiran/Desktop/chiru
```

- Your path will differ.

### 3.8 `cd ..` — go one level up

```bash
cd ..
pwd
```

**Sample output:**

```text
/c/Users/Madhukiran/Desktop
```

### 3.9 `cat` — show the content of a file

```bash
echo "Welcome to DevOps" > madhu.txt
cat madhu.txt
```

**Sample output:**

```text
Welcome to DevOps
```

### 3.10 `history` — list the commands you typed

```bash
history
```

**Sample output:**

```text
  502  touch chiru
  503  touch balayya
  504  mkdir venky
  505  mkdir naga
  506  clear
  507  clear
  508  rm -rf naga
  509  rm -rf kiran
  510  ls
  511  ll
  512  ls -la
  513  clear
  514  ll
  515  mkdir chiru
  516  ll
  517  cd chiru/
  518  pwd
  519  ll
  520  clear
  521  touch nagababu
  522  ll
  523  mkdir AA
  524  pwd
  525  cd ..
  526  ll
  527  clear
  528  ll
  529  cat madhu.txt
  530  ll
  531  cat madhu.txt
  532  history
```

- The numbers and commands depend on what you typed in your own session.

---

## 4. Easy memory trick

- **`touch` = touch a blank paper** and a new empty file appears.
- **`mkdir` = make directory** (a folder).
- **`rm -rf` = remove, really forcefully.** There is no undo.
- **`cd ..` = two dots go up** one floor.
- **`ls -lrth` = "l-r-t-h"**: long, reverse, time, human.

---

## 5. Quick Recap Table

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Show current directory | `pwd` |
| `touch` | Create empty files | `touch file1 file2 file3` |
| `mkdir` | Create directories | `mkdir dir1 dir2 dir3` |
| `rm -rf` | Delete files or directories | `rm -rf dirname` |
| `clear` | Clean the screen | `clear` |
| `ls` / `ll` | List files | `ll` |
| `ls -la` | List with hidden files | `ls -la` |
| `ls -lrth` | List oldest first, readable sizes | `ls -lrth` |
| `cd` | Enter a directory | `cd dirname` |
| `cd ..` | Go one level up | `cd ..` |
| `cat` | Show file content | `cat madhu.txt` |
| `history` | List past commands | `history` |
