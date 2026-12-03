# Linux Basic Commands for DevOps Engineers

**Topic:** Navigation, files, search, permissions, users, system, disk, network, processes, services, logs, packages, archives, text tools, vi/vim editor, variables, cron, and troubleshooting

Friends, last time we used a few Linux commands while installing Jenkins and Tomcat. Today we study the Linux commands that a DevOps engineer uses every day on a server. We go group by group and finish with a troubleshooting workflow.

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

## 2. Basic Navigation Commands

### 2.1 `pwd` — print working directory

- It shows the current directory.

```bash
pwd
```

**Sample output:**

```text
/home/ec2-user
```

- We are inside the `ec2-user` home directory.
- Real-world use: check your directory before you run scripts or change files.

### 2.2 `ls` — list files and directories

```bash
ls
```

**Sample output:**

```text
deploy.sh  devops  myapp.war  test.txt
```

```bash
ls -l
```

**Sample output:**

```text
total 12
-rwxr-xr-x 1 ec2-user ec2-user   45 Dec  3 10:00 deploy.sh
drwxr-xr-x 2 ec2-user ec2-user 4096 Dec  3 10:01 devops
-rw-r--r-- 1 ec2-user ec2-user 5120 Dec  3 10:02 myapp.war
-rw-r--r-- 1 ec2-user ec2-user    0 Dec  3 10:03 test.txt
```

```bash
ls -a
```

**Sample output:**

```text
.  ..  .bashrc  .profile  deploy.sh  devops  myapp.war  test.txt
```

```bash
ls -lh
```

**Sample output:**

```text
-rw-r--r-- 1 ec2-user ec2-user 5.0K Dec  3 10:02 myapp.war
```

```bash
ls -ltr
```

**Sample output:**

```text
-rwxr-xr-x 1 ec2-user ec2-user   45 Dec  3 10:00 deploy.sh
drwxr-xr-x 2 ec2-user ec2-user 4096 Dec  3 10:01 devops
-rw-r--r-- 1 ec2-user ec2-user 5120 Dec  3 10:02 myapp.war
-rw-r--r-- 1 ec2-user ec2-user    0 Dec  3 10:03 test.txt
```

```bash
ls -R
```

**Sample output:**

```text
.:
deploy.sh  devops  myapp.war  test.txt

./devops:
linux
```

| Command | What it shows |
|---|---|
| `ls` | Files and directories |
| `ls -l` | Detailed information |
| `ls -a` | Hidden files also |
| `ls -lh` | File sizes in human-readable format |
| `ls -ltr` | Sorted by modification time, older entries first |
| `ls -R` | Directories recursively |

**Real-world use:** check whether the application WAR file is inside the Tomcat `webapps` directory.

```bash
ls -lh /opt/apache-tomcat-9.0.124/webapps/
```

**Sample output:**

```text
total 8.0K
drwxr-x--- 7 root root 4.0K Dec  2 11:00 ROOT
drwxr-x--- 5 root root 4.0K Dec  2 11:00 manager
-rw-r--r-- 1 root root  44K Dec  3 10:30 facebook-20.1.0.war
```

- The list depends on what is deployed on your server.

### 2.3 `cd` — change directory

```bash
cd /home/ec2-user
pwd
```

**Sample output:**

```text
/home/ec2-user
```

- Moves to the `ec2-user` directory.

```bash
cd ..
pwd
```

**Sample output:**

```text
/home
```

- Moves one level back (to the parent directory).

```bash
cd /
pwd
```

**Sample output:**

```text
/
```

- Moves to the root directory.

```bash
cd ~
pwd
```

**Sample output:**

```text
/home/ec2-user
```

- Moves to the current user's home directory.

```bash
cd -
```

**Sample output:**

```text
/
```

- Moves to the previous working directory and prints its path.

**Real-world use:** move to the Jenkins workspace.

```bash
cd /var/lib/jenkins/workspace/
pwd
```

**Sample output:**

```text
/var/lib/jenkins/workspace
```

### 2.4 `clear` — clear the terminal

```bash
clear
```

**Sample output:**

```text
(the screen becomes empty)
```

- Shortcut: `Ctrl + L`.

### 2.5 `history` — command history

```bash
history
```

**Sample output:**

```text
    1  pwd
    2  ls -l
    3  cd /var/lib/jenkins/workspace/
    4  history
```

```bash
history 10
```

**Sample output:**

```text
   95  df -h
   96  free -h
   ...
  104  history 10
```

- `history 10` shows the last 10 commands.
- The commands depend on what you typed.
- Real-world use: find a command you ran earlier during troubleshooting.

---

## 3. File and Directory Management

### 3.1 `mkdir` — make directory

```bash
mkdir devops
ls
```

**Sample output:**

```text
devops
```

```bash
mkdir project1 project2
ls
```

**Sample output:**

```text
devops  project1  project2
```

```bash
mkdir -p devops/linux/commands
ls -R devops
```

**Sample output:**

```text
devops:
linux

devops/linux:
commands

devops/linux/commands:
```

- `mkdir devops` creates one directory.
- `mkdir project1 project2` creates two directories.
- `mkdir -p` creates the parent directories if they do not exist.
- Real-world use: create a directory for deployment scripts.

### 3.2 `touch` — create an empty file

```bash
touch test.txt
touch deploy.sh
ls -l test.txt deploy.sh
```

**Sample output:**

```text
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:05 deploy.sh
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:05 test.txt
```

- `touch test.txt` creates `test.txt` if it does not exist.
- `touch deploy.sh` creates a deployment shell script file.

### 3.3 `cat` — display file content

```bash
echo "Welcome to DevOps" > test.txt
cat test.txt
```

**Sample output:**

```text
Welcome to DevOps
```

```bash
echo "Linux is fun" > file2.txt
cat test.txt file2.txt
```

**Sample output:**

```text
Welcome to DevOps
Linux is fun
```

```bash
cat -n test.txt
```

**Sample output:**

```text
     1	Welcome to DevOps
```

- `cat file1 file2` shows both files.
- `cat -n` adds line numbers.
- Real-world use: check configuration files and scripts.

```bash
cat /etc/os-release
```

**Sample output:**

```text
NAME="Amazon Linux"
VERSION="2023"
ID="amzn"
ID_LIKE="fedora"
VERSION_ID="2023"
PRETTY_NAME="Amazon Linux 2023"
...
```

- The OS name and version depend on your server.

### 3.4 `less` — view large files

```bash
less application.log
```

**Sample output:**

```text
(the file opens page by page; press q to quit)
```

| Key | Action |
|---|---|
| Space | Next page |
| `b` | Previous page |
| `/word` | Search for a word |
| `q` | Quit |

- Real-world use: read large Jenkins or application log files.

### 3.5 `head` — first lines

```bash
head application.log
```

**Sample output:**

```text
2026-12-03 10:00:01 INFO  Server starting
2026-12-03 10:00:02 INFO  Loading configuration
...
```

```bash
head -20 application.log
```

**Sample output:**

```text
(the first 20 lines of the file)
```

- By default, `head` shows the first 10 lines.
- `head -20` shows the first 20 lines.

### 3.6 `tail` — last lines

```bash
tail application.log
```

**Sample output:**

```text
2026-12-03 10:45:10 INFO  Request processed
...
```

```bash
tail -50 application.log
```

**Sample output:**

```text
(the last 50 lines of the file)
```

```bash
tail -f application.log
```

**Sample output:**

```text
(new log lines appear live; press Ctrl + C to stop)
```

- By default, `tail` shows the last 10 lines.
- `tail -50` shows the last 50 lines.
- `tail -f` keeps showing new log entries as they arrive.
- Real-world use: watch Tomcat logs while you deploy an application.

```bash
tail -f /opt/apache-tomcat-9.0.124/logs/catalina.out
```

**Sample output:**

```text
03-Dec-2026 10:50:12.345 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in [1234] milliseconds
```

### 3.7 `cp` — copy files

```bash
cp source.txt destination.txt
ls
```

**Sample output:**

```text
destination.txt  source.txt
```

```bash
sudo cp myapp.war /opt/apache-tomcat-9.0.124/webapps/
ls /opt/apache-tomcat-9.0.124/webapps/
```

**Sample output:**

```text
ROOT  manager  myapp.war
```

```bash
cp -r project1 project2
ls project2
```

**Sample output:**

```text
project1
```

- `cp myapp.war .../webapps/` copies the WAR file into the Tomcat `webapps` directory.
- `cp -r` copies a directory recursively.
- If `project2` already exists, `cp -r project1 project2` puts `project1` inside it.

### 3.8 `mv` — move or rename files

```bash
mv old.txt new.txt
ls
```

**Sample output:**

```text
new.txt
```

```bash
sudo mv myapp.war /opt/apache-tomcat-9.0.124/webapps/
ls /opt/apache-tomcat-9.0.124/webapps/
```

**Sample output:**

```text
ROOT  manager  myapp.war
```

- `mv old.txt new.txt` renames a file.
- `mv myapp.war .../webapps/` moves the file to another directory.

### 3.9 `rm` — remove files

```bash
rm test.txt
```

**Sample output:**

```text
(no output when the file is removed)
```

```bash
rmdir empty-directory
```

**Sample output:**

```text
(no output when the empty directory is removed)
```

```bash
rm -r directory-name
```

**Sample output:**

```text
(no output when the directory and its contents are removed)
```

```bash
rm -rf directory-name
```

**Sample output:**

```text
(no output, and no error even if the name does not exist)
```

- `rm` removes a file.
- `rmdir` removes an empty directory.
- `rm -r` removes a directory and its contents.
- `rm -rf` removes a directory and its contents by force, without asking.
- Be very careful with `rm -rf`, especially with root privileges.
- Be very careful with `rm -rf` when you use variables in scripts.
- Real-world use: remove temporary files from a build workspace.

---

## 4. File Searching Commands

### 4.1 `find` — search files and directories

```bash
find /home/ec2-user -name "test.txt"
```

**Sample output:**

```text
/home/ec2-user/test.txt
```

```bash
find /var/log -name "*.log"
```

**Sample output:**

```text
/var/log/dpkg.log
/var/log/alternatives.log
/var/log/cloud-init.log
```

```bash
find /opt/apache-tomcat-9.0.124 -name "*.war"
```

**Sample output:**

```text
/opt/apache-tomcat-9.0.124/webapps/facebook-20.1.0.war
```

```bash
find /tmp -type f -mtime +7
```

**Sample output:**

```text
/tmp/old-build.log
/tmp/cache.tmp
```

| Example | Finds |
|---|---|
| `find /home/ec2-user -name "test.txt"` | `test.txt` |
| `find /var/log -name "*.log"` | Log files |
| `find /opt/apache-tomcat-9.0.124 -name "*.war"` | WAR files inside the Tomcat directory |
| `find /tmp -type f -mtime +7` | Regular files modified more than 7 days ago |

- The results depend on the files on your server.
- Real-world use: find a missing application artifact on a server.

### 4.2 `grep` — search text

```bash
grep "ERROR" application.log
```

**Sample output:**

```text
2026-12-03 10:12:44 ERROR Database connection failed
```

```bash
grep -i "error" application.log
```

**Sample output:**

```text
2026-12-03 10:12:44 ERROR Database connection failed
2026-12-03 10:13:01 Error while reading config
```

```bash
grep -n "ERROR" application.log
```

**Sample output:**

```text
42:2026-12-03 10:12:44 ERROR Database connection failed
```

```bash
grep -r "password" /etc/myapp/
```

**Sample output:**

```text
/etc/myapp/app.conf:db.password=<hidden>
```

| Command | What it does |
|---|---|
| `grep "ERROR" file` | Searches for `ERROR` in the file |
| `grep -i` | Case-insensitive search |
| `grep -n` | Shows matching line numbers |
| `grep -r` | Searches recursively in a directory |

- Use `grep -r "password"` carefully, because sensitive data may be in the results.
- Real-world use: find application errors in Tomcat logs.

```bash
grep -i "exception" /opt/apache-tomcat-9.0.124/logs/catalina.out
```

**Sample output:**

```text
java.lang.NullPointerException
```

---

## 5. File Permissions

### 5.1 `chmod` — change file permissions

- `chmod` changes the permissions of a file or directory.
- Every file has three sets of permissions: owner, group, and others.

**Types of users:**

| Letter | User type | Meaning |
|---|---|---|
| `u` | User | The file owner |
| `g` | Group | The group to which the file belongs |
| `o` | Others | Everyone else |
| `a` | All | User, group, and others together |

**Layout of the permissions:**

```text
owner / user    |   group   |   others

   r w x            r w x       r w x
```

**Modes:** a mode can be written in symbolic or numeric (octal) notation.

| Symbol | Permission | Number |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |
| `-` | No permission | 0 |

- Symbolic notation uses the letters `r`, `w`, and `x`.
- Numeric notation uses the numbers 4, 2, and 1.
- We add the numbers to get one digit for each user type.

| Digit | Permission | How we get it |
|---|---|---|
| 7 | Read, write, and execute | 4 + 2 + 1 |
| 6 | Read and write | 4 + 2 |
| 5 | Read and execute | 4 + 1 |
| 4 | Read only | 4 |
| 0 | No permission | 0 |

- A numeric mode has three digits: owner, group, others.
- Example: `755` means owner `7`, group `5`, others `5`.

**Read the permissions in `ls -l`:**

```text
-rwxr-xr-x
```

| Part | Meaning |
|---|---|
| `-` | File type (`-` is a file, `d` is a directory) |
| `rwx` | Owner: read, write, execute = 7 |
| `r-x` | Group: read, execute = 5 |
| `r-x` | Others: read, execute = 5 |

#### Example 1: `chmod 755`

```bash
ls -l deploy.sh
chmod 755 deploy.sh
ls -l deploy.sh
```

**Sample output:**

```text
-rw-r--r-- 1 ec2-user ec2-user 45 Dec  3 10:00 deploy.sh
-rwxr-xr-x 1 ec2-user ec2-user 45 Dec  3 10:00 deploy.sh
```

| Who | Digit | Permission |
|---|---|---|
| Owner | 7 | Read + Write + Execute |
| Group | 5 | Read + Execute |
| Others | 5 | Read + Execute |

- Real-world use: give execute permission to a deployment script.

#### Example 2: `chmod 644`

```bash
chmod 644 application.conf
ls -l application.conf
```

**Sample output:**

```text
-rw-r--r-- 1 ec2-user ec2-user 120 Dec  3 10:00 application.conf
```

| Who | Digit | Permission |
|---|---|---|
| Owner | 6 | Read + Write |
| Group | 4 | Read |
| Others | 4 | Read |

- Real-world use: a configuration file that everyone can read, and only the owner can change.

#### Example 3: `chmod 700`

```bash
chmod 700 backup.sh
ls -l backup.sh
```

**Sample output:**

```text
-rwx------ 1 ec2-user ec2-user 90 Dec  3 10:00 backup.sh
```

| Who | Digit | Permission |
|---|---|---|
| Owner | 7 | Read + Write + Execute |
| Group | 0 | No permission |
| Others | 0 | No permission |

- Real-world use: a script that only the owner may run.

#### Example 4: `chmod 600`

```bash
chmod 600 mykey.pem
ls -l mykey.pem
```

**Sample output:**

```text
-rw------- 1 ec2-user ec2-user 1675 Dec  3 10:00 mykey.pem
```

| Who | Digit | Permission |
|---|---|---|
| Owner | 6 | Read + Write |
| Group | 0 | No permission |
| Others | 0 | No permission |

- Real-world use: an SSH private key must be private to its owner.

- Sizes and dates in the outputs depend on your files.

| Mode | Owner | Group | Others | Typical use |
|---|---|---|---|---|
| `755` | rwx | r-x | r-x | Scripts and programs |
| `644` | rw- | r-- | r-- | Config and text files |
| `700` | rwx | --- | --- | Private scripts |
| `600` | rw- | --- | --- | Private keys |

### 5.2 `chown` — change ownership

```bash
sudo chown ec2-user:ec2-user test.txt
ls -l test.txt
```

**Sample output:**

```text
-rw-r--r-- 1 ec2-user ec2-user 0 Dec  3 10:03 test.txt
```

- It changes the owner and the group to `ec2-user`.

```bash
sudo chown -R tomcat:tomcat /opt/apache-tomcat-9.0.124
```

**Sample output:**

```text
(no output when it works; it fails if the user tomcat does not exist)
```

- `-R` changes ownership recursively.
- Real-world use: give the Tomcat user ownership of the Tomcat installation files.

### 5.3 `chgrp` — change group

```bash
sudo chgrp devops test.txt
ls -l test.txt
```

**Sample output:**

```text
-rw-r--r-- 1 ec2-user devops 0 Dec  3 10:03 test.txt
```

- It changes the group of the file to `devops`.
- The group `devops` must already exist.

### 5.4 `umask` — default permissions

```bash
umask
```

**Sample output:**

```text
0022
```

- It shows the current `umask` value.
- `umask` controls the default permissions of new files and directories.
- The value depends on your system settings.

---

## 6. User Management Commands

### 6.1 `whoami`

```bash
whoami
```

**Sample output:**

```text
ec2-user
```

- It shows the current logged-in user name.

### 6.2 `id`

```bash
id
```

**Sample output:**

```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal)
```

```bash
id ec2-user
```

**Sample output:**

```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal)
```

- `id` shows user ID and group information.
- `id ec2-user` shows the details of the `ec2-user` user.

### 6.3 `who`

```bash
who
```

**Sample output:**

```text
ec2-user pts/0   2026-12-03 10:00 (203.0.113.10)
```

- It shows the users who are logged in now.

### 6.4 `useradd` / `adduser`

```bash
sudo useradd devops
id devops
```

**Sample output:**

```text
uid=1001(devops) gid=1001(devops) groups=1001(devops)
```

```bash
sudo adduser devops
```

**Sample output:**

```text
Adding user `devops' ...
New password:
```

- `useradd` creates a user.
- On Ubuntu, `adduser` creates a user interactively (the sample output above is from Ubuntu).
- On Amazon Linux / RHEL, `adduser` is the same as `useradd`.
- Use one of them for a given user name, not both.

### 6.5 `passwd`

```bash
sudo passwd devops
```

**Sample output:**

```text
Changing password for user devops.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
```

- It sets or changes a user's password.

### 6.6 `usermod`

```bash
sudo usermod -aG docker ec2-user
id ec2-user
```

**Sample output:**

```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal),992(docker)
```

- It changes user account properties.
- This example adds `ec2-user` to the `docker` group.
- `-aG` adds the group without removing the existing groups.

### 6.7 `userdel`

```bash
sudo userdel devops
```

**Sample output:**

```text
(no output when the user is deleted)
```

- It deletes a user account.

### 6.8 `su`

```bash
su - devops
```

**Sample output:**

```text
Password:
[devops@ip-10-0-1-10 ~]$
```

- It switches to another user.

### 6.9 `sudo`

```bash
sudo systemctl restart jenkins
```

**Sample output:**

```text
(no output when the restart works)
```

- It runs a command with elevated privileges, if your user is allowed.
- Real-world use: restart Jenkins or install packages.

---

## 7. System Information Commands

### 7.1 `uname`

```bash
uname -a
```

**Sample output:**

```text
Linux ip-10-0-1-10.ec2.internal 6.1.x-xx.xxx.amzn2023.x86_64 #1 SMP PREEMPT_DYNAMIC x86_64 x86_64 x86_64 GNU/Linux
```

- It shows kernel and machine information.

### 7.2 `hostname`

```bash
hostname
```

**Sample output:**

```text
ip-10-0-1-10.ec2.internal
```

### 7.3 `hostnamectl`

```bash
hostnamectl
```

**Sample output:**

```text
 Static hostname: ip-10-0-1-10.ec2.internal
       Icon name: computer-vm
  Operating System: Amazon Linux 2023
            Kernel: Linux 6.1.x-xx.xxx.amzn2023.x86_64
```

- It shows or changes hostname information on systems that use systemd.

### 7.4 `date`

```bash
date
```

**Sample output:**

```text
Thu Dec  3 10:30:00 UTC 2026
```

### 7.5 `uptime`

```bash
uptime
```

**Sample output:**

```text
 10:30:00 up 2 days,  3:15,  1 user,  load average: 0.05, 0.03, 0.01
```

- It shows how long the server has been running.
- It shows the system load averages.

### 7.6 `lscpu`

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

### 7.7 `free`

```bash
free -h
```

**Sample output:**

```text
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       1.2Gi       1.5Gi        10Mi       1.1Gi       2.4Gi
Swap:             0B          0B          0B
```

- It shows RAM usage.
- Real-world use: check available memory when an application runs slowly.

### 7.8 `top`

```bash
top
```

**Sample output:**

```text
top - 10:30:00 up 2 days,  1 user,  load average: 0.05, 0.03, 0.01
Tasks: 110 total,   1 running, 109 sleeping
%Cpu(s):  1.0 us,  0.5 sy, 98.5 id
MiB Mem :   3900.0 total,   1500.0 free,   1200.0 used
  PID USER      PR  NI    VIRT    RES  %CPU  %MEM  COMMAND
 2345 jenkins   20   0 4500000 650000   1.3  16.0  java
```

| # | `top` helps you check |
|---|---|
| 1 | CPU usage |
| 2 | Memory usage |
| 3 | Running processes |
| 4 | System load |

- Press `q` to exit.
- The numbers change every few seconds.

### 7.9 `ps`

```bash
ps aux
```

**Sample output:**

```text
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.3 168000 12000 ?        Ss   Dec01   0:05 /usr/lib/systemd/systemd --system
jenkins   2345  1.3 16.0 4500000 650000 ?      Ssl  Dec01  30:12 /usr/bin/java ...
```

```bash
ps aux | grep java
```

**Sample output:**

```text
jenkins   2345  1.3 16.0 4500000 650000 ?      Ssl  Dec01  30:12 /usr/bin/java ... jenkins.war
ec2-user  9876  0.0  0.0   8000   900 pts/0   S+   10:31   0:00 grep --color=auto java
```

- `ps aux` shows process information.
- `ps aux | grep java` searches for a particular process.
- The last line is the `grep` command itself.
- Real-world use: check whether the Tomcat or Jenkins Java process is running.

### 7.10 `lsof`

```bash
sudo lsof -i :8080
```

**Sample output:**

```text
COMMAND  PID    USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
java    2345 jenkins  130u  IPv6  12345      0t0  TCP *:http-alt (LISTEN)
```

- It shows open files and network connections.
- If the command is missing, install it with `sudo yum install lsof -y`.
- This example checks which process uses port 8080.
- `http-alt` is the name for port 8080.

---

## 8. Disk and Storage Management

### 8.1 `df` — disk free

```bash
df -h
```

**Sample output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  3.2G  4.8G  40% /
tmpfs           1.9G     0  1.9G   0% /dev/shm
```

- It shows filesystem disk space usage.
- Real-world use: check whether the Jenkins server disk is full.

### 8.2 `du` — disk usage

```bash
du -sh /var/lib/jenkins
```

**Sample output:**

```text
850M	/var/lib/jenkins
```

```bash
du -sh /opt/apache-tomcat-9.0.124
```

**Sample output:**

```text
15M	/opt/apache-tomcat-9.0.124
```

- `du -sh` shows the total size of a directory.
- The first example shows the Jenkins directory size.
- The second example shows the Tomcat directory size.

### 8.3 `lsblk`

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

- It shows the available block devices.
- It helps you check attached disks and partitions.

---

## 9. Networking Commands

### 9.1 `ping`

```bash
ping google.com
```

**Sample output:**

```text
PING google.com (142.250.x.x) 56(84) bytes of data.
64 bytes from ...: icmp_seq=1 ttl=116 time=1.5 ms
64 bytes from ...: icmp_seq=2 ttl=116 time=1.4 ms
^C
--- google.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss
```

- It checks network connection to a host.
- Stop it with `Ctrl + C`.
- IPs and times depend on your network.
- Real-world use: check whether the server can reach another host.

### 9.2 `curl`

```bash
curl http://localhost:8080
```

**Sample output:**

```text
(the HTML page returned by the application)
```

```bash
curl -I http://localhost:8080
```

**Sample output:**

```text
HTTP/1.1 403 Forbidden
Server: Jetty
```

- `curl` talks to URLs and APIs.
- `curl http://localhost:8080` checks the HTTP response of the application on port 8080.
- `curl -I` shows only the response headers.
- The status line depends on the application. A fresh Jenkins may reply `403` until you log in.
- Real-world use: check whether a web application is responding.

### 9.3 `wget`

```bash
wget https://example.com/file.tar.gz
```

**Sample output:**

```text
Saving to: ‘file.tar.gz’
file.tar.gz   100%[=====>]  ...
```

- It downloads files from URLs.
- The size and speed depend on the file and your network.

### 9.4 `ss`

```bash
ss -tulnp
```

**Sample output:**

```text
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
tcp   LISTEN 0      4096         0.0.0.0:22        0.0.0.0:*
tcp   LISTEN 0      50                 *:8080            *:*     users:(("java",pid=2345,fd=130))
```

```bash
sudo ss -lntp | grep 8080
```

**Sample output:**

```text
LISTEN 0 50 *:8080 *:* users:(("java",pid=2345,fd=130))
```

- `ss -tulnp` shows listening ports.
- `ss -lntp | grep 8080` checks whether a process listens on port 8080.

### 9.5 `traceroute`

```bash
traceroute google.com
```

**Sample output:**

```text
traceroute to google.com (142.250.x.x), 30 hops max
 1  10.0.1.1  1.0 ms
 2  * * *
```

- It shows the network route to a destination.
- It may need installation: `sudo yum install traceroute -y`.
- Some networks block traceroute probes, which show as `* * *`.

### 9.6 `nslookup`

```bash
nslookup google.com
```

**Sample output:**

```text
Server:   10.0.0.2
Address:  10.0.0.2#53

Name:     google.com
Address:  142.250.x.x
```

- It checks DNS resolution.
- If the command is missing, install it with `sudo yum install bind-utils -y`.

### 9.7 `hostname -I`

```bash
hostname -I
```

**Sample output:**

```text
10.0.1.10
```

- It shows the IP addresses assigned to the server.

---

## 10. Process Management Commands

### 10.1 `kill`

```bash
kill 1234
```

**Sample output:**

```text
(no output when the signal is sent)
```

- It ends a process by its process ID.
- It sends the default termination signal.

### 10.2 `kill -9`

```bash
kill -9 1234
```

**Sample output:**

```text
(no output when the process is killed)
```

- It forcefully ends a process.
- Use it only when normal termination does not work.

### 10.3 `pkill`

```bash
pkill -f myapplication
```

**Sample output:**

```text
(no output when matching processes are ended)
```

- It ends processes by name or pattern.
- Be careful: it can end many matching processes.

### 10.4 `&`

```bash
./backup.sh &
```

**Sample output:**

```text
[1] 4322
```

- It runs a command in the background.

### 10.5 `jobs`

```bash
jobs
```

**Sample output:**

```text
[1]+  Running                 ./backup.sh &
```

- It shows the background jobs of the current shell.

---

## 11. Service Management: `systemctl`

- `systemctl` manages Linux services on systemd-based systems.

```bash
sudo systemctl start jenkins
sudo systemctl stop jenkins
sudo systemctl restart jenkins
sudo systemctl status jenkins
sudo systemctl enable jenkins
sudo systemctl disable jenkins
systemctl list-units --type=service --state=running
```

**Sample output (for `status`):**

```text
● jenkins.service - Jenkins Continuous Integration Server
     Loaded: loaded (/usr/lib/systemd/system/jenkins.service; enabled)
     Active: active (running) since Wed 2026-12-02 09:00:12 UTC; 1 day ago
   Main PID: 2345 (java)
```

**Sample output (for `list-units`):**

```text
  UNIT                 LOAD   ACTIVE SUB     DESCRIPTION
  crond.service        loaded active running Command Scheduler
  jenkins.service      loaded active running Jenkins Continuous Integration Server
  sshd.service         loaded active running OpenSSH server daemon
```

- `start`, `stop`, `restart`, and `disable` print nothing when they work.
- `enable` prints the link it creates the first time.
- The PID, dates, and service list depend on your server.

| Action | Command |
|---|---|
| Start | `sudo systemctl start jenkins` |
| Stop | `sudo systemctl stop jenkins` |
| Restart | `sudo systemctl restart jenkins` |
| Check status | `sudo systemctl status jenkins` |
| Enable at boot | `sudo systemctl enable jenkins` |
| Disable at boot | `sudo systemctl disable jenkins` |
| List running services | `systemctl list-units --type=service --state=running` |

**Real-world examples:**

```bash
sudo systemctl restart jenkins
sudo systemctl restart tomcat
sudo systemctl restart docker
```

- Service names differ depending on the installation.
- `tomcat` works only if Tomcat is set up as a service.
- Our class install runs from `/opt/apache-tomcat-9.0.124`, so we restart it with `shutdown.sh` and `startup.sh`.

---

## 12. Log Management Commands

### 12.1 `/var/log`

```bash
ls -lh /var/log/
```

**Sample output:**

```text
total 1.0M
drwx------ 2 root root 4.0K Dec  1 08:00 audit
-rw-r--r-- 1 root root  45K Dec  1 08:01 cloud-init.log
-rw-r--r-- 1 root root  30K Dec  3 10:00 dnf.log
drwxr-sr-x 3 root systemd-journal 4.0K Dec  1 08:00 journal
```

| Log file | Used on |
|---|---|
| `/var/log/messages` | RHEL-type systems |
| `/var/log/syslog` | Ubuntu / Debian |
| `/var/log/secure` | RHEL-type systems (authentication) |
| `/var/log/auth.log` | Ubuntu / Debian (authentication) |

- `/var/log` is the common Linux log directory.
- On Amazon Linux 2023, system and login logs go to the journal by default.
- So `/var/log/messages` and `/var/log/secure` may not exist unless `rsyslog` is installed.
- File names and availability depend on the Linux distribution.
- Real-world use: check authentication errors, system errors, and service problems.

---

## 13. Package Management Commands

- Package commands depend on the Linux distribution.

### 13.1 Amazon Linux / RHEL / Fedora

```bash
sudo yum install git -y
sudo yum update -y
sudo yum remove git -y
sudo yum search nginx
```

**Sample output (for `install`):**

```text
Installed:
  git-2.40.1-1.amzn2023.0.3.x86_64
Complete!
```

**Sample output (for `search`):**

```text
nginx.x86_64 : A high performance web server and reverse proxy server
```

| Task | Command |
|---|---|
| Install a package | `sudo yum install git -y` |
| Update packages | `sudo yum update -y` |
| Remove a package | `sudo yum remove git -y` |
| Search a package | `sudo yum search nginx` |


### 13.2 Ubuntu / Debian

```bash
sudo apt update
sudo apt install git -y
sudo apt upgrade -y
sudo apt remove git -y
apt search nginx
```

**Sample output (for `install`):**

```text
Setting up git (1:2.43.0-1ubuntu7) ...
```

**Sample output (for `search`):**

```text
nginx/noble 1.24.0-2ubuntu7 amd64
  small, powerful, scalable web/proxy server
```

| Task | Command |
|---|---|
| Update package information | `sudo apt update` |
| Install a package | `sudo apt install git -y` |
| Upgrade packages | `sudo apt upgrade -y` |
| Remove a package | `sudo apt remove git -y` |
| Search a package | `apt search nginx` |

- Package versions depend on the release and repository.

---

## 14. Archive and Compression Commands

### 14.1 `tar`

```bash
tar -cvf backup.tar project/
```

**Sample output:**

```text
project/
project/app.txt
```

```bash
tar -czvf backup.tar.gz project/
```

**Sample output:**

```text
project/
project/app.txt
```

```bash
tar -xvf backup.tar
```

**Sample output:**

```text
project/
project/app.txt
```

```bash
tar -xzvf backup.tar.gz
```

**Sample output:**

```text
project/
project/app.txt
```

```bash
sudo tar -xzvf backup.tar.gz -C /opt/
```

**Sample output:**

```text
project/
project/app.txt
```

| Task | Command |
|---|---|
| Create a tar archive | `tar -cvf backup.tar project/` |
| Create a gzip-compressed archive | `tar -czvf backup.tar.gz project/` |
| Extract a tar file | `tar -xvf backup.tar` |
| Extract a tar.gz file | `tar -xzvf backup.tar.gz` |
| Extract into a specific directory | `tar -xzvf backup.tar.gz -C /opt/` |

- The listed file names depend on what is inside your archive.

### 14.2 `gzip`

```bash
gzip application.log
ls
```

**Sample output:**

```text
application.log.gz
```

- It compresses a file and creates `application.log.gz`.

### 14.3 `gunzip`

```bash
gunzip application.log.gz
ls
```

**Sample output:**

```text
application.log
```

- It extracts a gzip file.

### 14.4 `zip`

```bash
zip -r backup.zip project/
```

**Sample output:**

```text
  adding: project/ (stored 0%)
  adding: project/app.txt (stored 0%)
```

- It creates a ZIP archive.
- If the command is missing, install it with `sudo yum install zip -y`.

### 14.5 `unzip`

```bash
unzip backup.zip
```

**Sample output:**

```text
Archive:  backup.zip
   creating: project/
  inflating: project/app.txt
```

- It extracts a ZIP archive.
- If the command is missing, install it with `sudo yum install unzip -y`.

---

## 15. Text Processing Commands

### 15.1 `echo`

```bash
echo "Welcome to DevOps"
```

**Sample output:**

```text
Welcome to DevOps
```

- It shows text or variable values.

### 15.2 `tee`

```bash
echo "Deployment started" | tee deploy.log
```

**Sample output:**

```text
Deployment started
```

```bash
echo "Deployment completed" | tee -a deploy.log
cat deploy.log
```

**Sample output:**

```text
Deployment completed
Deployment started
Deployment completed
```

- `tee` shows the output and also writes it to a file.
- `tee -a` appends to the file.

### 15.3 `cut`

```bash
echo "Java,Maven,Jenkins" | cut -d',' -f2
```

**Sample output:**

```text
Maven
```

- It extracts selected fields from text.
- `-d','` sets the separator.
- `-f2` selects the second field.

### 15.4 `sort`

```bash
sort names.txt
```

**Sample output:**

```text
Anil
Ravi
Suresh
```

- It sorts lines.
- The output depends on the content of `names.txt`.

### 15.5 `wc`

```bash
wc -l application.log
```

**Sample output:**

```text
1250 application.log
```

- It counts lines, words, and characters.
- `-l` counts lines.

### 15.6 `sed`

```bash
sed 's/dev/prod/g' config.txt
```

**Sample output:**

```text
environment=prod
```

- It searches and replaces text.
- It shows the text with `dev` replaced by `prod`.
- It does not change the original file.
- The output depends on the content of `config.txt`.

---

## 16. vi / vim Editor

- `vi` and `vim` are text editors that run inside the terminal.
- On a server there is no mouse, so we edit config files, scripts, and YAML files with `vim`.
- If `vim` is missing, install it with `sudo yum install vim-enhanced -y`.
- `vi` usually works without any installation.

### 16.1 Basic commands: insert, save, quit

| Command | Action |
|---|---|
| `i` | Enters Insert mode, so you can type text |
| `Esc` | Leaves Insert mode, back to Normal / Command mode |
| `:w` | Writes (saves) the file |
| `:q` | Quits the editor |
| `:wq!` | Saves and quits, forcefully (even overriding read-only warnings) |

**Sample output:**

```text
$ vim b18file
(opens the file — starts in Normal mode)
i
(now in Insert mode — you can type)
Welcome to AWS DevOps
Esc
:wq!
"b18file" 1L, 22C written
$
```

- The file name `b18file` is only an example.
- `1L, 22C` means 1 line and 22 characters were written.

### 16.2 Navigation and editing commands

- These go beyond `i`, `Esc`, and `:wq`.
- This is where `vim` becomes faster than a normal editor once your fingers get used to it.
- Type all of these in **Normal mode**.
- Press `Esc` first.
- In Insert mode, these letters would be typed into the file as text.

| Command | Action |
|---|---|
| `gg` | Jump to the top (first line) of the file |
| `G` | Jump to the bottom (last line) of the file |
| `yy` | Copy (yank) the current line |
| `n` + `yy` | Copy `n` lines. Example: `3yy` copies 3 lines starting from the cursor |
| `p` | Paste after the cursor. It pastes whatever was last yanked or deleted |
| `dd` | Delete (cut) the current line. The line is also copied, so `p` can paste it elsewhere |
| `n` + `dd` | Delete `n` lines. Example: `3dd` deletes 3 lines |
| `u` | Undo the last change |
| `dw` | Delete a single word |
| `:set nu` | Show line numbers on the left |
| `:set nonu` | Hide line numbers again |
| `/pattern` | Search forward for `pattern`. Examples: `/madhu`, `/touch`, `/useradd` |
| `n` (after a search) | Jump to the next occurrence of the last search |

**Sample output: searching inside a file**

```text
$ vim notes.txt

:set nu
  1 useradd madhu
  2 passwd madhu
  3 touch mcfile
  4 su - madhu
  5 userdel madhu

/madhu
  1 useradd madhu    <-- cursor jumps here (first match)

n
  4 su - madhu        <-- next match

n
  5 userdel madhu     <-- next match after that
```

**Sample output: copying and moving a line**

```text
Before (cursor on line 2):
  1 line one
  2 line two
  3 line three

yy      → copies "line two"
G       → jump to last line
p       → pastes "line two" after it

After:
  1 line one
  2 line two
  3 line three
  4 line two
```

**Real-world example:** editing a Jenkinsfile or a Kubernetes YAML manifest directly over SSH.

- A Jenkinsfile has 200 lines and you must check a stage block near the bottom.
- Do not scroll line by line.
- `G` jumps straight to the end.
- `gg` jumps straight back to the top.
- A teammate says there is a typo in the line with `useradd`.
- `/useradd` finds it instantly, so you do not need to read the whole file.
- `dd` then `p` moves a line up or down in a YAML file.
- Cut the line with `dd`, move the cursor, and paste it back with `p`.

**More examples:**

- Run `:set nu` before you report a bug, so you can say "the problem is on line 42" and not "somewhere in the middle of the file".
- Run `5dd` to delete 5 lines in one shot, for example to remove an old, unused block of environment variables from a config file.
- Run `/ERROR` inside a large log file opened in `vim` to jump straight to the first occurrence of `ERROR`.

---

## 17. Redirection and Pipe Operators

- These are very important for DevOps engineers.

### 17.1 `>` redirect output

```bash
echo "Hello DevOps" > test.txt
cat test.txt
```

**Sample output:**

```text
Hello DevOps
```

- It writes output into `test.txt`.
- If the file exists, the old content is replaced.

### 17.2 `>>` append output

```bash
echo "New line" >> test.txt
cat test.txt
```

**Sample output:**

```text
Hello DevOps
New line
```

- It adds output at the end of the file.

### 17.3 `<` input redirection

```bash
sort < names.txt
```

**Sample output:**

```text
Anil
Ravi
Suresh
```

- It takes input from `names.txt`.

### 17.4 `|` pipe

```bash
ps aux | grep java
```

**Sample output:**

```text
jenkins   2345  1.3 16.0 4500000 650000 ?      Ssl  Dec01  30:12 /usr/bin/java ...
```

```bash
df -h | grep /dev/
```

**Sample output:**

```text
/dev/nvme0n1p1  8.0G  3.2G  4.8G  40% /
```

- A pipe passes the output of one command as input to another.
- `ps aux | grep java` shows Java-related processes.
- `df -h | grep /dev/` filters disk information.

| Operator | Meaning |
|---|---|
| `>` | Write output to a file (replaces content) |
| `>>` | Append output to a file |
| `<` | Take input from a file |
| `\|` | Pass output to another command |

---

## 18. Environment Variables

### 18.1 `printenv`

```bash
printenv
```

**Sample output:**

```text
USER=ec2-user
HOME=/home/ec2-user
SHELL=/bin/bash
PATH=/home/ec2-user/.local/bin:/home/ec2-user/bin:/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin
...
```

- It shows the environment variables.

### 18.2 `echo $PATH`

```bash
echo $PATH
```

**Sample output:**

```text
/home/ec2-user/.local/bin:/home/ec2-user/bin:/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin
```

- It shows the paths where Linux looks for commands.

### 18.3 `export`

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
echo $JAVA_HOME
```

**Sample output:**

```text
/usr/lib/jvm/java-21-amazon-corretto
```

- It creates or exports an environment variable.
- The Java path depends on how Java is installed on your server.

### 18.4 `which`

```bash
which java
```

**Sample output:**

```text
/usr/bin/java
```

- It shows the location of a command.

### 18.5 `whereis`

```bash
whereis java
```

**Sample output:**

```text
java: /usr/bin/java /usr/share/java
```

- It locates the binary, source, and manual files of a command.
- Real-world use: check the Java and Maven paths before you configure Jenkins.

---

## 19. Cron Job Commands

- Cron schedules tasks automatically.

```bash
crontab -e
```

**Sample output:**

```text
(an editor opens so you can add or change cron entries)
```

```bash
crontab -l
```

**Sample output:**

```text
*/5 * * * * /home/ec2-user/health-check.sh
0 2 * * * /home/ec2-user/backup.sh
0 5 * * 0 /home/ec2-user/backup.sh
```

| Example | Entry | Meaning |
|---|---|---|
| 1 | `*/5 * * * * /home/ec2-user/health-check.sh` | Every 5 minutes |
| 2 | `0 2 * * * /home/ec2-user/backup.sh` | Daily at 2 AM |
| 3 | `0 5 * * 0 /home/ec2-user/backup.sh` | Every Sunday at 5 AM |

- `crontab -e` edits the cron jobs.
- `crontab -l` lists the cron jobs.
- Real-world use: schedule automatic backups, log cleanup, and server monitoring.
- The cron service is `crond` on Amazon Linux / RHEL, so use `sudo systemctl status crond` to check it.
- If `crontab` is missing, install it with `sudo yum install cronie -y`, then start and enable `crond`.

---

## 20. Important DevOps Troubleshooting Commands

### Problem: application is not running

```bash
ps aux | grep java
sudo tail -50 /opt/apache-tomcat-9.0.124/logs/catalina.out
```

**Sample output:**

```text
ec2-user  9876  0.0  0.0   8000   900 pts/0   S+   10:31   0:00 grep --color=auto java
```

- If only the `grep` line appears, the Java process is not running.
- If Tomcat runs as a service, also run `sudo systemctl status tomcat`.

| Step | Command | Checks |
|---|---|---|
| 1 | `ps aux \| grep java` | Process |
| 2 | `sudo systemctl status tomcat` | Service (if Tomcat is a service) |
| 3 | `sudo tail -50 .../catalina.out` | Logs |

### Problem: port 8080 is not working

```bash
sudo ss -lntp | grep 8080
curl -I http://localhost:8080
```

**Sample output:**

```text
LISTEN 0 50 *:8080 *:* users:(("java",pid=2345,fd=130))
HTTP/1.1 403 Forbidden
```

- The first command checks the port.
- The second command checks the HTTP response.
- Our class setup uses 8080 for Jenkins and 8081 for Tomcat.

### Problem: disk space is full

```bash
df -h
sudo du -sh /var/*
```

**Sample output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  7.9G  100M  99% /
1.2G	/var/cache
5.8G	/var/lib
```

- `df -h` checks the disk.
- `du -sh /var/*` finds the large directories.

### Problem: server memory is high

```bash
free -h
top
```

**Sample output:**

```text
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       3.6Gi        50Mi        10Mi       150Mi        80Mi
```

- `free -h` checks memory.
- `top` shows the processes that use it.

### Problem: Java version is incorrect

```bash
java -version
which java
```

**Sample output:**

```text
openjdk version "21.0.x" ...
/usr/bin/java
```

- `java -version` shows the Java version.
- `which java` shows the Java path.

### Problem: Jenkins is not running

```bash
sudo systemctl status jenkins
sudo systemctl restart jenkins
```

**Sample output:**

```text
● jenkins.service - Jenkins Continuous Integration Server
     Active: active (running) since Thu 2026-12-03 10:40:00 UTC; 5s ago
```

- The first command checks the service.
- The second command restarts it.

---

## 21. Real-world DevOps Scenario

**Scenario:** a Java application on an AWS EC2 Linux server is not accessible.

| Step | Task | Command |
|---|---|---|
| 1 | Check server information | `hostname` and `uptime` |
| 2 | Check memory | `free -h` |
| 3 | Check disk space | `df -h` |
| 4 | Check the Java process | `ps aux \| grep java` |
| 5 | Check Tomcat status | `sudo systemctl status tomcat` (if it is a service) |
| 6 | Check the port | `sudo ss -lntp \| grep 8081` |
| 7 | Check application logs | `sudo tail -f /opt/apache-tomcat-9.0.124/logs/catalina.out` |
| 8 | Test the application locally | `curl -I http://localhost:8081` |
| 9 | Restart Tomcat if required | `sudo systemctl restart tomcat` or `shutdown.sh` then `startup.sh` |
| 10 | Verify again | `sudo systemctl status tomcat` and `curl -I http://localhost:8081` |

```bash
hostname
uptime
free -h
df -h
ps aux | grep java
sudo ss -lntp | grep 8081
curl -I http://localhost:8081
```

**Sample output:**

```text
ip-10-0-1-10.ec2.internal
 10:45:00 up 2 days,  3:15,  1 user,  load average: 0.05, 0.03, 0.01
               total        used        free
Mem:           3.8Gi       1.2Gi       1.5Gi
/dev/nvme0n1p1  8.0G  3.2G  4.8G  40% /
tomcat    5678  0.8 10.0 ... /usr/bin/java ... org.apache.catalina.startup.Bootstrap start
LISTEN 0 100 *:8081 *:* users:(("java",pid=5678,fd=45))
HTTP/1.1 200
```

- This is a basic Linux troubleshooting workflow.
- Values depend on your server.

---

## 22. Most Important Commands to Remember

- These are the commands a DevOps engineer uses most in daily server administration and troubleshooting.

| Command | Purpose | Practical DevOps task |
|---|---|---|
| `pwd` | Current directory | Check where you are before you run scripts |
| `ls -l` | List detailed files | See permissions, owner, and size |
| `ls -a` | Show hidden files | See files that start with a dot |
| `ls -ltr` | List files, older first | Find recently modified files |
| `cd` | Change directory | Move to the Jenkins workspace or Tomcat directory |
| `mkdir` | Create directory | Create a directory for deployment scripts |
| `touch` | Create file | Create an empty script or test file |
| `cat` | Display file | Check configuration files and scripts |
| `less` | View large file | Read large Jenkins or application logs |
| `cp` | Copy file | Copy a WAR file into the Tomcat `webapps` directory |
| `mv` | Move / rename file | Move or rename a file or artifact |
| `rm` | Remove file | Remove temporary files from a build workspace |
| `find` | Search files | Locate WAR, JAR, and log files |
| `grep` | Search text | Find errors in application logs |
| `chmod` | Change permissions | Give scripts execute permission |
| `chown` | Change ownership | Fix file ownership |
| `whoami` | Current username | Check which user you are |
| `id` | User and group information | Check the groups of a user |
| `ps aux` | List processes | Find running applications |
| `top` | Monitor processes | Monitor CPU and processes |
| `free -h` | Check memory | Check RAM |
| `df -h` | Check disk space | Check whether the disk is full |
| `du -sh` | Check directory size | Find directory size |
| `hostname -I` | Check IP address | Find the server IP address |
| `ping` | Test connectivity | Check whether the server can reach another host |
| `curl` | Test URL / API | Check whether a web application is responding |
| `curl -I` | Show HTTP response headers | Test application HTTP response |
| `ss -tulnp` | Check listening sockets | Check listening ports |
| `systemctl` | Manage services | Start, stop, and restart services |
| `tail -f` | Monitor logs | Monitor logs live |
| `crontab -e` | Edit cron jobs | Schedule backups and health checks |
| `vim` | Edit files | Edit config files and scripts over SSH |
| `tar` | Archive files | Create and extract backups |
| `java -version` | Check Java version | Check the Java version before you configure Jenkins |
| `mvn -version` | Check Maven version | Check the Maven version before a build |

---

## 23. Easy memory trick

| Group | Commands |
|---|---|
| File management | `ls`, `cd`, `pwd`, `mkdir`, `touch`, `cp`, `mv`, `rm` |
| File searching | `find`, `grep` |
| Permissions | `chmod`, `chown`, `chgrp` |
| User management | `whoami`, `id`, `useradd`, `passwd`, `usermod`, `sudo` |
| System monitoring | `top`, `ps`, `free`, `df`, `du`, `uptime` |
| Networking | `hostname -I`, `ping`, `curl`, `wget`, `ss`, `nslookup` |
| Service management | `systemctl` |
| Log management | `cat`, `less`, `head`, `tail`, `grep` |
| Editing files | `vim` |
| Automation | `crontab` |
| Archiving | `tar`, `gzip`, `zip`, `unzip` |

- **`find` looks for the file. `grep` looks inside the file.** Find the box, then grep reads the paper inside.
- **`cp` = copy, `mv` = cut and paste or rename.** After `mv`, the old place is empty.
- **`>` = replace. `>>` = add at the end.** Two arrows go to the end of the file.
- **vim: `i` = type, `Esc` = stop typing, `:wq!` = save and leave.** Commands like `dd` and `yy` work only after `Esc`.
- **`yy` = copy, `dd` = cut, `p` = paste.** The double letter means "the whole line".
- **`chmod` = who may do what. `chown` = who owns it.** "Mod" is mode, "own" is owner.
- **Permission numbers: r = 4, w = 2, x = 1.** Add them: 7 = 4+2+1, 6 = 4+2, 5 = 4+1, 4 = 4.
- **Read `755` as three digits: owner, group, others.** The first digit is the owner.
- **`df` = disk free (whole disk). `du` = disk usage (one folder).**
- **`kill` asks the process to stop. `kill -9` forces it.** Ask first, force last.
- **`ss -tulnp` = "TCP, UDP, Listening, Numbers, Process".**
- **Troubleshooting order:** process, service, port, logs, restart, verify.

---

## 24. Quick Recap Table

| Area | Key commands | Example |
|---|---|---|
| Navigation | `pwd`, `ls`, `cd`, `clear`, `history` | `cd /var/lib/jenkins/workspace/` |
| Files | `mkdir`, `touch`, `cat`, `less`, `head`, `tail`, `cp`, `mv`, `rm` | `tail -f application.log` |
| Search | `find`, `grep` | `grep -i "error" application.log` |
| Permissions | `chmod`, `chown`, `chgrp`, `umask` | `chmod 755 deploy.sh` |
| Users | `whoami`, `id`, `who`, `useradd`, `passwd`, `usermod`, `userdel`, `su`, `sudo` | `sudo usermod -aG docker ec2-user` |
| System info | `uname`, `hostname`, `date`, `uptime`, `lscpu`, `free`, `top`, `ps`, `lsof` | `free -h` |
| Disk | `df`, `du`, `lsblk` | `df -h` |
| Network | `ping`, `curl`, `wget`, `ss`, `traceroute`, `nslookup`, `hostname -I` | `sudo ss -lntp \| grep 8080` |
| Processes | `kill`, `kill -9`, `pkill`, `&`, `jobs` | `./backup.sh &` |
| Services | `systemctl` | `sudo systemctl restart jenkins` |
| Logs | `/var/log` | `ls -lh /var/log/` |
| Packages | `yum`, `apt` | `sudo yum install git -y` |
| Archives | `tar`, `gzip`, `gunzip`, `zip`, `unzip` | `tar -czvf backup.tar.gz project/` |
| Text tools | `echo`, `tee`, `cut`, `sort`, `wc`, `sed` | `wc -l application.log` |
| Redirection | `>`, `>>`, `<`, `\|` | `ps aux \| grep java` |
| Variables | `printenv`, `echo $PATH`, `export`, `which`, `whereis` | `which java` |
| Editor | `vim` | `vim b18file` |
| Cron | `crontab -e`, `crontab -l` | `0 2 * * * /home/ec2-user/backup.sh` |
