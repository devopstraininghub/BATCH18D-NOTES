# Docker Volumes and Bind Mounts

**Topic:** Keeping container data safe with Docker volumes, bind mounts, and tmpfs mounts

Friends, in the last part we read container logs. Today we solve a big problem: when a container is deleted, its data is deleted too. We use volumes to keep the data safe.

---

## 1. Containers Are Ephemeral

- Docker containers are ephemeral by design. They are temporary and stateless.
- When a container stops or is deleted, the data and changes made inside it are lost.
- The data stays only if you preserve it on purpose.

**Try it:**

```bash
docker run -it --name cont1 amazonlinux
echo "important data" > /opt/data.txt
exit
docker rm cont1
docker run -it --name cont2 amazonlinux
cat /opt/data.txt
```

**Sample output:**

```text
cat: /opt/data.txt: No such file or directory
```

- The new container does not have the file. The data went away with `cont1`.

---

## 2. What Is a Docker Volume?

- A Docker volume is a storage mechanism that keeps container data.
- By default, container data is temporary. If the container is deleted, the data is deleted.
- Volumes solve this problem.

| Without a volume | With a volume |
|---|---|
| Container deleted, data lost | Data survives even if the container is removed |

**Simple use case:** a MySQL container stores its database.

| Case | Result |
|---|---|
| Without a volume | Container removed, database lost |
| With a volume | Data is stored outside the container |

**How volumes work:**

```text
Container
    |
    v
Mounted volume
    |
    v
Data stored on the host machine
```

---

## 3. Types of Docker Storage

| # | Type | Where the data lives |
|---|---|---|
| 1 | Volumes | Managed by Docker, on the host |
| 2 | Bind mounts | A folder that you choose on the host |
| 3 | tmpfs mounts | In memory only |

---

## 4. Volumes (Recommended)

- Docker manages them.
- They are stored in `/var/lib/docker/volumes/`.

**Create a volume:**

```bash
docker volume create myvolume
```

**Sample output:**

```text
myvolume
```

**Run a container with the volume:**

```bash
docker run -d -v myvolume:/app/data nginx
```

**Sample output:**

```text
d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0...
```

| Part | Meaning |
|---|---|
| `-v` | Mount a volume |
| `myvolume` | The volume name (left side) |
| `/app/data` | The path inside the container (right side) |

**Other forms in class:**

```bash
docker volume create my_volume
docker run -it -v HVolume:/opt/prod_logs <image>
docker run -d -v my_volume:/container/path <image>
```

- If the named volume does not exist, Docker creates it when the container starts.

**Prove that the data stays:**

```bash
docker run -it --name cont1 -v myvolume:/opt/prod_logs amazonlinux
echo "important data" > /opt/prod_logs/data.txt
exit
docker rm cont1
docker run -it --name cont2 -v myvolume:/opt/prod_logs amazonlinux
cat /opt/prod_logs/data.txt
```

**Sample output:**

```text
important data
```

- The data is still there after `cont1` was removed.

**Look at the volume on the host:**

```bash
ls /var/lib/docker/volumes/myvolume/_data
```

**Sample output:**

```text
data.txt
```

---

## 5. Bind Mounts

- A bind mount maps a host directory directly into the container.
- Left side: the host path.
- Right side: the container path.

```bash
docker run -v /host/path:/container/path my-image
```

**Examples:**

```bash
docker run -d -v /opt/logs:/opt/logs amazonlinux
docker run -it --name cont2 -v /opt:/opt/logs <image>
docker run -it --name ct1 -v /opt/logs:/opt/applogs amazonlinux
```

- The host path and the container path can have different names, as in `/opt/logs:/opt/applogs`.

**Try it:**

```bash
mkdir -p /opt/logs
docker run -it --name cont3 -v /opt/logs:/opt/logs amazonlinux
echo "from the container" > /opt/logs/app.log
exit
cat /opt/logs/app.log
```

**Sample output:**

```text
from the container
```

- The file is on the host in `/opt/logs`, because the folder is shared.
- The path on the left must exist on the host, or Docker creates it as a folder owned by root.

---

## 6. tmpfs Mounts

- tmpfs is temporary storage in memory.
- The data is lost after the container stops.

```bash
docker run -it --name cont4 --tmpfs /app/cache amazonlinux
```

**Sample check inside the container:**

```bash
df -h /app/cache
```

**Sample output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           3.8G     0  3.8G   0% /app/cache
```

- Use it for temporary or secret data that must not be written to disk.
- Sizes depend on your server.

---

## 7. Volume Commands

```text
Usage:  docker volume COMMAND
```

| Command | What it does |
|---|---|
| `docker volume create <name>` | Creates a volume |
| `docker volume ls` | Lists volumes |
| `docker volume inspect <name>` | Shows detailed information about a volume |
| `docker volume rm <name>` | Removes a volume |
| `docker volume prune` | Removes unused local volumes |
| `docker volume update` | Updates a volume (cluster volumes only) |

```bash
docker volume create myvolume
docker volume ls
docker volume inspect myvolume
docker volume rm myvolume
```

**Sample output:**

```text
DRIVER    VOLUME NAME
local     myvolume

[
    {
        "CreatedAt": "2026-12-29T10:00:00Z",
        "Driver": "local",
        "Mountpoint": "/var/lib/docker/volumes/myvolume/_data",
        "Name": "myvolume",
        "Scope": "local"
    }
]
```

- A volume that a container still uses cannot be removed. Remove the container first.
- Times and paths depend on your server.

---

## 8. Real DevOps Use Cases

| # | Use case |
|---|---|
| 1 | Database persistence |
| 2 | Jenkins home directory |
| 3 | Shared logs |
| 4 | Application uploads |
| 5 | Persistent configs |

**Jenkins example:**

```bash
docker run -d -p 8080:8080 -v jenkinsdata:/var/jenkins_home jenkins/jenkins:lts
```

**Sample output:**

```text
e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1...
```

- `/var/jenkins_home` is the Jenkins home directory inside the container.
- The Jenkins data stays safe even if the container restarts or is removed.

---

## 9. Volume vs Bind Mount

| Point | Volume | Bind mount |
|---|---|---|
| Managed by | Docker | You |
| Location | `/var/lib/docker/volumes/` | Any host path |
| Portability | More portable | Host dependent |
| Control | Docker manages it | More control |
| Recommendation | Recommended | Use when you need a direct host folder |

---

## 10. Advantages of Volumes

| # | Advantage |
|---|---|
| 1 | Persistent storage |
| 2 | Data survives container deletion |
| 3 | Easy backup |
| 4 | Data can be shared between containers |

---

## 11. Practice: Volumes in Class

### 11.1 Create the volumes

```bash
docker volume ls
docker volume create labv
docker volume create sboxv
docker volume create jenkinsv
docker volume ls
```

**Sample output:**

```text
DRIVER    VOLUME NAME
local     7d5deecdca34c63bd8968ec209ffb02288b4cd8c201885fd09ca027aa8597f25
local     624b65dd046c84b3ab6cbeded5cde80271453d57a17ab44bc1819d0502c45607
local     jenkinsv
local     labv
local     sboxv
```

- The two long names are anonymous volumes. Docker made them by itself.
- A command such as `docker volume jenkinsv` (without `create`) is wrong. The command is `docker volume create jenkinsv`.

### 11.2 Remove anonymous volumes

- A container started from the Jenkins image, without `-v`, creates an anonymous volume.
- The Jenkins image stores its data in `/var/jenkins_home`, which Docker keeps in a volume.

```bash
docker volume rm 7d5deecdca34c63bd8968ec209ffb02288b4cd8c201885fd09ca027aa8597f25
docker volume rm 624b65dd046c84b3ab6cbeded5cde80271453d57a17ab44bc1819d0502c45607
docker volume ls
```

**Sample output:**

```text
7d5deecdca34c63bd8968ec209ffb02288b4cd8c201885fd09ca027aa8597f25
624b65dd046c84b3ab6cbeded5cde80271453d57a17ab44bc1819d0502c45607

DRIVER    VOLUME NAME
local     jenkinsv
local     labv
local     sboxv
```

- Use `docker volume prune` to remove all volumes that no container uses.

### 11.3 Use a named volume in a container

```bash
docker run -it -v labv:/opt --name labct amazonlinux
```

- Put `-v labv:/opt` before `--name`, or after the container name and its value.
- `docker run -it --name -v labv:/opt labct amazonlinux` is wrong, because `--name` takes `-v` as the name.

### 11.4 A volume in use cannot be removed

```bash
docker volume rm labv
docker rm -f labct
docker volume rm labv
```

**Sample output:**

```text
Error response from daemon: remove labv: volume is in use - [a1b2c3d4e5f6...]
labct
labv
```

- The first `rm` fails, because container `labct` uses the volume.
- After the container is removed, the volume can be removed.

### 11.5 Look at the data on the host

```bash
cd /var/lib/docker/volumes/
ll
cd labv/
ll
cd _data/
ll
```

**Sample output:**

```text
drwx-----x. 3 root root ... jenkinsv
drwx-----x. 3 root root ... labv
drwx-----x. 3 root root ... sboxv

drwxr-xr-x. 2 root root ... _data
```

- Each volume has a `_data` folder. Your files are inside it.
- Inspect a volume for its details:

```bash
docker volume inspect sboxv
```

**Sample output (shortened):**

```text
"Mountpoint": "/var/lib/docker/volumes/sboxv/_data",
"Name": "sboxv",
```

### 11.6 Run Jenkins in a container with a volume

```bash
docker pull jenkins/jenkins:lts
docker run -it -p 8080:8080 --name jct jenkins/jenkins:lts
```

- This container has no named volume, so Docker creates an anonymous one.
- If you remove this container, the Jenkins data is lost.
- Run Jenkins again with a named volume:

```bash
docker run -it -p 8080:8080 -v jenkinsv:/var/jenkins_home --name jct1 jenkins/jenkins:lts
```

**Sample output (shortened):**

```text
Jenkins initial setup is required. An admin user has been created and a password generated.
Jenkins is fully up and running
```

- Open `http://<SERVER_IP>:8080` in a browser. Allow port 8080 in the security group.
- The data is now in `/var/lib/docker/volumes/jenkinsv/_data`.
- You can start the container in the background and read the password from its log:

```bash
docker run -itd -p 8080:8080 --name jct <image-id>
docker logs jct
docker logs -f jct
```

- Stop following the log with `Ctrl + C`.

### 11.7 Check a tmpfs mount

```bash
docker run -it --name cont4 --tmpfs /app/cache amazonlinux
df -Th /app/cache
```

**Sample output:**

```text
Filesystem     Type   Size  Used Avail Use% Mounted on
tmpfs          tmpfs  3.8G     0  3.8G   0% /app/cache
```

- The type column shows `tmpfs`.
- Leave the container with `Ctrl + P`, then `Ctrl + Q`. Come back with `docker attach cont4`.

---

## 12. Easy memory trick

- **Container = a hotel room. Volume = your own locker at the hotel.** When you check out, the room is cleaned, but the locker stays.
- **Volume = Docker's locker. Bind mount = your own shelf. tmpfs = a whiteboard that is wiped.**
- **`-v left:right` = host or volume on the left, container on the right.**

---

## 13. Quick Recap Table

| Item | Key point |
|---|---|
| Container data | Ephemeral, lost when the container is deleted |
| Volume | Persistent storage that Docker manages |
| Volume path | `/var/lib/docker/volumes/` |
| Create | `docker volume create <name>` |
| Use | `docker run -d -v <name>:<container-path> <image>` |
| Bind mount | `-v /host/path:/container/path` |
| tmpfs | In-memory storage, lost when the container stops |
| Commands | `create`, `ls`, `inspect`, `rm`, `prune`, `update` |
| Jenkins example | `-v jenkinsdata:/var/jenkins_home jenkins/jenkins:lts` |
| Recommended | Volumes |
| Anonymous volume | Created by Docker when you do not name a volume. It has a long ID as its name |
| Volume in use | `docker volume rm` fails until the container is removed |
