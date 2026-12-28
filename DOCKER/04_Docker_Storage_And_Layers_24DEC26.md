# Docker Storage and Layers

**Topic:** Where Docker keeps images and containers on the server

Friends, we have pulled images, run containers, and pushed images. Now we look at where Docker keeps all of this on the Linux server, and how an image is built from layers.

---

## 1. Docker Home Directory

```text
/var/lib/docker/
```

```bash
cd /var/lib/docker/
ll
```

**Sample output:**

```text
drwx--x--x. 4 root root   ... buildkit
drwx--x---. 3 root root   ... containers
drwx--x---. 3 root root   ... image
drwx--x---. 3 root root   ... network
drwx--x---. 5 root root   ... overlay2
drwx-----x. 2 root root   ... volumes
```

- Names and counts depend on your Docker version and storage driver.

| Folder | What it holds |
|---|---|
| `/var/lib/docker/containers/` | Container data |
| `/var/lib/docker/image/` | Image data |
| `/var/lib/docker/overlay2/` | The files of the layers (with the `overlay2` storage driver) |
| `/var/lib/docker/volumes/` | Docker volumes |

---

## 2. Where an Image Is Stored

```text
/var/lib/docker/image/overlay2/imagedb/content/sha256/
```

```bash
cd /var/lib/docker/image/
ll
cd overlay2/
ll
cd imagedb/content/sha256/
ll
```

**Sample output:**

```text
drwx------. 4 root root ... imagedb
drwx------. 5 root root ... layerdb

-rw-------. 1 root root 2145 ... 0b1ebe5dd4268c...
-rw-------. 1 root root 1890 ... 3c4d5e6f7a8b9c...
```

- Each file in the `sha256` folder describes one image.
- The file name is the full image ID. The short ID from `docker images` is its first 12 characters.

**Remove an image and look again:**

```bash
docker images
docker rmi ubuntu
ll
```

**Sample output:**

```text
-rw-------. 1 root root 2145 ... 0b1ebe5dd4268c...
```

- The file of the removed image is gone.

---

## 3. Where a Container Is Stored

```text
/var/lib/docker/containers/<container_id>/
```

```bash
cd /var/lib/docker/containers/
ll
docker run -itd --name madhuct amazonlinux
ll
docker rm -f madhuct
ll
```

**Sample output:**

```text
(empty)

drwx--x---. 4 root root ... f073d59ecc22...

(empty again)
```

- Docker creates a folder for the container when you run it.
- Docker deletes the folder when you remove the container.
- The folder holds the container configuration and its logs.

---

## 4. Layers

- An image is built in layers.
- A container is also built in layers, with extra metadata and a writable layer on top.

```text
Container   [ writable layer ]   <- your changes go here
            [ image layer 3  ]
            [ image layer 2  ]   <- read-only
            [ image layer 1  ]
```

| Point | Image | Container |
|---|---|---|
| Layers | Read-only layers | The image layers plus a writable layer |
| Extra data | None | Metadata, such as the name and the state |
| Changes | Cannot change | Changes are written to the writable layer |

- `docker commit` turns the writable layer of a container into a new image layer.
- That is why the committed image has your changes, such as Git or Java.

---

## 5. Easy memory trick

- **Home: `/var/lib/docker/`.**
- **`image/` = the recipes. `containers/` = the running dishes.**
- **Image = read-only layers. Container = the same layers plus a writable top layer.**

---

## 6. Quick Recap Table

| Item | Key point |
|---|---|
| Docker home | `/var/lib/docker/` |
| Container data | `/var/lib/docker/containers/` |
| One container | `/var/lib/docker/containers/<container_id>/` |
| Image data | `/var/lib/docker/image/` |
| Image files | `/var/lib/docker/image/overlay2/imagedb/content/sha256/` |
| Image format | Read-only layers |
| Container format | Image layers, metadata, and a writable layer |
