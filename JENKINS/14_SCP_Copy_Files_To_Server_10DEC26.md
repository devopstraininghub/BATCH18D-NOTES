# SCP: Copy Files to a Remote Server

**Topic:** Using the `scp` command to copy files from your machine to a Linux server

Friends, last time we learned Java, JDK, and `JAVA_HOME`. Today we meet a classic SDLC problem: the same code works in one environment but fails in another. To fix it on our Linux Jenkins server, we must move a JDK file from our laptop to the server. For that we use `scp`.

---

## 1. The Classic Problem

- Same code works in one environment but not in another.
- Example: the game-of-life project works on a Windows machine but not on a Linux machine.
- The cause is often a different Java version.
- To fix it, we install the right Java on the Linux server (next file).
- The Java installer is on our laptop, so we first copy it to the server.

---

## 2. What Is SCP?

- `scp` means Secure Copy.
- It copies files between machines over SSH.
- It uses the same `.pem` key file as SSH login.

**Syntax:**

```bash
scp -i <key-file>.pem <source-path> <user>@<server-address>:<destination-path>
```

| Part | Meaning |
|---|---|
| `scp` | The copy command |
| `-i <key-file>.pem` | The key file used to log in |
| `<source-path>` | The file on your machine |
| `<user>@<server-address>` | The login user and the server |
| `:<destination-path>` | The folder on the server, after the colon |

- Run `scp` on your own machine, not on the server.
- Replace `<server-address>` with the public DNS name of your EC2 server.

---

## 3. Example 1: Copy a Text File

```bash
scp -i <key-file>.pem prabhas.txt ec2-user@<server-address>:/tmp/.
```

**Sample output:**

```text
prabhas.txt                                  100%   12     0.1KB/s   00:00
```

- Sizes and speed depend on your file and network.
- `/tmp/.` means the `/tmp` folder on the server.

**Check on the server:**

```bash
ls /tmp/
```

**Sample output:**

```text
prabhas.txt
```

---

## 4. Example 2: Copy the JDK File

```bash
scp -i <key-file>.pem jdk-8u513-linux-x64.tar.gz ec2-user@<server-address>:/tmp/.
```

**Sample output:**

```text
jdk-8u513-linux-x64.tar.gz                   100%  140MB   9.5MB/s   00:14
```

- Sizes and speed depend on your file and network.
- We copy to `/tmp` because `ec2-user` can write there.
- Next, we move the file to `/opt` as root.

---

## 5. Easy memory trick

- **SCP = SSH + Copy.**
- **Source first, destination second.**
- **The colon `:` after the server name starts the path on the server.**
- **Same `.pem` key as SSH login.**

---

## 6. Quick Recap Table

| Item | Key point |
|---|---|
| Command | `scp` |
| Full form | Secure Copy |
| Runs over | SSH |
| Key option | `-i <key-file>.pem` |
| Order | Source, then destination |
| Destination format | `user@server:/path` |
| Where to run | On your own machine |
| Used for | Moving the JDK file to the Linux server |
