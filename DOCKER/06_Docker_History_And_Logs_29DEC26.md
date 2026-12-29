# Docker History and Container Logs

**Topic:** Seeing the layers of an image with `docker history`, and reading container logs with `docker logs`

Friends, in the last class we dockerized an application and published its port. Today we learn two commands every DevOps engineer uses: one to see how an image was built, and one to see what a container is printing.

---

## 1. `docker history`: See the Layers of an Image

```bash
docker history <imagename>:<tag>
```

**Example:**

```bash
docker history amazonlinux:git_java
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
- A container that runs only `bash` (such as `amazonlinux` with `-it`) prints no application logs.

---

## 3. Easy memory trick

- **`history` = the diary of the image. `logs` = the diary of the container.**
- **`-f` = follow, like a live feed.**
- **`--tail` = the end of the file. `--since` = from a time until now.**

---

## 4. Quick Recap Table

| Item | Key point |
|---|---|
| `docker history <image>:<tag>` | Shows the layers and the commands that built the image |
| `docker logs <cid>` | Shows the container output |
| `docker logs -f <cid>` | Follows the log live |
| `docker logs --tail 100 <cid>` | Last 100 lines |
| `docker logs --since 10m <cid>` | Last 10 minutes |
| Stop following | `Ctrl + C` |
