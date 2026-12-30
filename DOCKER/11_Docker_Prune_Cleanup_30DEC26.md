# Docker Prune: Clean Up Unused Docker Objects

**Topic:** Freeing disk space by removing stopped containers, unused images, and unused volumes

Friends, after many builds and test runs, a Docker server fills up with stopped containers, old images, and unused volumes. Today we learn the prune commands that clean them in one step.

---

## 1. The Commands

| Command | What it removes |
|---|---|
| `docker system prune` | Stopped containers, unused networks, dangling images, and build cache |
| `docker container prune` | All stopped containers |
| `docker image prune` | Dangling images (images with no name and no tag) |
| `docker volume prune` | Volumes that no container uses |

---

## 2. Check the Space First

```bash
docker system df
```

**Sample output:**

```text
TYPE            TOTAL   ACTIVE   SIZE      RECLAIMABLE
Images          8       2        2.1GB     1.5GB (71%)
Containers      6       1        12MB      11MB (91%)
Local Volumes   4       1        300MB     250MB (83%)
Build Cache     15      0        600MB     600MB
```

- It shows how much space Docker uses, and how much you can reclaim.
- Sizes depend on your server.

---

## 3. `docker container prune`

```bash
docker ps -a
docker container prune
docker ps -a
```

**Sample output:**

```text
WARNING! This will remove all stopped containers.
Are you sure you want to continue? [y/N] y
Deleted Containers:
a1b2c3d4e5f6
b2c3d4e5f6a7

Total reclaimed space: 11MB
```

- Running containers are not removed.
- Type `y` to confirm, or add `-f` to skip the question.

---

## 4. `docker image prune`

```bash
docker image prune
```

**Sample output:**

```text
WARNING! This will remove all dangling images.
Are you sure you want to continue? [y/N] y
Deleted Images:
deleted: sha256:abc123...

Total reclaimed space: 300MB
```

- A dangling image shows as `<none>` in `docker images`.
- Add `-a` to remove all images that no container uses.

```bash
docker image prune -a
```

---

## 5. `docker volume prune`

```bash
docker volume ls
docker volume prune
```

**Sample output:**

```text
WARNING! This will remove anonymous local volumes not used by at least one container.
Are you sure you want to continue? [y/N] y
Deleted Volumes:
7d5deecdca34c63bd8968ec209ffb02288b4cd8c201885fd09ca027aa8597f25

Total reclaimed space: 250MB
```

- It deletes the data in the volume for good. Check the list with `docker volume ls` first.
- In newer Docker versions, this command removes only anonymous volumes. Add `-a` to remove all unused volumes, including named ones.

---

## 6. `docker system prune`

```bash
docker system prune
```

**Sample output:**

```text
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all dangling images
  - unused build cache

Are you sure you want to continue? [y/N] y
Total reclaimed space: 1.1GB
```

| Option | What it adds |
|---|---|
| `-a` | Also removes all unused images |
| `--volumes` | Also removes unused volumes |
| `-f` | Does not ask for confirmation |

```bash
docker system prune -a --volumes
```

- This is the strongest clean-up. Use it only on a practice server.
- Do not run these commands on a production server without checking what will be removed.

---

## 7. Easy memory trick

- **Prune = trim the dead branches.**
- **`container` = stopped containers. `image` = dangling images. `volume` = unused volumes. `system` = a bit of everything (not volumes).**
- **`-a` = more. `-f` = no questions.**
- **Volumes hold data. Check twice before you prune them.**

---

## 8. Quick Recap Table

| Command | Key point |
|---|---|
| `docker system df` | Shows Docker disk use |
| `docker container prune` | Removes stopped containers |
| `docker image prune` | Removes dangling images, `-a` for all unused images |
| `docker volume prune` | Removes unused volumes, and deletes their data |
| `docker system prune` | Removes stopped containers, unused networks, dangling images, build cache |
| `docker system prune -a --volumes` | The strongest clean-up |
| `-f` | Skips the confirmation |
