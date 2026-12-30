# Dockerfile: Build Images with Code

**Topic:** What a Dockerfile is, why it is better than `docker commit`, and how to build an image from it

Friends, in the last classes we made our own images with `docker commit`. We typed every step by hand inside a container. Today we write those steps in a file, and Docker builds the image from it.

---

## 1. Two Ways to Build an Image

| # | Way | Command |
|---|---|---|
| 1 | From a running container | `docker commit <cid>` |
| 2 | From a Dockerfile | `docker build` |

---

## 2. What Is a Dockerfile?

- A Dockerfile is a text file.
- It holds the instructions to build an image, one step at a time.
- The file is named `Dockerfile`.
- Docker reads it from top to bottom, and creates a layer for each instruction.

---

## 3. How Is a Dockerfile Better Than `docker commit`?

| Point | `docker commit` | Dockerfile |
|---|---|---|
| Steps | Typed by hand inside a container | Written once in a file |
| Repeat | Hard to repeat the same way | Same result every time |
| Record | No record of what was done | The file is the record |
| Version control | Cannot store steps in Git | Stored in Git with the code |
| Review | Cannot review | The team can review the file |
| Automation | Hard to use in CI/CD | Easy to use in Jenkins pipelines |
| Image content | May keep stray files and history | Clean, only what you wrote |

**Benefits of a Dockerfile:**

| # | Benefit |
|---|---|
| 1 | Automation: no manual work inside a container |
| 2 | Repeatable builds |
| 3 | Easy to share and to store in Git |
| 4 | Easy to change: edit a line, build again |
| 5 | Works well with CI/CD |

---

## 4. Manual Steps First (the `docker commit` Way)

Before we write a Dockerfile, we must know the manual steps.

```bash
docker run -it --name cont1 amazonlinux
yum install httpd -y
/usr/sbin/httpd
vi /var/www/html/index.html
```

| Step | What it does |
|---|---|
| `amazonlinux` | The base image |
| `yum install httpd -y` | Installs the Apache web server |
| `/usr/sbin/httpd` | Starts the web server |
| `/var/www/html/index.html` | The web page that the server shows |

---

## 5. The Dockerfile for `httpd`

Create a folder with two files: `Dockerfile` and `index.html`.

**`index.html`:**

```html
<h1>Hello from Dockerfile</h1>
```

**`Dockerfile`:**

```dockerfile
FROM amazonlinux:latest
RUN yum install httpd -y
COPY index.html /var/www/html/index.html
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
EXPOSE 80
```

| Instruction | Meaning |
|---|---|
| `FROM amazonlinux:latest` | Start from this base image |
| `RUN yum install httpd -y` | Run this command while building the image |
| `COPY index.html /var/www/html/index.html` | Copy a file from the build folder into the image |
| `CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]` | The command that runs when the container starts |
| `EXPOSE 80` | Says that the application uses port 80 |

**Why `-D FOREGROUND`?**

- A container lives as long as its main process.
- Plain `/usr/sbin/httpd` starts the server in the background and the command ends. The container then exits.
- `-D FOREGROUND` keeps `httpd` in the foreground, so the container keeps running.

**`EXPOSE` only documents the port.**

- It does not open the port.
- You open it with `-p` when you run the container.

---

## 6. Build the Image

```bash
docker build -t testimg:v1 -f Dockerfile .
```

| Part | Meaning |
|---|---|
| `docker build` | Builds an image |
| `-t testimg:v1` | The name and the tag of the new image |
| `-f Dockerfile` | The file to use (this is the default name) |
| `.` | The build context: the current folder, where `index.html` is |

**Sample output (shortened):**

```text
[+] Building 25.3s (8/8) FINISHED
 => [1/3] FROM docker.io/library/amazonlinux:latest
 => [2/3] RUN yum install httpd -y
 => [3/3] COPY index.html /var/www/html/index.html
 => exporting to image
 => => naming to docker.io/library/testimg:v1
```

- Times and step numbers depend on your server and Docker version.

**Check the image:**

```bash
docker images
```

**Sample output:**

```text
REPOSITORY   TAG   IMAGE ID       CREATED          SIZE
testimg      v1    2606648e5ff3   30 seconds ago   290MB
```

---

## 7. Tag the Image for Docker Hub

```bash
docker tag 2606648e5ff3 devopshubg333/batch18d:httpd
docker images
```

**Sample output:**

```text
REPOSITORY                TAG     IMAGE ID       SIZE
devopshubg333/batch18d    httpd   2606648e5ff3   290MB
testimg                   v1      2606648e5ff3   290MB
```

- You can also build with the final name directly:

```bash
docker build -t devopshubg333/batch18d:<tag> -f Dockerfile .
```

- To push it, log in and push as shown in the Docker Hub notes (`03_Docker_Hub_Push_Pull_26DEC26.md`).

---

## 8. Run the Container

```bash
docker run -it -p 8090:80 --name cont1 2606648e5ff3
```

- `-p 8090:80` maps host port 8090 to container port 80.
- The container runs `httpd` in the foreground, so your terminal stays attached to it.
- To run it in the background, use `-itd`:

```bash
docker run -itd -p 8090:80 --name cont1 2606648e5ff3
docker ps
```

**Sample output:**

```text
CONTAINER ID   IMAGE          PORTS                  NAMES
e5f6a7b8c9d0   2606648e5ff3   0.0.0.0:8090->80/tcp   cont1
```

**Open it in a browser:**

```text
http://<SERVER_IP>:8090
```

**Sample view:**

```text
Hello from Dockerfile
```

- Allow port 8090 in the security group.
- Start from the Dockerfile and `index.html`, and you get the same result on any server. No manual start of `httpd` is needed.

---

## 9. Easy memory trick

- **`commit` = a photo of the kitchen after you cooked. Dockerfile = the recipe.**
- **`FROM`, `RUN`, `COPY`, `CMD`, `EXPOSE`: base, build, copy, start, port.**
- **`RUN` runs at build time. `CMD` runs at start time.**
- **The dot `.` at the end of `docker build` is the build folder.**

---

## 10. Quick Recap Table

| Item | Key point |
|---|---|
| Two ways | `docker commit`, or a Dockerfile with `docker build` |
| Dockerfile | A text file with the build steps |
| Better because | Repeatable, versioned in Git, reviewable, and fit for CI/CD |
| `FROM` | The base image |
| `RUN` | A command during the build |
| `COPY` | Copies a file into the image |
| `CMD` | The command that starts the container |
| `EXPOSE` | Documents the port |
| Build | `docker build -t <name>:<tag> -f Dockerfile .` |
| Tag for Docker Hub | `docker tag <iid> <user>/<repo>:<tag>` |
| Run | `docker run -itd -p 8090:80 --name cont1 <iid>` |
