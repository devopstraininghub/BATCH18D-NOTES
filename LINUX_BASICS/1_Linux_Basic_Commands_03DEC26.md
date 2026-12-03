# Linux Basic Commands: Day 1

**Topic:** Files and directories, vim, packages, tar, services, users, system information, filesystem layout, and disk checks

Friends, last time we installed Jenkins and Tomcat and used a few Linux commands on the way. Today we learn Linux properly, step by step. We start with who we are on the server, then files, editors, packages, users, and the folders of the filesystem.

- Sample outputs below use an Amazon Linux 2023 server (RHEL style) with the user `ec2-user`.
- User names, paths, sizes, dates, IPs, and versions on your server will be different.

---

## 1. Introduction to Linux

- Linux is an open-source operating system.
- It is widely used in servers, cloud infrastructure, and DevOps environments.

| # | Why DevOps engineers use Linux |
|---|---|
| 1 | Manage cloud servers |
| 2 | Install and configure software |
| 3 | Manage files and directories |
| 4 | Monitor CPU, RAM, and disk usage |
| 5 | Manage users and permissions |
| 6 | Troubleshoot application issues |
| 7 | Manage Jenkins, Docker, and Kubernetes |
| 8 | Automate tasks using shell scripts |

**Real-world example:** a DevOps engineer receives an AWS EC2 Linux server. The engineer uses Linux commands to:

- Connect to the server.
- Install Java and Jenkins.
- Configure Tomcat.
- Check application logs.
- Monitor disk usage.
- Restart services.

---

## 2. Who Am I? Switch to Root

### 2.1 `whoami`

```bash
whoami
```

**Sample output:**

```text
ec2-user
```

- It shows the user you are logged in as.

### 2.2 `sudo su -`

```bash
sudo su -
whoami
```

**Sample output:**

```text
[root@ip-10-0-1-10 ~]# whoami
root
```

- `sudo su -` switches you to the `root` user.
- The prompt ends with `#` for root and `$` for a normal user.
- `sudo su - root` does the same thing.
- Type `exit` to go back to your own user.

```bash
sudo su - root
exit
```

**Sample output:**

```text
[root@ip-10-0-1-10 ~]# exit
logout
[ec2-user@ip-10-0-1-10 ~]$
```

- Root can do anything on the server, so be careful.
- Commands like `useradd`, `yum install`, and `userdel` need root rights (use `sudo` or switch to root).

---

## 3. Basic Navigation and Listing

### 3.1 `pwd` — print working directory

```bash
pwd
```

**Sample output:**

```text
/home/ec2-user
```

### 3.2 `ls`, `ll`, `ls -lrth`, `ls -la`

```bash
ls
```

**Sample output:**

```text
bala  chiru  dir1  dir2  naga  pavan
```

```bash
ll
```

**Sample output:**

```text
total 0
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 bala
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 chiru
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 dir1
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 dir2
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 naga
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 pavan
```

```bash
ls -lrth
```

**Sample output:**

```text
total 0
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 dir1
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 dir2
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 pavan
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 chiru
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 naga
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:10 bala
```

```bash
ls -la
```

**Sample output:**

```text
total 12
drwx------ 6 ec2-user ec2-user  180 Dec  3 10:12 .
drwxr-xr-x 4 root     root       38 Dec  1 08:00 ..
-rw------- 1 ec2-user ec2-user  120 Dec  3 10:12 .bash_history
-rw-r--r-- 1 ec2-user ec2-user   18 Jan 28  2023 .bash_logout
drwxr-xr-x 2 ec2-user ec2-user    6 Dec  3 10:10 bala
drwxr-xr-x 2 ec2-user ec2-user    6 Dec  3 10:10 chiru
```

| Command | What it shows |
|---|---|
| `ls` | Names only |
| `ll` | Long list: permissions, owner, size, date |
| `ls -lrth` | Long list, oldest first, readable sizes |
| `ls -la` | Long list including hidden files (names starting with `.`) |

| Letter in `-lrth` | Meaning |
|---|---|
| `l` | Long format |
| `r` | Reverse the order |
| `t` | Sort by time |
| `h` | Human-readable sizes (KB, MB) |

- Owners, sizes, and times in the output depend on your server.

### 3.3 `clear` and `history`

```bash
clear
```

**Sample output:**

```text
(the screen becomes empty; no text is printed)
```

```bash
history
```

**Sample output:**

```text
    1  hostname
    2  hostname -I
    3  date
    4  uptime
    5  history
```

- `clear` cleans the terminal screen.
- `history` lists the commands you typed before.
- The numbers and commands depend on your own session.

---

## 4. Create and Remove Files and Directories

### 4.1 `touch` — create files

```bash
touch f1 f2 f3
ll
```

**Sample output:**

```text
total 0
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f1
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f2
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f3
```

- One `touch` command can create many files.

### 4.2 `mkdir` — create directories

```bash
mkdir dir1 dir2 dir3
mkdir pavan chiru naga bala
ll
```

**Sample output:**

```text
total 0
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 bala
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 chiru
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 dir1
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 dir2
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 dir3
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f1
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f2
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f3
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 naga
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 pavan
```

- One `mkdir` command can create many directories.

### 4.3 `rm -rf` — remove files or directories

```bash
rm -rf f1 dir1
ll
```

**Sample output:**

```text
total 0
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 bala
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 chiru
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 dir2
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 dir3
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f2
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f3
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 naga
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 pavan
```

```bash
rm -rf f2 pavan/
ll
```

**Sample output:**

```text
total 0
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 bala
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 chiru
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 dir2
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 dir3
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:10 f3
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:11 naga
```

- `rm -rf` removes files and directories together in one command.
- `rm -rf` does not ask for confirmation.
- Deleted files do not go to a recycle bin.
- Check the name twice before you press Enter.

| Flag | Meaning |
|---|---|
| `-r` | Recursive: go inside directories |
| `-f` | Force: do not ask, ignore missing names |

---

## 5. Moving Between Directories: `cd`

| Command | What it does |
|---|---|
| `cd dirname` | Go into a directory |
| `cd ..` | Go one level up |
| `cd ../../..` | Go three levels up |

```bash
cd chiru/
pwd
touch srija
mkdir ramchanran
ll
```

**Sample output:**

```text
/home/ec2-user/chiru
total 0
drwxr-xr-x 2 ec2-user ec2-user 6 Dec  3 10:13 ramchanran
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:13 srija
```

```bash
cd ramchanran/
pwd
touch upasana
ll
```

**Sample output:**

```text
/home/ec2-user/chiru/ramchanran
total 0
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:14 upasana
```

```bash
cd ..
pwd
cd ..
pwd
```

**Sample output:**

```text
/home/ec2-user/chiru
/home/ec2-user
```

```bash
cd chiru/ramchanran/
cd ../../..
pwd
```

**Sample output:**

```text
/home
```

- Each `..` means one directory up.
- `cd ../../..` from `/home/ec2-user/chiru/ramchanran` goes up three levels, to `/home`.
- `cd ../..` goes up two levels, to `/home/ec2-user`.

---

## 6. View Files: `cat`, `head`, `tail`

```bash
touch madhu
cat madhu
```

**Sample output:**

```text
(no output, because the file is empty)
```

```bash
head -4 /etc/passwd
```

**Sample output:**

```text
root:x:0:0:Super User:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
adm:x:3:4:adm:/var/adm:/sbin/nologin
```

```bash
tail -4 /etc/passwd
```

**Sample output:**

```text
chrony:x:991:989:chrony system user:/var/lib/chrony:/sbin/nologin
ec2-user:x:1000:1000:EC2 Default User:/home/ec2-user:/bin/bash
madhu:x:1001:1001::/home/madhu:/bin/bash
tst:x:1003:1003::/home/tst:/bin/bash
```

| Command | What it shows |
|---|---|
| `cat file` | The whole file |
| `head -4 file` | The first 4 lines |
| `tail -4 file` | The last 4 lines |

- The lines in `/etc/passwd` depend on your server.

---

## 7. vi / vim / nano Editors

- `vim` and `nano` are text editors that run inside the terminal.
- On a server there is no mouse, so we edit files with them.
- `vim` has two main modes: Normal mode and Insert mode.
- You start in Normal mode.
- `nano` is a simpler editor. Save with `Ctrl + O` and exit with `Ctrl + X`.

### 7.1 Open a file and insert text

```bash
vim kiran
```

**Sample output:**

```text
(the file opens in Normal mode)
```

| Step | Key | Result |
|---|---|---|
| 1 | `Esc` then `i` | Enter Insert mode, so you can type |
| 2 | Type your data | The text goes into the file |
| 3 | `Esc` | Return to Normal mode |
| 4 | `:wq!` | Save and quit |

**Sample output:**

```text
$ vim kiran
i
Welcome to AWS DevOps
Esc
:wq!
"kiran" 1L, 22C written
$ cat kiran
Welcome to AWS DevOps
```

- `1L, 22C` means 1 line and 22 characters were written.

### 7.2 Save and quit commands

| Command | Action |
|---|---|
| `Esc` `:w` | Write (save) the file |
| `Esc` `:q` | Quit the editor |
| `Esc` `:wq!` | Save and quit, forcefully |
| `Esc` `:q!` | Quit without saving; changes are lost |

- Press `Esc` first, so you are in Normal mode.
- Then type the colon command and press Enter.

### 7.3 Editing commands (in Normal mode)

| Command | Action |
|---|---|
| `dd` | Delete the current line |
| `ndd` | Delete `n` lines. Example: `3dd` deletes 3 lines |
| `u` | Undo the last change |
| `gg` | Go to the top of the file |
| `G` | Go to the bottom (last line) of the file |
| `yy` | Copy the current line |
| `nyy` | Copy `n` lines. Example: `3yy` copies 3 lines |
| `p` | Paste after the cursor |

**Sample output: copy and paste a line**

```text
Before (cursor on line 2):
  1 line one
  2 line two
  3 line three

yy      → copies "line two"
G       → goes to the last line
p       → pastes "line two" after it

After:
  1 line one
  2 line two
  3 line three
  4 line two
```

**Sample output: delete and undo**

```text
Before (cursor on line 2):
  1 line one
  2 line two
  3 line three

dd      → deletes "line two"
  1 line one
  2 line three

u       → undoes the delete
  1 line one
  2 line two
  3 line three
```

---

## 8. Package Management

- A package is a ready-made software bundle.
- A package manager installs it for you.
- `yum` is the package manager on RHEL and Amazon Linux.
- `apt` is the package manager on Ubuntu.

| OS family | Install command |
|---|---|
| Amazon Linux / RHEL | `yum install <pkg.name>` |
| Ubuntu / Debian | `apt install <pkg.name>` |

### 8.1 Install with `yum`

```bash
sudo yum install git
```

**Sample output:**

```text
Dependencies resolved.
Install  git  x86_64  2.40.1-1.amzn2023.0.3
Is this ok [y/N]: y
Installed:
  git-2.40.1-1.amzn2023.0.3.x86_64
Complete!
```

```bash
sudo yum install java-21-amazon-corretto -y
```

**Sample output:**

```text
Installed:
  java-21-amazon-corretto-1:21.0.x-1.amzn2023.1.x86_64
Complete!
```

- `-y` answers "yes" to the question automatically.
- Versions depend on the repository on the day you install.

```bash
sudo yum install tomcat
```

**Sample output:**

```text
(depends on your repositories; if no package is found, yum prints: No match for argument: tomcat)
```

- In class we installed Tomcat from a `tar.gz` file instead (see section 9).

### 8.2 Install with `apt` (Ubuntu)

```bash
sudo apt install git
```

**Sample output:**

```text
Setting up git (1:2.43.0-1ubuntu7) ...
```

- The version depends on your Ubuntu release.

### 8.3 Repository files

- `yum` reads its repository list from the `/etc/yum.repos.d/` directory.

```bash
cd /etc/yum.repos.d/
ll
```

**Sample output:**

```text
total 8
-rw-r--r-- 1 root root 1200 Dec  1 08:00 amazonlinux.repo
-rw-r--r-- 1 root root  500 Dec  1 08:00 kernel-livepatch.repo
```

- Jenkins is not in the default repositories.
- Without the Jenkins repo file, this command fails.

```bash
sudo yum install jenkins
```

**Sample output:**

```text
No match for argument: jenkins
Error: Unable to find a match: jenkins
```

- Download the Jenkins repo file first.

### 8.4 `wget` — download files

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
ll
```

**Sample output:**

```text
Saving to: ‘/etc/yum.repos.d/jenkins.repo’
/etc/yum.repos.d/jenkins.repo  100%[=====>]  ...
total 12
-rw-r--r-- 1 root root 1200 Dec  1 08:00 amazonlinux.repo
-rw-r--r-- 1 root root  500 Dec  1 08:00 kernel-livepatch.repo
-rw-r--r-- 1 root root   85 Dec  3 10:40 jenkins.repo
```

- `wget` downloads a file from a URL.
- `-O` sets the name and location of the saved file.
- Sizes and times depend on your network and the day you download.

```bash
cd /opt/
sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.124/bin/apache-tomcat-9.0.124.tar.gz
ll
```

**Sample output:**

```text
Saving to: ‘apache-tomcat-9.0.124.tar.gz’
apache-tomcat-9.0.124.tar.gz  100%[=====>]  ...
total 12000
-rw-r--r-- 1 root root 12000000 Dec  3 10:42 apache-tomcat-9.0.124.tar.gz
```

- Without `-O`, `wget` saves the file in the current directory with its own name.
- The download site keeps only current releases. If you get `404 Not Found`, use the current version number from the Tomcat 9 download page.

---

## 9. `tar` — Archive Files

- A `tar` file packs many files and directories into one file.
- A `.tar.gz` file is a tar file that is also compressed.

| Flag | Meaning |
|---|---|
| `c` | Create an archive |
| `x` | Extract an archive |
| `z` | Compress or decompress with gzip |
| `v` | Show the files while working (verbose) |
| `f` | The archive file name comes next |

### 9.1 Extraction

```bash
cd /opt/
sudo tar -xvf apache-tomcat-9.0.124.tar.gz
ll
```

**Sample output:**

```text
apache-tomcat-9.0.124/conf/
apache-tomcat-9.0.124/conf/server.xml
apache-tomcat-9.0.124/bin/startup.sh
...
total 12000
drwxr-xr-x 9 root root     220 Dec  3 10:43 apache-tomcat-9.0.124
-rw-r--r-- 1 root root 12000000 Dec  3 10:42 apache-tomcat-9.0.124.tar.gz
```

- The command is `tar -xvf abc.tar.gz`.
- The full file list is long and depends on the release.

### 9.2 Creation

```bash
tar -czvf aws.tar.gz aws/
ll
```

**Sample output:**

```text
aws/
aws/file1.txt
aws/file2.txt
total 12
drwxr-xr-x 2 root root    40 Dec  3 10:44 aws
-rw-r--r-- 1 root root   210 Dec  3 10:45 aws.tar.gz
```

```bash
tar -czvf test.tar.gz test
```

**Sample output:**

```text
test/
test/app.txt
```

- The pattern is `tar -czvf <archive-name> <directory>`.
- Use `-cvf` with a `.tar` name, for example `tar -cvf test.tar test`, when you want a plain tar file without compression.
- File names and sizes depend on what is inside your directory.

---

## 10. Services

- A service is a program that runs in the background, such as Jenkins.
- Install the service with `yum`, then control it with `systemctl`.

```bash
sudo yum install jenkins
```

**Sample output:**

```text
Installed:
  jenkins-2.xxx.x-1.1.noarch
Complete!
```

- This works after the Jenkins repo file is in place (see section 8.3).

### 10.1 `systemctl`

```bash
sudo systemctl start jenkins
sudo systemctl stop jenkins
sudo systemctl status jenkins
sudo systemctl enable jenkins
```

**Sample output (for `status`):**

```text
● jenkins.service - Jenkins Continuous Integration Server
     Loaded: loaded (/usr/lib/systemd/system/jenkins.service; enabled; preset: disabled)
     Active: active (running) since Thu 2026-12-03 10:50:12 UTC; 1min ago
   Main PID: 2345 (java)
```

**Sample output (for `enable`):**

```text
Created symlink /etc/systemd/system/multi-user.target.wants/jenkins.service → /usr/lib/systemd/system/jenkins.service.
```

- `start`, `stop` print nothing when they work.
- The PID, date, and uptime depend on your server.

| Command | Effect |
|---|---|
| `systemctl start jenkins` | Starts Jenkins |
| `systemctl stop jenkins` | Stops Jenkins |
| `systemctl status jenkins` | Shows if Jenkins is running |
| `systemctl enable jenkins` | Starts Jenkins on every boot |

### 10.2 `service`

```bash
sudo service jenkins start
sudo service jenkins stop
```

**Sample output:**

```text
Starting jenkins (via systemctl):  [  OK  ]
Stopping jenkins (via systemctl):  [  OK  ]
```

- `service` is another way to start and stop a service.
- On Amazon Linux, it passes the request to `systemctl`.

---

## 11. User Management

- Linux keeps user information in the `/etc/passwd` file.
- Commands that create, change, or delete users need root rights.

### 11.1 `useradd` and `passwd`

```bash
sudo useradd madhu
sudo passwd madhu
```

**Sample output:**

```text
Changing password for user madhu.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
```

- `useradd` creates the user.
- `passwd` sets the password of that user.
- The password is not shown while you type.

```bash
sudo useradd kiran
sudo passwd kiran
sudo useradd tst
sudo useradd rama
```

**Sample output:**

```text
(useradd prints nothing when it works; passwd asks for the new password)
```

### 11.2 `/etc/passwd`

```bash
cat /etc/passwd
```

**Sample output (last lines):**

```text
ec2-user:x:1000:1000:EC2 Default User:/home/ec2-user:/bin/bash
madhu:x:1001:1001::/home/madhu:/bin/bash
kiran:x:1002:1002::/home/kiran:/bin/bash
```

| Field | Example | Meaning |
|---|---|---|
| 1 | `madhu` | User name |
| 2 | `x` | Password is stored in a separate protected file |
| 3 | `1001` | User ID (UID) |
| 4 | `1001` | Group ID (GID) |
| 5 | (empty) | Comment (full name or role) |
| 6 | `/home/madhu` | Home directory |
| 7 | `/bin/bash` | Login shell |

- Every user has one line in the file.
- The UID and the other lines depend on your server.

### 11.3 `su -` — switch user

```bash
su - madhu
whoami
pwd
exit
```

**Sample output:**

```text
Password:
[madhu@ip-10-0-1-10 ~]$ whoami
madhu
[madhu@ip-10-0-1-10 ~]$ pwd
/home/madhu
[madhu@ip-10-0-1-10 ~]$ exit
logout
```

- `su - madhu` switches to the user `madhu` and loads that user's home directory.
- Type the password of that user when asked.
- `exit` goes back to the previous user.

### 11.4 Home directories

```bash
cd /home/
ll
```

**Sample output:**

```text
total 0
drwx------ 5 ec2-user ec2-user 150 Dec  3 10:12 ec2-user
drwx------ 2 kiran    kiran     62 Dec  3 10:20 kiran
drwx------ 2 madhu    madhu     62 Dec  3 10:18 madhu
drwx------ 2 tst      tst       62 Dec  3 10:25 tst
```

- `useradd` creates a home directory for each user under `/home/`.

### 11.5 `usermod -c` — add a comment

```bash
sudo usermod -c "DEVOPS ENG" madhu
cat /etc/passwd | grep madhu
```

**Sample output:**

```text
madhu:x:1001:1001:DEVOPS ENG:/home/madhu:/bin/bash
```

- `-c` sets the comment field (field 5) of the user.

### 11.6 `userdel` — delete a user

```bash
sudo userdel -r kiran
ll
```

**Sample output:**

```text
total 0
drwx------ 5 ec2-user ec2-user 150 Dec  3 10:12 ec2-user
drwx------ 2 madhu    madhu     62 Dec  3 10:18 madhu
drwx------ 2 tst      tst       62 Dec  3 10:25 tst
```

```bash
sudo userdel madhu
```

**Sample output:**

```text
(no output when the user is deleted)
```

- Use `userdel madhu` at the end of practice to remove the test user.

| Command | Effect |
|---|---|
| `userdel kiran` | Deletes the user, keeps the home directory |
| `userdel -r kiran` | Deletes the user and the home directory |

### 11.7 `id`

```bash
id
```

**Sample output:**

```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal)
```

- It shows your user ID, group ID, and groups.

---

## 12. System Information

### 12.1 `hostname` and `hostname -I`

```bash
hostname
hostname -I
```

**Sample output:**

```text
ip-10-0-1-10.ec2.internal
10.0.1.10
```

- `hostname` shows the server name.
- `hostname -I` shows the IP address of the server.
- Both values depend on your server.

### 12.2 `hostnamectl set-hostname`

```bash
sudo hostnamectl set-hostname jenkins-server
hostname
```

**Sample output:**

```text
jenkins-server
```

- It changes the server name.
- The new name shows in the prompt after you log in again.
- Real-world use: give a clear name to each server, like `jenkins-server`.

### 12.3 `uname`

```bash
uname
uname -a
```

**Sample output:**

```text
Linux
Linux jenkins-server 6.1.x-xx.xxx.amzn2023.x86_64 #1 SMP PREEMPT_DYNAMIC x86_64 x86_64 x86_64 GNU/Linux
```

- `uname` shows the OS name.
- `uname -a` shows all system information, including the kernel version.

### 12.4 `date` and `uptime`

```bash
date
uptime
```

**Sample output:**

```text
Thu Dec  3 11:00:00 UTC 2026
 11:00:00 up 2 days,  3:15,  1 user,  load average: 0.05, 0.03, 0.01
```

- `date` shows the current date and time.
- `uptime` shows how long the server has been running.
- `uptime` also shows the load averages.

### 12.5 `lscpu`

```bash
lscpu
```

**Sample output:**

```text
Architecture:        x86_64
CPU(s):              2
Model name:          Intel(R) Xeon(R) ...
```

- It shows CPU information.

### 12.6 `free`

```bash
free
free -m
free -g
```

**Sample output:**

```text
               total        used        free      shared  buff/cache   available
Mem:         3980000     1250000     1550000       10000     1180000     2500000
Swap:              0           0           0

               total        used        free      shared  buff/cache   available
Mem:            3886        1220        1514           9        1151        2441
Swap:              0           0           0

               total        used        free      shared  buff/cache   available
Mem:               3           1           1           0           1           2
Swap:              0           0           0
```

| Command | Unit |
|---|---|
| `free` | Kilobytes |
| `free -m` | Megabytes |
| `free -g` | Gigabytes |

- `free` shows RAM usage.
- The numbers depend on your server.

### 12.7 `top`

```bash
top
```

**Sample output:**

```text
top - 11:00:00 up 2 days,  1 user,  load average: 0.05, 0.03, 0.01
Tasks: 110 total,   1 running, 109 sleeping
%Cpu(s):  1.0 us,  0.5 sy, 98.5 id
MiB Mem :   3886.0 total,   1514.0 free,   1220.0 used
  PID USER      PR  NI    VIRT    RES  %CPU  %MEM  COMMAND
 2345 jenkins   20   0 4500000 650000   1.3  16.0  java
```

- `top` shows live CPU, memory, and process information.
- Press `q` to exit.
- The numbers change every few seconds.

### 12.8 `ps -ef`

```bash
ps -ef
```

**Sample output:**

```text
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 Dec01 ?        00:00:05 /usr/lib/systemd/systemd --system
jenkins     2345       1  1 Dec01 ?        00:30:12 /usr/bin/java ... jenkins.war
ec2-user    9876    9800  0 11:01 pts/0    00:00:00 ps -ef
```

- `ps -ef` lists all running processes.
- The processes and numbers depend on your server.

---

## 13. Linux Filesystem Hierarchy (FHS)

- FHS means Filesystem Hierarchy Standard.
- It is a set of rules for how directories and files are organized on Linux and Unix-like systems.
- It keeps things consistent between different Linux distributions.
- This makes it easier for developers, administrators, and users to find things.
- The top of the tree is the root directory, written as `/`.

```bash
cd /
ll
```

**Sample output:**

```text
total 24
lrwxrwxrwx   1 root root    7 Dec  1 08:00 bin -> usr/bin
dr-xr-xr-x   5 root root 4096 Dec  1 08:00 boot
drwxr-xr-x  14 root root 2980 Dec  3 08:00 dev
drwxr-xr-x  80 root root 8192 Dec  3 10:00 etc
drwxr-xr-x   5 root root   58 Dec  3 10:25 home
lrwxrwxrwx   1 root root    7 Dec  1 08:00 lib -> usr/lib
drwxr-xr-x   2 root root    6 Dec  1 08:00 media
drwxr-xr-x   2 root root    6 Dec  1 08:00 mnt
drwxr-xr-x   4 root root   90 Dec  3 10:44 opt
dr-xr-x---   4 root root  180 Dec  3 10:50 root
lrwxrwxrwx   1 root root    8 Dec  1 08:00 sbin -> usr/sbin
drwxr-xr-x   2 root root    6 Dec  1 08:00 srv
drwxrwxrwt   8 root root  180 Dec  3 11:00 tmp
drwxr-xr-x  12 root root  144 Dec  1 08:00 usr
drwxr-xr-x  19 root root  269 Dec  3 10:40 var
```

- On modern systems `/bin`, `/sbin`, and `/lib` point (`->`) into `/usr`.
- The listing also has a few more directories (like `proc`, `sys`, `run`) that the list below does not cover.
- Dates and sizes depend on your server.

| Directory | What it contains |
|---|---|
| `/` | Root of the whole filesystem |
| `/bin` | Essential command programs (binaries) needed to run the system, such as `ls`, `cp`, `mv` |
| `/boot` | Files for the boot process: boot loader files and kernels |
| `/dev` | Device files for hardware, such as `/dev/sda` for the first SATA drive |
| `/etc` | Configuration files for the system and applications, such as `/etc/passwd` |
| `/home` | Home directories of regular users, such as `/home/ec2-user`; it is the default current directory of a user |
| `/lib` | Shared libraries needed by programs in `/bin` and `/sbin` |
| `/media` | Mount points for removable media, such as USB drives |
| `/mnt` | Mount points for temporary mounted filesystems |
| `/opt` | Optional and third-party software that is not part of the OS |
| `/root` | Home directory of the `root` user |
| `/sbin` | System programs for administration, usually used by `root` |
| `/srv` | Data for services the system provides, such as web server data |
| `/tmp` | Temporary files; usually cleared on reboot |
| `/usr` | User-related programs and read-only user data; most utilities and applications live here |
| `/var` | Variable data such as log files and spool files |

**Real-world examples from our server:**

| What | Where |
|---|---|
| Tomcat installation | `/opt/apache-tomcat-9.0.124` |
| Jenkins repo file | `/etc/yum.repos.d/jenkins.repo` |
| User information | `/etc/passwd` |
| User home | `/home/madhu` |
| Logs | `/var/log` |

### 13.1 `which` and `whereis`

```bash
which ls
whereis ls
```

**Sample output:**

```text
/usr/bin/ls
ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz
```

- `which` shows the path of the command that runs.
- `whereis` shows the program file and its manual page.

### 13.2 Look inside the directories

```bash
cd /bin/
ll
cd /etc/
ll
cd /tmp/
ll
cd /
mkdir test
ll
```

**Sample output:**

```text
(the listings depend on your server; after mkdir, a new directory named test appears in /)
drwxr-xr-x   2 root root    6 Dec  3 11:10 test
```

- Creating a directory directly under `/` needs root rights.

---

## 14. Disk Checks

### 14.1 `df -Th` — disk free

```bash
df -Th
```

**Sample output:**

```text
Filesystem      Type      Size  Used Avail Use% Mounted on
devtmpfs        devtmpfs  4.0M     0  4.0M   0% /dev
tmpfs           tmpfs     1.9G     0  1.9G   0% /dev/shm
/dev/nvme0n1p1  xfs       8.0G  3.2G  4.8G  40% /
```

- It shows the disk space of each filesystem.
- `-T` adds the filesystem type column.
- `-h` shows sizes in readable units (GB, MB).
- Sizes depend on your server.
- Real-world use: check whether the Jenkins server disk is full.

### 14.2 `du -sh` and `du -h` — disk usage

```bash
cd /opt/
du -sh aws
du -h aws
```

**Sample output:**

```text
8.0K	aws
4.0K	aws/logs
8.0K	aws
```

| Command | What it shows |
|---|---|
| `du -sh aws` | One total size for the directory |
| `du -h aws` | The size of every subdirectory, and then the total |

- `-s` means summary.
- `-h` means human-readable.
- Sizes depend on your files.

### 14.3 `lsblk`

```bash
lsblk
```

**Sample output:**

```text
NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
nvme0n1       259:0    0   8G  0 disk
├─nvme0n1p1   259:1    0   8G  0 part /
├─nvme0n1p127 259:2    0   1M  0 part
└─nvme0n1p128 259:3    0  10M  0 part /boot/efi
```

- It lists the disks and partitions attached to the server.

---

## 15. Easy memory trick

- **`sudo su -` = "become the boss".** The prompt changes from `$` to `#`.
- **`touch` makes a file. `mkdir` makes a folder.** `rm -rf` removes both with no undo.
- **`cd ..` = two dots go up one floor.** `cd ../../..` goes up three floors.
- **vim: `i` = type, `Esc` = stop typing, `:wq!` = save and leave, `:q!` = leave without saving.**
- **vim: `dd` = cut a line, `yy` = copy a line, `p` = paste, `u` = undo.** The double letter means "the whole line".
- **vim: `gg` = go to the top, `G` = go to the Ground (bottom).**
- **`yum` = Red Hat family. `apt` = Ubuntu family.**
- **`wget -O` = download and name it yourself.**
- **`tar -xvf` = eXtract. `tar -czvf` = Create with Zip.**
- **`start` = switch on now. `enable` = switch on after every reboot.**
- **`/etc/passwd` has 7 fields, split by colons:** name, x, UID, GID, comment, home, shell.
- **`userdel -r` = delete the user and the home folder too.**
- **`free -m` = Megabytes. `free -g` = Gigabytes.**
- **`/etc` = settings. `/var` = logs. `/opt` = extra software. `/home` = users. `/tmp` = temporary.**
- **`df` = whole disk free space. `du` = size of one folder.**

---

## 16. Quick Recap Table

| Topic | Command | Purpose |
|---|---|---|
| User | `whoami` | Show the current user |
| Root | `sudo su -` | Switch to root |
| Path | `pwd` | Show the current directory |
| List | `ls`, `ll`, `ls -lrth`, `ls -la` | List files |
| Files | `touch f1 f2 f3` | Create files |
| Directories | `mkdir dir1 dir2 dir3` | Create directories |
| Remove | `rm -rf name` | Remove files or directories |
| Move | `cd dirname`, `cd ..`, `cd ../../..` | Change directory |
| View | `cat`, `head -4`, `tail -4` | Show file content |
| Editor | `vim file` | Edit a file |
| Vim save/quit | `:w`, `:q`, `:wq!`, `:q!` | Save or leave |
| Vim edit | `dd`, `ndd`, `u`, `gg`, `G`, `yy`, `nyy`, `p` | Delete, undo, move, copy, paste |
| Packages | `yum install <pkg>`, `apt install <pkg>` | Install software |
| Download | `wget URL`, `wget -O file URL` | Download files |
| Archive | `tar -xvf`, `tar -czvf` | Extract and create archives |
| Services | `systemctl start/stop/status/enable`, `service` | Control services |
| Users | `useradd`, `passwd`, `su -`, `userdel -r`, `usermod -c` | Manage users |
| User file | `/etc/passwd` | Stores user information |
| System | `hostname`, `hostname -I`, `hostnamectl set-hostname`, `uname -a` | Server name, IP, and OS |
| Time and load | `date`, `uptime` | Date and server uptime |
| Hardware | `lscpu`, `free -m`, `top`, `ps -ef` | CPU, memory, and processes |
| Find a command | `which`, `whereis` | Path of a command |
| Filesystem | `/bin`, `/etc`, `/home`, `/opt`, `/tmp`, `/usr`, `/var` | Standard directories |
| Disk | `df -Th`, `du -sh`, `lsblk` | Disk space, folder size, disks |
