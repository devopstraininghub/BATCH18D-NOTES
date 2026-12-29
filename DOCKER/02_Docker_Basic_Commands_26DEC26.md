# Docker Basic Commands

**Topic:** Installing Docker on Linux, and the commands to manage images and containers

Friends, in the first part we learned what Docker, images, containers, and the architecture are. Today we install Docker on a Linux server and practice the basic commands, from pulling an image to removing it.

---

## 1. Install Docker on Amazon Linux

Log in as root (or use `sudo`), then:

```bash
docker -v
yum install docker -y
docker -v
```

**Sample output:**

```text
-bash: docker: command not found
Docker version 25.0.x, build abc1234
```

- The first `docker -v` fails because Docker is not installed yet.
- Versions depend on your server.

**Start Docker and check it:**

```bash
systemctl start docker
systemctl enable docker
systemctl status docker
```

**Sample output:**

```text
docker.service - Docker Application Container Engine
   Active: active (running)
```

- `systemctl enable docker` starts Docker automatically after a server reboot.
- Before installing, you can search the repository with `yum search docker`.

---

## 2. Check Docker

| Command | What it does |
|---|---|
| `docker -v` | Shows the Docker version |
| `docker --version` | Shows the Docker version |
| `docker info` | Shows details about the Docker installation |

```bash
docker info
```

**Sample output (shortened):**

```text
Client:
 Version:    25.0.x
Server:
 Containers: 0
 Images: 0
 Server Version: 25.0.x
 Storage Driver: overlay2
 Docker Root Dir: /var/lib/docker
```

- Details depend on your server.
- `/var/lib/docker` is where Docker keeps its images and containers.

```bash
cd /var/lib/docker/
ll
```

**Sample output:**

```text
drwx--x--x. 4 root root   ... buildkit
drwx--x---. 2 root root   ... containers
drwx--x---. 3 root root   ... image
drwx--x---. 4 root root   ... overlay2
drwx-----x. 2 root root   ... volumes
```

---

## 3. Work with Images

| Command | What it does |
|---|---|
| `docker images` | Lists the images on this server |
| `docker search <name>` | Searches Docker Hub for an image |
| `docker pull <image-name>` | Downloads an image |

```bash
docker images
docker search amazonlinux
docker pull amazonlinux
docker pull ubuntu
docker pull centos
docker pull tomcat
docker pull nginx
docker pull jenkins
docker images
```

**Sample output:**

```text
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
(empty at first)

NAME          DESCRIPTION                      STARS   OFFICIAL
amazonlinux   Amazon Linux is a ...            ...     [OK]

Using default tag: latest
latest: Pulling from library/amazonlinux
Status: Downloaded newer image for amazonlinux:latest

REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
nginx         latest    4d5e6f7a8b9c   2 weeks ago    190MB
jenkins       latest    5e6f7a8b9c0d   2 years ago    700MB
tomcat        latest    1a2b3c4d5e6f   2 weeks ago    470MB
centos        latest    2b3c4d5e6f7a   3 years ago    230MB
ubuntu        latest    3c4d5e6f7a8b   3 weeks ago    78MB
amazonlinux   latest    0b1ebe5dd426   4 weeks ago    160MB
```

- Image IDs, sizes, and dates depend on the time you pull.
- If you do not give a tag, Docker pulls the `latest` tag.

---

## 4. Run a Container

### 4.1 `docker run <image>`

```bash
docker run amazonlinux
docker ps -a
```

**Sample output:**

```text
CONTAINER ID   IMAGE         COMMAND   CREATED         STATUS                     NAMES
a1b2c3d4e5f6   amazonlinux   "/bin/bash"   5 seconds ago   Exited (0) 4 seconds ago   quizzical_tu
```

- You can also add a name or a tag: `docker run --name cont1 amazonlinux`, `docker run amazonlinux:latest`.
- The container is created and exits at once.
- The image has no long-running process, so the container has nothing to keep running.
- The same happens with `docker run ubuntu`.

**A container lives as long as its main process:**

```bash
docker run --name ct2 amazonlinux sleep 15
docker ps -a
```

**Sample output (after the prompt returns, about 15 seconds later):**

```text
CONTAINER ID   IMAGE         COMMAND      STATUS                     NAMES
c3d4e5f6a7b8   amazonlinux   "sleep 15"   Exited (0) 2 seconds ago   ct2
```

- The command after the image name (`sleep 15`) is the main process of the container.
- The container runs for 15 seconds, then it exits, because its main process has ended.
- To watch it running, start it in the background and list it at once:

```bash
docker run -d --name ct3 amazonlinux sleep 20
docker ps
```

**Sample output:**

```text
CONTAINER ID   IMAGE         COMMAND      STATUS         NAMES
d4e5f6a7b8c9   amazonlinux   "sleep 20"   Up 3 seconds   ct3
```

### 4.2 `docker run -it <image>`

```bash
docker run -it amazonlinux
```

**Sample output:**

```text
bash-5.2#
```

- `-i` keeps the input open.
- `-t` gives you a terminal.
- You are now inside the container.
- Container prompts and IDs depend on your session.

### 4.3 `docker run -it --name <container-name> <image>`

```bash
docker run -it --name cont1 amazonlinux
```

**Sample output:**

```text
bash-5.2#
```

- `--name` gives the container a name that you choose.
- Without `--name`, Docker gives a random name, such as `quizzical_tu`.

### 4.4 Leave the container

| Action | Result |
|---|---|
| `exit` | You leave, and the container stops |
| `Ctrl + P`, then `Ctrl + Q` | You leave, and the container keeps running |

**Sample output (after `Ctrl + P + Q`):**

```text
read escape sequence
```

### 4.5 `docker run -itd <image>`

```bash
docker run -itd amazonlinux
```

**Sample output:**

```text
c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9...
```

- `-d` runs the container in the background (detached).
- The command prints the container ID, and you stay at your own prompt.

### 4.6 Rules for the Options

```text
docker run [OPTIONS] IMAGE [COMMAND]
```

- All options go before the image name.
- An option such as `--name` takes the next word as its value.

| Wrong command | What goes wrong | Correct command |
|---|---|---|
| `docker run -it --name -v labv:/opt labct amazonlinux` | `--name` takes `-v` as the container name | `docker run -it -v labv:/opt --name labct amazonlinux` |
| `docker run -itd --name -p 8089:80 httpdct <image>` | `--name` takes `-p` as the container name | `docker run -itd -p 8089:80 --name httpdct <image>` |

**Sample output of a wrong command:**

```text
docker: invalid reference format.
See 'docker run --help'.
```

- Always put the value right after the option that needs it.

---

## 5. List Containers

| Command | What it does |
|---|---|
| `docker ps` | Shows only running containers |
| `docker ps -a` | Shows all containers, running and stopped |
| `docker ps -aq` | Shows only the IDs of all containers |

```bash
docker ps
docker ps -a
```

**Sample output:**

```text
CONTAINER ID   IMAGE         COMMAND       STATUS          NAMES
f073d59ecc22   amazonlinux   "/bin/bash"   Up 2 minutes    cont1

CONTAINER ID   IMAGE         COMMAND       STATUS                    NAMES
f073d59ecc22   amazonlinux   "/bin/bash"   Up 2 minutes              cont1
9a8b7c6d5e4f   amazonlinux   "/bin/bash"   Exited (0) 3 minutes ago  optimistic_wright
```

- Container IDs, names, and times depend on your session.

---

### 5.1 Inspect a Container

```bash
docker inspect cont1
```

**Sample output (shortened):**

```text
[
    {
        "Id": "f073d59ecc22...",
        "Name": "/cont1",
        "State": { "Status": "running" },
        "NetworkSettings": { "IPAddress": "172.17.0.2" }
    }
]
```

- `docker inspect` shows the full details of a container in JSON: ID, state, network, and settings.
- IDs and addresses depend on your server.

---

## 6. Rename a Container

```bash
docker rename quizzical_tu cont2
docker rename optimistic_wright cont3
docker ps -a
```

**Sample output:**

```text
CONTAINER ID   IMAGE         STATUS                      NAMES
a1b2c3d4e5f6   amazonlinux   Exited (0) 5 minutes ago    cont2
9a8b7c6d5e4f   amazonlinux   Exited (0) 6 minutes ago    cont3
```

- The syntax is `docker rename <old-name> <new-name>`.

---

## 7. Start, Stop, Pause, and Unpause

| Command | What it does |
|---|---|
| `docker start <cid/cname>` | Starts a stopped container |
| `docker stop <cid/cname>` | Stops a running container |
| `docker pause <cid/cname>` | Freezes all processes in the container |
| `docker unpause <cid/cname>` | Resumes a paused container |

```bash
docker start cont2
docker start cont3
docker pause cont1
docker ps -a
docker unpause cont1
docker ps -a
```

**Sample output (while paused):**

```text
CONTAINER ID   IMAGE         STATUS                  NAMES
f073d59ecc22   amazonlinux   Up 5 minutes (Paused)   cont1
```

**Sample output (after unpause):**

```text
f073d59ecc22   amazonlinux   Up 6 minutes            cont1
```

- `cid` means container ID, and `cname` means container name.

---

## 8. Go Inside a Running Container

### 8.1 `docker attach <cid>`

```bash
docker attach cont1
```

- It attaches your terminal to the main process (PID 1) of the running container.
- It connects you to its standard input (STDIN), output (STDOUT), and error (STDERR).
- It does not start a new process.
- It does not give you a shell by default.
- If you type `exit`, the main process ends and the container stops.

### 8.2 `docker exec -it <cid/cname> /bin/bash`

```bash
docker exec -it cont1 /bin/bash
```

**Sample output:**

```text
bash-5.2#
```

- It runs a new process (`/bin/bash`, a shell) inside the running container.
- It connects your terminal to that shell.
- The shell session is independent of the main process.
- If you type `exit`, only the shell ends, and the container keeps running.

| Point | `docker attach` | `docker exec` |
|---|---|---|
| Starts a new process | No | Yes |
| Connects to | The main process (PID 1) | A new shell |
| `exit` | Stops the container | Container keeps running |

---

## 9. Remove Containers

| Command | What it does |
|---|---|
| `docker rm <cid/cname>` | Removes a stopped container |
| `docker rm -f <cid/cname>` | Removes a container by force, even if it is running |

```bash
docker stop f073d59ecc22
docker rm cont1
docker rm cont2
docker rm -f cont2
docker ps -a
```

**Sample output:**

```text
cont1
cont2
Error response from daemon: No such container: cont2
```

- The second `docker rm cont2` already removed it, so `rm -f cont2` finds nothing and shows an error.
- `docker rm` on a running container shows an error. Stop it first, or use `-f`.

---

## 10. Remove Images

| Command | What it does |
|---|---|
| `docker rmi <iid>` | Removes an image |
| `docker rmi <iid> --force` | Removes an image by force |
| `docker rmi -f <iid>` | Removes an image by force |

```bash
docker images
docker rmi 0b1ebe5dd426
docker rmi -f 0b1ebe5dd426
docker images
```

**Sample output:**

```text
Error response from daemon: conflict: unable to delete 0b1ebe5dd426 (must be forced) - image is being used by stopped container a1b2c3d4e5f6
Untagged: amazonlinux:latest
Deleted: sha256:0b1ebe5dd426...
```

- A normal `rmi` fails when a stopped container still uses the image.
- `-f` forces the removal.
- Type a space between `rmi` and the image ID.

---

## 11. Remove Everything at Once

```bash
docker ps -aq
docker rm -f $(docker ps -aq)
docker images -q
docker rmi $(docker images -q)
docker images
docker ps -a
```

**Sample output:**

```text
a1b2c3d4e5f6
9a8b7c6d5e4f
(removed containers listed)
1a2b3c4d5e6f
2b3c4d5e6f7a
(deleted images listed)

REPOSITORY   TAG   IMAGE ID   CREATED   SIZE
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
```

| Part | Meaning |
|---|---|
| `docker ps -aq` | IDs of all containers |
| `docker images -q` | IDs of all images |
| `$( ... )` | Passes the result of the inner command to the outer command |

- This removes every container and every image on the server.
- Use it only on a practice server.

---

## 12. Create Your Own Image from a Container

**How to convert a running container into an image:**

```bash
docker commit <container_id> <new_image_name>:<tag>
```

**How to tag an image:**

```bash
docker tag <image_id> <repository_name>:<tag>
```

**Steps:**

1. Run a container and make changes inside it.
2. Commit the container to a new image.
3. Tag the image.
4. Run new containers from the new image.

### 12.1 Commit without a name

```bash
docker run -it --name madhuct amazonlinux
docker commit madhuct
docker images
```

**Sample output:**

```text
sha256:8a91a5ce9dd7...

REPOSITORY    TAG      IMAGE ID       CREATED          SIZE
<none>        <none>   8a91a5ce9dd7   10 seconds ago   160MB
amazonlinux   latest   0b1ebe5dd426   4 weeks ago      160MB
```

- `docker commit <cid>` saves the current state of a container as a new image.
- The new image has no name or tag, so it shows `<none>`.

### 12.2 Tag the image

```bash
docker tag 8a91a5ce9dd7 amazonlinux:git
docker images
```

**Sample output:**

```text
REPOSITORY    TAG      IMAGE ID       CREATED          SIZE
amazonlinux   git      8a91a5ce9dd7   2 minutes ago    160MB
amazonlinux   latest   0b1ebe5dd426   4 weeks ago      160MB
```

- The syntax is `docker tag <iid> <reponame>:<tag>`.
- The tag `git` is a name you choose, for example for an image where you installed Git.

### 12.3 Commit with a name and a tag

```bash
docker commit madhuct amazonlinux:git
```

**Sample output:**

```text
sha256:8a91a5ce9dd7...
```

- This does the commit and the tag in one command.

### 12.4 Build on top of your own image

```bash
docker run -it --name tct amazonlinux:git
docker commit tct
docker tag b7b502b50d4d amazonlinux:git_java
docker images
```

**Sample output:**

```text
REPOSITORY    TAG        IMAGE ID       CREATED          SIZE
amazonlinux   git_java   b7b502b50d4d   10 seconds ago   410MB
amazonlinux   git        8a91a5ce9dd7   8 minutes ago    160MB
amazonlinux   latest     0b1ebe5dd426   4 weeks ago      160MB
```

- Container `tct` starts from the image that has Git.
- Inside `tct` you install Java, then commit.
- The new image `git_java` has Git and Java.
- Sizes depend on what you install.
- To share these images with others, push them to Docker Hub (see the next notes).

---

## 13. All Commands in One Table

| Command | What it does |
|---|---|
| `docker -v`, `docker --version` | Shows the Docker version |
| `docker info` | Shows Docker details |
| `docker images` | Lists images |
| `docker search <name>` | Searches Docker Hub |
| `docker pull <name>` | Downloads an image |
| `docker run <image>` | Creates and starts a container |
| `docker run -it <image>` | Starts a container and enters it |
| `docker run -it --name <name> <image>` | Same, with your own container name |
| `docker run -itd <image>` | Starts a container in the background |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker rename <old> <new>` | Renames a container |
| `docker start / stop <name>` | Starts or stops a container |
| `docker pause / unpause <name>` | Freezes or resumes a container |
| `docker attach <cid>` | Attaches to the main process |
| `docker exec -it <name> /bin/bash` | Opens a new shell inside the container |
| `docker rm <name>` | Removes a container |
| `docker rm -f <name>` | Removes a container by force |
| `docker rmi <iid>` | Removes an image |
| `docker rmi -f <iid>` | Removes an image by force |
| `docker inspect <name>` | Shows full details of a container |
| `docker commit <cid>` | Creates an image from a container |
| `docker commit <cid> <name>:<tag>` | Creates a named and tagged image from a container |
| `docker tag <iid> <repo>:<tag>` | Names and tags an image |
| `docker rm -f $(docker ps -aq)` | Removes all containers |
| `docker rmi $(docker images -q)` | Removes all images |

---

## 14. Easy memory trick

- **Pull, Run, Look, Stop, Remove.**
- **`-it` = interactive terminal. `-d` = in the background.**
- **`exit` = stop the container. `Ctrl + P + Q` = leave it running.**
- **`attach` = take over the main screen. `exec` = open a new window.**
- **`rm` = remove containers. `rmi` = remove images (the `i` is for image).**
- **`commit` = save the container as an image. `tag` = give it a name.**

---

## 15. Quick Recap Table

| Item | Key point |
|---|---|
| Install | `yum install docker -y`, then `systemctl start docker` |
| Image commands | `images`, `search`, `pull`, `rmi` |
| Run | `docker run`, `-it`, `--name`, `-itd` |
| List | `docker ps`, `docker ps -a` |
| Lifecycle | `start`, `stop`, `pause`, `unpause`, `rename` |
| Enter a container | `attach` (main process) or `exec` (new shell) |
| Leave a container | `exit` stops it, `Ctrl + P + Q` keeps it running |
| Remove | `rm` for containers, `rmi` for images, `-f` to force |
| Remove all | `$(docker ps -aq)` and `$(docker images -q)` |
| Inspect | `docker inspect <name>` |
| New image | `docker commit <cid> <name>:<tag>`, or `docker commit` then `docker tag` |
