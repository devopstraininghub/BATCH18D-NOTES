# Docker: One Image, Many Environments

**Topic:** Running lab, sbox, and prod environments from the same Docker image, using different host ports

Friends, last time we pushed our `httpd` image to Docker Hub. Today we use that single image to create many environments on one server. This is a real DevOps use case: the application is the same, and only the environment changes.

---

## 1. The Idea

- An image is built once.
- You can run many containers from the same image.
- Each container is a separate environment, with its own name and its own host port.
- All containers use container port `80`, and each uses a different host port.

```text
                  devopshubg333/batch18d:httpd
                            |
        ------------------------------------------------
        |              |               |               |
   (no name)          lab            sbox            prod
   8081 -> 80      8082 -> 80      8083 -> 80      8084 -> 80
```

---

## 2. Prepare the Server

```bash
systemctl status docker
docker ps -a
docker images
```

**Sample output:**

```text
Active: active (running)

CONTAINER ID   IMAGE                          STATUS                    NAMES
dfe1ab9fc524   devopshubg333/batch18d:httpd   Exited (0) 2 hours ago    old_ct
```

- If an old container uses a port you need, remove it:

```bash
docker rm -f dfe1ab9fc524
```

**Sample output:**

```text
dfe1ab9fc524
```

---

## 3. Run the Containers

```bash
docker run -itd -p 8081:80 devopshubg333/batch18d:httpd
docker run -itd -p 8082:80 --name lab devopshubg333/batch18d:httpd
docker run -itd -p 8083:80 --name sbox devopshubg333/batch18d:httpd
docker run -itd -p 8084:80 --name prod devopshubg333/batch18d:httpd
docker ps
```

**Sample output:**

```text
CONTAINER ID   IMAGE                          PORTS                  NAMES
a1b2c3d4e5f6   devopshubg333/batch18d:httpd   0.0.0.0:8084->80/tcp   prod
b2c3d4e5f6a7   devopshubg333/batch18d:httpd   0.0.0.0:8083->80/tcp   sbox
c3d4e5f6a7b8   devopshubg333/batch18d:httpd   0.0.0.0:8082->80/tcp   lab
d4e5f6a7b8c9   devopshubg333/batch18d:httpd   0.0.0.0:8081->80/tcp   quizzical_tu
```

| Container | Host port | Environment |
|---|---|---|
| (random name) | 8081 | Started without `--name`, Docker gives a random name |
| `lab` | 8082 | Lab |
| `sbox` | 8083 | Sandbox |
| `prod` | 8084 | Production |

- If you do not use `--name`, Docker chooses a random name, such as `quizzical_tu`.
- IDs and random names depend on your server.
- The same host port cannot be used twice. A second `-p 8082:80` fails with `port is already allocated`.
- Allow the host ports (8081 to 8084) in the security group.

---

## 4. Open Each Environment

```text
http://<SERVER_IP>:8082
http://<SERVER_IP>:8083
http://<SERVER_IP>:8084
```

**Sample view:**

```text
Hello from Apache httpd
```

- A committed image keeps the files, but not the running programs.
- If the page does not open, start `httpd` inside the container:

```bash
docker exec -it lab /bin/bash
/usr/sbin/httpd
exit
```

- Do this for each container that does not respond.

---

## 5. Clean Up

```bash
docker rm -f $(docker ps -qa)
docker ps -a
```

**Sample output:**

```text
a1b2c3d4e5f6
b2c3d4e5f6a7
c3d4e5f6a7b8
d4e5f6a7b8c9

CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
```

- This removes all the containers on the server. Use it only on a practice server.

---

## 6. Easy memory trick

- **One image, many containers.**
- **Same container port, different host ports.**
- **`--name` = a label for each environment.**
- **Port mapping order: `-p HostPort:ContainerPort`.**

---

## 7. Quick Recap Table

| Item | Key point |
|---|---|
| One image | Can start many containers |
| Container port | `80` in all the containers |
| Host ports | A different one for each container |
| Names | `--name lab`, `--name sbox`, `--name prod` |
| Random name | Docker gives one when you skip `--name` |
| Port clash | The same host port cannot be used twice |
| After a pull and run | Start `httpd` inside if the page does not open |
| Clean up | `docker rm -f $(docker ps -qa)` |
