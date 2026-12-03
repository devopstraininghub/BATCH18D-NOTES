# Linux Basic Commands for DevOps Engineers: Part 2

**Topic:** File viewing and copying, search, permissions, processes, networking, services, logs, packages, archives, text tools, vim search, redirection, variables, cron, and troubleshooting

Friends, on 3 December we covered the first set of Linux commands: files and directories, vim basics, packages, `tar`, services, users, the filesystem layout, and disk checks. Today we cover the rest of the daily commands. We finish with a troubleshooting workflow you can use on a real server.

- Sample outputs below use an Amazon Linux 2023 server (RHEL style) with the user `ec2-user`.
- User names, paths, sizes, dates, IPs, and versions on your server will be different.

---

## 1. File Viewing, Copying and Moving

### 1.1 `less` — view large files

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

### 1.2 `head` — first lines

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

### 1.3 `tail` — last lines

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

### 1.4 `cp` — copy files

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

### 1.5 `mv` — move or rename files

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

---

## 2. File Searching Commands

### 2.1 `find` — search files and directories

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

### 2.2 `grep` — search text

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

## 3. File Permissions

### 3.1 `chmod` — change file permissions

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

### 3.2 `chown` — change ownership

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

---

## 4. Logged-in Users

### 4.1 `who`

```bash
who
```

**Sample output:**

```text
ec2-user pts/0   2026-12-03 10:00 (203.0.113.10)
```

- It shows the users who are logged in now.

---

## 5. Process and Open Port Information

### 5.1 `ps`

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

### 5.2 `lsof`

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

## 6. Networking Commands

### 6.1 `ping`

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

### 6.2 `curl`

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

### 6.3 `ss`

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

### 6.4 `traceroute`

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

### 6.5 `nslookup`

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

---

## 7. Process Management Commands

### 7.1 `kill`

```bash
kill 1234
```

**Sample output:**

```text
(no output when the signal is sent)
```

- It ends a process by its process ID.
- It sends the default termination signal.

### 7.2 `kill -9`

```bash
kill -9 1234
```

**Sample output:**

```text
(no output when the process is killed)
```

- It forcefully ends a process.
- Use it only when normal termination does not work.

### 7.3 `pkill`

```bash
pkill -f myapplication
```

**Sample output:**

```text
(no output when matching processes are ended)
```

- It ends processes by name or pattern.
- Be careful: it can end many matching processes.

### 7.4 `&`

```bash
./backup.sh &
```

**Sample output:**

```text
[1] 4322
```

- It runs a command in the background.

---

## 8. Service Management: `systemctl`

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

## 9. Log Management Commands

### 9.1 `/var/log`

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

## 10. Package Management Commands

- Package commands depend on the Linux distribution.

### 10.1 Amazon Linux / RHEL / Fedora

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


### 10.2 Ubuntu / Debian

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

## 11. Archive and Compression Commands

### 11.1 `tar`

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

### 11.2 `gzip`

```bash
gzip application.log
ls
```

**Sample output:**

```text
application.log.gz
```

- It compresses a file and creates `application.log.gz`.

### 11.3 `gunzip`

```bash
gunzip application.log.gz
ls
```

**Sample output:**

```text
application.log
```

- It extracts a gzip file.

### 11.4 `zip`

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

### 11.5 `unzip`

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

## 12. Text Processing Commands

### 12.1 `echo`

```bash
echo "Welcome to DevOps"
```

**Sample output:**

```text
Welcome to DevOps
```

- It shows text or variable values.

### 12.2 `tee`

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

### 12.3 `cut`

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

### 12.4 `sort`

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

### 12.5 `wc`

```bash
wc -l application.log
```

**Sample output:**

```text
1250 application.log
```

- It counts lines, words, and characters.
- `-l` counts lines.

### 12.6 `sed`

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

## 13. vim Editor: Search and Line Numbers

- Type these in **Normal mode**. Press `Esc` first.
- In Insert mode, these letters would be typed into the file as text.

| Command | Action |
|---|---|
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

**Real-world example:** editing a Jenkinsfile or a Kubernetes YAML manifest directly over SSH.

- A teammate says there is a typo in the line with `useradd`.
- `/useradd` finds it instantly, so you do not need to read the whole file.

**More examples:**

- Run `:set nu` before you report a bug, so you can say "the problem is on line 42" and not "somewhere in the middle of the file".
- Run `5dd` to delete 5 lines in one shot, for example to remove an old, unused block of environment variables from a config file.
- Run `/ERROR` inside a large log file opened in `vim` to jump straight to the first occurrence of `ERROR`.

---

## 14. Redirection and Pipe Operators

- These are very important for DevOps engineers.

### 14.1 `>` redirect output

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

### 14.2 `>>` append output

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

### 14.3 `<` input redirection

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

### 14.4 `|` pipe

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

## 15. Environment Variables

### 15.1 `printenv`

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

### 15.2 `echo $PATH`

```bash
echo $PATH
```

**Sample output:**

```text
/home/ec2-user/.local/bin:/home/ec2-user/bin:/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin
```

- It shows the paths where Linux looks for commands.

### 15.3 `export`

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

### 15.4 `which`

```bash
which java
```

**Sample output:**

```text
/usr/bin/java
```

- It shows the location of a command.

### 15.5 `whereis`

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

## 16. Cron Job Commands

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

## 17. Important DevOps Troubleshooting Commands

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

## 18. Real-world DevOps Scenario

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

## 19. Most Important Commands to Remember

- These are the commands a DevOps engineer uses most in daily server administration and troubleshooting.

| Command | Purpose | Practical DevOps task |
|---|---|---|
| `less` | View large file | Read large Jenkins or application logs |
| `head` | Show first lines | Check the start of a log or config file |
| `tail -f` | Monitor logs | Monitor logs live |
| `cp` | Copy file | Copy a WAR file into the Tomcat `webapps` directory |
| `mv` | Move / rename file | Move or rename a file or artifact |
| `find` | Search files | Locate WAR, JAR, and log files |
| `grep` | Search text | Find errors in application logs |
| `chmod` | Change permissions | Give scripts execute permission (`chmod 755`) |
| `chown` | Change ownership | Fix file ownership |
| `who` | Show logged-in users | See who is logged in to the server |
| `ps aux` | List processes | Find running applications |
| `lsof -i :8080` | Find the process on a port | Check which process uses port 8080 |
| `ping` | Test connectivity | Check whether the server can reach another host |
| `curl` | Test URL / API | Check whether a web application is responding |
| `curl -I` | Show HTTP response headers | Test application HTTP response |
| `ss -tulnp` | Check listening sockets | Check listening ports |
| `traceroute` | Show the network route | Find where a connection stops |
| `nslookup` | Check DNS | Check that a name resolves |
| `kill`, `kill -9` | End a process | Stop a stuck application |
| `pkill` | End processes by name | Stop processes that match a name |
| `&` | Run in background | Run a backup script in the background |
| `systemctl restart` | Restart a service | Restart Jenkins after a change |
| `ls /var/log` | Check the log directory | Check system and authentication logs |
| `yum`, `apt` | Install packages | Update, install, remove, and search packages |
| `tar -czvf / -xzvf` | Compress and extract archives | Create and restore backups |
| `gzip / gunzip` | Compress and extract one file | Compress old log files |
| `zip / unzip` | Create and extract ZIP files | Share a folder as one file |
| `echo / tee` | Show text / save and show text | Write deployment messages to a log |
| `cut / sort / wc` | Pick fields / sort / count | Process text and logs |
| `sed` | Search and replace text | Change `dev` to `prod` in a config |
| vim `/pattern`, `n`, `:set nu` | Search and number lines | Find an error line in a file |
| `>`, `>>`, `<`, `\|` | Redirect and pipe | Save output or send it to another command |
| `printenv / export` | Show / set variables | Set `JAVA_HOME` |
| `which / whereis` | Find a command | Check Java and Maven paths |
| `crontab -e` | Edit cron jobs | Schedule backups and health checks |
| `java -version` | Check Java version | Check the Java version before you configure Jenkins |
| `mvn -version` | Check Maven version | Check the Maven version before a build |

---

## 20. Easy memory trick

| Group | Commands |
|---|---|
| File viewing | `less`, `head`, `tail` |
| Copy and move | `cp`, `mv` |
| File searching | `find`, `grep` |
| Permissions | `chmod`, `chown` |
| Processes | `ps`, `lsof`, `kill`, `pkill`, `&` |
| Networking | `ping`, `curl`, `ss`, `traceroute`, `nslookup` |
| Service management | `systemctl` |
| Log management | `/var/log`, `less`, `head`, `tail`, `grep` |
| Packages | `yum`, `apt` |
| Archiving | `tar`, `gzip`, `zip`, `unzip` |
| Text tools | `echo`, `tee`, `cut`, `sort`, `wc`, `sed` |
| Automation | `crontab` |

- **`find` looks for the file. `grep` looks inside the file.** Find the box, then grep reads the paper inside.
- **`cp` = copy, `mv` = cut and paste or rename.** After `mv`, the old place is empty.
- **`>` = replace. `>>` = add at the end.** Two arrows go to the end of the file.
- **`chmod` = who may do what. `chown` = who owns it.** "Mod" is mode, "own" is owner.
- **Permission numbers: r = 4, w = 2, x = 1.** Add them: 7 = 4+2+1, 6 = 4+2, 5 = 4+1, 4 = 4.
- **Read `755` as three digits: owner, group, others.** The first digit is the owner.
- **vim: `/` searches forward, `n` goes to the next match.** Press `Esc` first.
- **`kill` asks the process to stop. `kill -9` forces it.** Ask first, force last.
- **`ss -tulnp` = "TCP, UDP, Listening, Numbers, Process".**
- **Troubleshooting order:** process, service, port, logs, restart, verify.

---

## 21. Quick Recap Table

| Area | Key commands | Example |
|---|---|---|
| File viewing | `less`, `head`, `tail` | `tail -f application.log` |
| Copy and move | `cp`, `mv` | `cp myapp.war /opt/apache-tomcat-9.0.124/webapps/` |
| Search | `find`, `grep` | `grep -i "error" application.log` |
| Permissions | `chmod`, `chown` | `chmod 755 deploy.sh` |
| Logged-in users | `who` | `who` |
| Processes and ports | `ps`, `lsof` | `ps aux \| grep java` |
| Network | `ping`, `curl`, `ss`, `traceroute`, `nslookup` | `sudo ss -lntp \| grep 8080` |
| Process control | `kill`, `kill -9`, `pkill`, `&` | `./backup.sh &` |
| Services | `systemctl` | `sudo systemctl restart jenkins` |
| Logs | `/var/log` | `ls -lh /var/log/` |
| Packages | `yum`, `apt` | `sudo yum install git -y` |
| Archives | `tar`, `gzip`, `gunzip`, `zip`, `unzip` | `tar -czvf backup.tar.gz project/` |
| Text tools | `echo`, `tee`, `cut`, `sort`, `wc`, `sed` | `wc -l application.log` |
| vim | `dw`, `:set nu`, `/pattern`, `n` | `/ERROR` |
| Redirection | `>`, `>>`, `<`, `\|` | `ps aux \| grep java` |
| Variables | `printenv`, `echo $PATH`, `export`, `which`, `whereis` | `which java` |
| Cron | `crontab -e`, `crontab -l` | `0 2 * * * /home/ec2-user/backup.sh` |
