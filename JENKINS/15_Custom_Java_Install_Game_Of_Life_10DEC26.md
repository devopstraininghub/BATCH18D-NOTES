# Custom Java Installation on Linux and the Game of Life Build

**Topic:** Installing Oracle Java 8 by hand on a Linux server and building the game-of-life project with Maven

Friends, we just copied the JDK file to the server with `scp`. Today we install that Java by hand on the Jenkins machine, set `JAVA_HOME`, and build the game-of-life project.

---

## 1. Why a Custom Java Installation?

- The game-of-life project works on a Windows machine.
- It does not work on our Linux machine.
- We observed that OpenJDK 21 and Java 17 do not work for this project.
- The project needs Oracle Java 1.8.
- So we install Oracle Java 1.8 on the Linux Jenkins machine.
- Installing from a `tar.gz` file is called a custom (manual) installation.

---

## 2. Steps Overview

| # | Step |
|---|---|
| 1 | Copy the JDK file to the server with `scp` |
| 2 | Move the file to `/opt` |
| 3 | Extract it |
| 4 | Create `/etc/profile.d/java.sh` |
| 5 | Set `JAVA_HOME` and `PATH` |
| 6 | Load the file with `source` |
| 7 | Verify with `java -version` |

---

## 3. Move and Extract the JDK

Log in as root, then:

```bash
cd /tmp/
ll
mv jdk-8u513-linux-x64.tar.gz /opt/.
cd /opt/
ll
tar -xvf jdk-8u513-linux-x64.tar.gz
ll
```

**Sample output (shortened):**

```text
-rw-r--r--. 1 ec2-user ec2-user 146800000 Dec 10 10:00 jdk-8u513-linux-x64.tar.gz
jdk1.8.0_513/
jdk1.8.0_513/bin/
jdk1.8.0_513/bin/java
jdk1.8.0_513/bin/javac
...
drwxr-xr-x. 8 root root 4096 Dec 10 10:05 jdk1.8.0_513
```

- Sizes, dates, and owners depend on your server.
- `/opt` is the folder for optional and manually installed software.
- The extracted folder is `/opt/jdk1.8.0_513`. This is our `JAVA_HOME`.

**Look inside and check the environment:**

```bash
cd jdk1.8.0_513/
ll
env
cd ..
```

**Sample output (shortened):**

```text
bin  include  jre  lib  man  src.zip
```

- `env` lists the environment variables. `JAVA_HOME` is not there yet.

---

## 4. Set JAVA_HOME and PATH

Create the file:

```bash
vim /etc/profile.d/java.sh
```

Add these two lines:

```bash
export JAVA_HOME=/opt/jdk1.8.0_513
export PATH=${JAVA_HOME}/bin:${PATH}
```

| Line | Meaning |
|---|---|
| `export JAVA_HOME=/opt/jdk1.8.0_513` | Sets the Java installation folder |
| `export PATH=${JAVA_HOME}/bin:${PATH}` | Puts the Java `bin` folder first in `PATH` |

- Files in `/etc/profile.d/` run at login for every user.
- `JAVA_HOME` points to the JDK root folder, not to `bin`.
- Java `bin` goes first in `PATH`, so this Java is found before any other Java.

**Load it into the current session:**

```bash
source /etc/profile.d/java.sh
```

---

## 5. Verify Java

```bash
java -version
```

**Sample output:**

```text
java version "1.8.0_513"
Java(TM) SE Runtime Environment (build 1.8.0_513-b04)
Java HotSpot(TM) 64-Bit Server VM (build 25.513-b04, mixed mode)
```

**Check Maven also:**

```bash
mvn --version
```

**Sample output:**

```text
Apache Maven 3.x.x
Maven home: /usr/share/maven
Java version: 1.8.0_513, vendor: Oracle Corporation
Java home: /opt/jdk1.8.0_513/jre
```

- Maven now uses Java 1.8.
- Versions and paths depend on your server.

---

## 6. Build the Game of Life Project

```bash
git clone https://github.com/wakaleo/game-of-life.git
cd game-of-life/
ll
mvn clean install
ll
cd gameoflife-web/
ll
cd target/
ll
```

**Sample output (shortened):**

```text
[INFO] Reactor Summary:
[INFO] gameoflife ........................ SUCCESS
[INFO] gameoflife-core ................... SUCCESS
[INFO] gameoflife-web .................... SUCCESS
[INFO] BUILD SUCCESS
```

```text
classes  gameoflife.war  gameoflife  maven-archiver
```

- Module names, file names, and timings depend on the project version.
- The WAR file is created inside `gameoflife-web/target/`.
- We have now installed a custom Java on a Linux server and built the game-of-life project.
- The next step is to deploy this WAR to Tomcat.

---

## 7. Easy memory trick

- **Copy (`scp`), Move (`/opt`), Extract (`tar`), Export (`java.sh`), Source, Verify.**
- **`JAVA_HOME` = the JDK folder. `PATH` = its `bin` folder.**
- **Wrong Java version = same code, different result.**

---

## 8. Quick Recap Table

| Item | Key point |
|---|---|
| Problem | Same code works on one machine and fails on another |
| Cause here | Game of life needs Java 1.8, not 17 or 21 |
| JDK file | `jdk-8u513-linux-x64.tar.gz` |
| Install folder | `/opt/jdk1.8.0_513` |
| Config file | `/etc/profile.d/java.sh` |
| Variables | `JAVA_HOME` and `PATH` |
| Load the file | `source /etc/profile.d/java.sh` |
| Verify | `java -version`, `mvn --version` |
| Project | `https://github.com/wakaleo/game-of-life.git` |
| Build command | `mvn clean install` |
| Artifact | `gameoflife.war` in `gameoflife-web/target/` |
