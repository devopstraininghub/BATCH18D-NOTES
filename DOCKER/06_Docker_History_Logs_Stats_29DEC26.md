# Docker History, Container Logs, and Stats

**Topic:** Seeing the layers of an image with `docker history`, reading container logs with `docker logs`, and watching resource use with `docker stats`

Friends, in the last class we dockerized an application and published its port. Today we learn three commands every DevOps engineer uses: one to see how an image was built, one to see what a container is printing, and one to see how much CPU and memory it uses.

---

## 1. `docker history`: See the Layers of an Image

```bash
docker history <imagename>:<tag>
```

**Example:**

```bash
docker pull devopshubg333/batch18d:git_java
docker history devopshubg333/batch18d:git_java
docker history devopshubg333/batch18d:httpd
```

**Sample output (shortened):**

```text
IMAGE          CREATED          CREATED BY                                      SIZE
b7b502b50d4d   10 minutes ago   /bin/bash                                       250MB
8a91a5ce9dd7   30 minutes ago   /bin/bash                                       90MB
0b1ebe5dd426   4 weeks ago      CMD ["/bin/bash"]                               0B
<missing>      4 weeks ago      ADD file:abc123... in /                         160MB
```

| Column | Meaning |
|---|---|
| `IMAGE` | The ID of the layer |
| `CREATED` | When the layer was made |
| `CREATED BY` | The command that made the layer |
| `SIZE` | The size that the layer adds |

- It shows every layer of the image, newest on top.
- It shows which command made each layer, so you can see how an image was built.
- It shows which layer is large.
- Image IDs, commands, and sizes depend on your image.
- `<missing>` is normal for layers that came from a pulled image.

---

## 2. `docker logs`: Read Container Logs

- `docker logs` shows what the main process of a container prints (its standard output and standard error).
- Use it to find out why an application fails or what it is doing.
- It works for running containers and for stopped containers.

**Example container:**

```bash
docker run -d --name web -p 8080:80 nginx
```

**Sample output:**

```text
c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9...
```

### 2.1 All logs

```bash
docker logs web
```

**Sample output (shortened):**

```text
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/29 10:00:00 [notice] 1#1: nginx/1.27.x
2026/12/29 10:00:00 [notice] 1#1: start worker processes
172.17.0.1 - - [29/Dec/2026:10:01:05 +0000] "GET / HTTP/1.1" 200 615
```

### 2.2 Follow the logs live

```bash
docker logs -f web
```

**Sample output:**

```text
172.17.0.1 - - [29/Dec/2026:10:02:10 +0000] "GET / HTTP/1.1" 200 615
172.17.0.1 - - [29/Dec/2026:10:02:14 +0000] "GET /index.html HTTP/1.1" 200 615
```

- `-f` means follow. New lines appear as they are written.
- Press `Ctrl + C` to stop following. The container keeps running.

### 2.3 Last lines only

```bash
docker logs --tail 100 web
```

- It shows only the last 100 lines.
- Use it when the log is very long.

### 2.4 Logs from the last few minutes

```bash
docker logs --since 10m web
```

- It shows only the logs from the last 10 minutes.
- Other units: `s` for seconds, `h` for hours.

| Command | What it does |
|---|---|
| `docker logs <cid>` | Shows all logs |
| `docker logs -f <cid>` | Follows the logs live |
| `docker logs --tail 100 <cid>` | Shows the last 100 lines |
| `docker logs --since 10m <cid>` | Shows the logs from the last 10 minutes |

- `cid` is the container ID or the container name.
- You can combine the options, for example `docker logs -f --tail 50 web`.

### 2.5 Common mistakes with `docker logs`

| Wrong command | What goes wrong | Correct command |
|---|---|---|
| `docker logs tail -f 10 jct` | `tail` is read as a container name | `docker logs --tail 10 jct` |
| `docker logs -10f jct` | `-10f` is not an option | `docker logs --tail 10 jct` |
| `docker logs --tail -f 10 jct` | `--tail` takes `-f` as its number | `docker logs -f --tail 10 jct` |
| `docker logs -f 10 jct` | `10` is read as a container name | `docker logs -f jct` |

**Sample output of a wrong command:**

```text
Error response from daemon: No such container: tail
```

- `-f` takes no value. `--tail` takes a number.
- Use `docker logs --help` to see all the options.
- A container that runs only `bash` (such as `amazonlinux` with `-it`) prints no application logs.
- A container started with `-d` shows its output only through `docker logs`. For example, the Jenkins container prints the first admin password in its log:

```bash
docker logs jct
```

**Sample output (shortened):**

```text
Jenkins initial setup is required. An admin user has been created and a password generated.
Please use the following password to proceed to installation:

<random-generated-password>
```

- The password is different on every start. Do not copy it into notes.

---

## 3. `docker stats`: Watch Resource Use

- `docker stats` shows the resource use of containers in real time.
- It shows CPU, memory, network, and disk I/O.

```bash
docker stats ct3
```

**Sample output:**

```text
CONTAINER ID   NAME   CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O   PIDS
d4e5f6a7b8c9   ct3    0.00%   600KiB / 3.8GiB     0.02%   1.2kB / 0B    0B / 0B     1
```

| Column | Meaning |
|---|---|
| `CPU %` | The share of CPU that the container uses |
| `MEM USAGE / LIMIT` | The memory used, and the limit |
| `MEM %` | The share of memory used |
| `NET I/O` | Data received and sent on the network |
| `BLOCK I/O` | Data read from and written to the disk |
| `PIDS` | The number of processes in the container |

| Command | What it does |
|---|---|
| `docker stats` | Shows all running containers, live |
| `docker stats <cname>` | Shows one container, live |
| `docker stats --no-stream` | Shows one snapshot, then exits |

- The screen refreshes all the time. Press `Ctrl + C` to stop.
- It works only for running containers. A stopped container shows nothing.
- Values depend on your server and the container.

**Sample error for a stopped or missing container:**

```text
Error response from daemon: No such container: ct3
```

- A wrong command such as `docker stat ct3` shows `docker: 'stat' is not a docker command`. The command is `stats`.

---

## 4. Easy memory trick

- **`history` = the diary of the image. `logs` = the diary of the container. `stats` = the health meter of the container.**
- **`-f` = follow, like a live feed.**
- **`--tail` = the end of the file. `--since` = from a time until now.**

---

## 5. Quick Recap Table

| Item | Key point |
|---|---|
| `docker history <image>:<tag>` | Shows the layers and the commands that built the image |
| `docker logs <cid>` | Shows the container output |
| `docker logs -f <cid>` | Follows the log live |
| `docker logs --tail 100 <cid>` | Last 100 lines |
| `docker logs --since 10m <cid>` | Last 10 minutes |
| Stop following | `Ctrl + C` |
| `docker stats` | Live CPU, memory, network, and disk I/O |
| `docker stats --no-stream` | One snapshot of the usage |
