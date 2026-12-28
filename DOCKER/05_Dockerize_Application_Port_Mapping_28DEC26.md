# Dockerizing an Application and Port Mapping

**Topic:** Running a web application manually, then running it in a container, with port mapping, `docker cp`, and Docker Hub

Friends, in the last classes we learned the Docker commands, images, and Docker Hub. Today we do the real DevOps task: take an application and dockerize it. We use a simple Apache web server (`httpd`) as the sample application.

---

## 1. The Real-Time Process

- Developers give you an application and a knowledge transfer (KT) session.
- You must know how to run the application manually, before you dockerize it.
- Then you dockerize it.
- Then you access it using port mapping.

```text
Run manually -> Dockerize -> Port mapping -> Push the image
```

---

## 2. Step 1: Run the Application Manually

On a normal Linux server:

```bash
yum install httpd -y
systemctl start httpd
systemctl status httpd
```

**Sample output:**

```text
httpd.service - The Apache HTTP Server
   Active: active (running)
```

**Put a web page in the web folder:**

```bash
cd /var/www/html
vim index.html
cat index.html
```

**Sample `index.html`:**

```html
<h1>Hello from Apache httpd</h1>
```

**Open it in a browser:**

```text
http://<PUBLIC_IP>:80
```

**Sample view:**

```text
Hello from Apache httpd
```

- Port `80` is the default web port, so `:80` is optional.
- Allow port 80 in the security group.
- Now you know the steps: install, start, put the page in `/var/www/html`.

**Stop and remove it from the host, to free port 80:**

```bash
systemctl stop httpd
yum remove httpd -y
```

---

## 3. Step 2: Dockerize the Application

### 3.1 Prepare Docker

```bash
systemctl start docker
systemctl enable docker
systemctl status docker
docker pull amazonlinux
docker images
```

**Sample output:**

```text
Active: active (running)

REPOSITORY    TAG      IMAGE ID       CREATED       SIZE
amazonlinux   latest   0b1ebe5dd426   4 weeks ago   160MB
```

### 3.2 A container without a port mapping

```bash
docker run -it --name fbct1 amazonlinux
```

- This container runs, but nobody outside can reach it.
- See the next section for the fix.

**Look at the container details:**

```bash
docker ps -a
docker inspect fbct1
```

**Sample output (shortened):**

```text
"IPAddress": "172.17.0.2",
"Ports": {}
```

- `Ports` is empty. No host port is connected to the container.

---

## 4. Port Mapping (Port Forwarding)

- A container has its own network.
- A browser on the internet reaches your server on the host port.
- Port mapping connects a host port to a container port.

**Syntax:**

```bash
docker run -it --name <contname> -p HP:CP amazonlinux
```

| Part | Meaning |
|---|---|
| `-p` | Publish a port |
| `HP` | Host port (on the server) |
| `CP` | Container port (inside the container) |

**Example:**

```bash
docker run -it --name fb_httpd_cont2 -p 8081:80 amazonlinux
```

```text
Browser -> <PUBLIC_IP>:8081 -> Host port 8081 -> Container port 80 -> httpd
```

**Check the mapping:**

```bash
docker ps
```

**Sample output:**

```text
CONTAINER ID   IMAGE         PORTS                  NAMES
a1b2c3d4e5f6   amazonlinux   0.0.0.0:8081->80/tcp   fb_httpd_cont2
```

- `0.0.0.0:8081->80/tcp` means host port 8081 goes to container port 80.
- You can use any free host port: 8081, 8085, 8091, and so on.
- The same container port 80 can be used in many containers, if each uses a different host port.
- Allow the host port in the security group.

---

## 5. Install and Start httpd Inside the Container

You are now at the container prompt (`bash-5.2#`).

```bash
yum install httpd -y
cd /usr/sbin/
./httpd
cd /var/www/html/
yum install vim -y
vim index.html
```

**Sample output (shortened):**

```text
Complete!
AH00558: httpd: Could not reliably determine the server's fully qualified domain name
```

- In a container there is no `systemctl`, so we start the `httpd` program directly from `/usr/sbin/`.
- The `AH00558` message is a warning. The server still starts.
- `vim` is not in the minimal image, so we install it.

**Open it in a browser:**

```text
http://<PUBLIC_IP>:8081
```

**Sample view:**

```text
Hello from Apache httpd
```

---

## 6. Copy a File into a Container: `docker cp`

- `docker cp` copies files between the host and a container.
- You run it on the host, not inside the container.

**Syntax:**

```bash
docker cp <src> <dest>
```

**Example: copy `index.html` from the host into the container:**

```bash
docker cp index.html fb_httpd_cont2:/var/www/html/index.html
```

**Sample output:**

```text
Successfully copied 77.8kB to fb_httpd_cont2:/var/www/html/index.html
```

| Direction | Command |
|---|---|
| Host to container | `docker cp index.html <cname>:/var/www/html/index.html` |
| Container to host | `docker cp <cname>:/var/www/html/index.html .` |

- The size shown depends on your file.

**Full flow with a second container:**

```bash
docker run -it --name fbct2 -p 8085:80 amazonlinux
```

Leave the container running (`Ctrl + P`, then `Ctrl + Q`), then:

```bash
docker ps
docker exec -it fbct2 /bin/bash
```

- Install and start `httpd` inside, as in section 5.

On the host, create the page and copy it:

```bash
cd /opt/
vim index.html
docker cp index.html fbct2:/var/www/html/index.html
```

---

## 7. Save the Application as an Image

```bash
docker commit fbct2
docker images
docker tag baacdb4ba90e devopshubg333/batch18d:httpd
docker images
```

**Sample output:**

```text
sha256:baacdb4ba90e...

REPOSITORY                TAG      IMAGE ID       SIZE
devopshubg333/batch18d    httpd    baacdb4ba90e   290MB
amazonlinux               latest   0b1ebe5dd426   160MB
```

---

## 8. Push the Image to Docker Hub

```bash
docker login
docker images
docker push devopshubg333/batch18d:httpd
```

**Sample output (shortened):**

```text
Login Succeeded
The push refers to repository [docker.io/devopshubg333/batch18d]
httpd: digest: sha256:def456... size: 740
```

- Use your own Docker Hub login. Do not write the password in notes.
- The steps are in the Docker Hub notes (`03_Docker_Hub_Push_Pull_24DEC26.md`).

---

## 9. Run the Application on Any Server

Remove everything on the practice server, then pull and run the image.

```bash
docker rm -f $(docker ps -qa)
docker rmi -f $(docker images -q)
docker images
docker ps -a
docker pull devopshubg333/batch18d:httpd
docker images
docker run -itd --name kiranfb_ct -p 8091:80 devopshubg333/batch18d:httpd
docker ps
docker exec -it kiranfb_ct /bin/bash
```

**Sample output:**

```text
httpd: Pulling from devopshubg333/batch18d
Status: Downloaded newer image for devopshubg333/batch18d:httpd

CONTAINER ID   IMAGE                           PORTS                  NAMES
b2c3d4e5f6a7   devopshubg333/batch18d:httpd    0.0.0.0:8091->80/tcp   kiranfb_ct

bash-5.2#
```

- `docker rm -f $(docker ps -qa)` and `docker rmi -f $(docker images -q)` remove all containers and all images. Use them only on a practice server.
- `-itd` starts the container in the background, and `-p 8091:80` maps the port.
- A committed image keeps the files, but not the running programs.
- Start `httpd` again inside the container:

```bash
/usr/sbin/httpd
```

- Then open `http://<PUBLIC_IP>:8091` in a browser.

---

## 10. Easy memory trick

- **Manual first, Docker second.** If you cannot run it by hand, you cannot dockerize it.
- **`-p HP:CP` = Host Port : Container Port.** The outside number is on the left.
- **`docker cp` = copy between the host and the container.**
- **Commit, Tag, Push, Pull, Run.**
- **No `systemctl` in a container. Start the program directly.**

---

## 11. Quick Recap Table

| Item | Key point |
|---|---|
| Real-time process | Get the application and KT, run manually, then dockerize |
| Manual `httpd` | `yum install httpd -y`, `systemctl start httpd` |
| Web folder | `/var/www/html/index.html` |
| Port mapping | `-p HP:CP` |
| Example | `-p 8081:80` |
| Check the mapping | `docker ps` |
| Start `httpd` in a container | `/usr/sbin/httpd` |
| Copy a file | `docker cp <src> <dest>` |
| Save the container | `docker commit`, then `docker tag` |
| Share the image | `docker login`, `docker push` |
| Run on any server | `docker pull`, then `docker run -itd -p 8091:80` |
