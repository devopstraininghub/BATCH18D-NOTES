# Docker Hub: Login, Push, and Pull

**Topic:** Sharing your own Docker images through Docker Hub

Friends, in the last part we created our own images with `docker commit` and `docker tag`. These images live only on one server. Today we send them to Docker Hub, so that any server can download them.

---

## 1. What Is Docker Hub?

- Docker Hub is a public registry for Docker images.
- You need an account to push your own images.
- Other registries are ECR (Amazon) and GCR (Google).
- A repository holds the versions (tags) of one image.

```text
Server 1  --push-->  Docker Hub  --pull-->  Server 2
```

---

## 2. Image Name Format

```text
<dockerhub-username>/<repository>:<tag>
```

**Example:**

```text
devopshubg333/batch18d:git_java
```

| Part | Meaning |
|---|---|
| `devopshubg333` | The Docker Hub account name |
| `batch18d` | The repository name |
| `git_java` | The tag, usually the version or the purpose |

- Docker Hub accepts a push only when the image name starts with your own account name.

---

## 3. Steps to Push an Image

1. Check the image ID.
2. Tag the image with your Docker Hub name.
3. Log in to Docker Hub.
4. Push the image.

### 3.1 Check the image

```bash
docker images
```

**Sample output:**

```text
REPOSITORY    TAG        IMAGE ID       CREATED         SIZE
amazonlinux   git_java   b7b502b50d4d   10 minutes ago  410MB
```

### 3.2 Tag the image with your account name

```bash
docker tag b7b502b50d4d devopshubg333/batch18d:git_java
docker images
```

**Sample output:**

```text
REPOSITORY                TAG        IMAGE ID       SIZE
devopshubg333/batch18d    git_java   b7b502b50d4d   410MB
amazonlinux               git_java   b7b502b50d4d   410MB
```

- Both names point to the same image ID.

### 3.3 Log in to Docker Hub

```bash
docker login
```

**Sample output:**

```text
Username: <your-dockerhub-username>
Password: <your-password-or-access-token>
Login Succeeded
```

- Use your own Docker Hub login.
- Better, create an access token in your Docker Hub account settings and use it as the password.
- Do not write the password in notes or files that you push.

### 3.4 Push the image

```bash
docker push devopshubg333/batch18d:git_java
```

**Sample output (shortened):**

```text
The push refers to repository [docker.io/devopshubg333/batch18d]
5f70bf18a086: Pushed
git_java: digest: sha256:abc123... size: 530
```

- Layer IDs and digests depend on the image.

---

## 4. Common Push Errors

| Command | Error | Reason | Fix |
|---|---|---|---|
| `docker push devopshubg333/batch18d:git_java` before tagging | `An image does not exist locally with the tag` | No image has that name yet | Run `docker tag` first |
| `docker push` before login | `denied: requested access to the resource is denied` | You are not logged in | Run `docker login` |
| `docker push amazonlinux:git_java` | `denied: requested access to the resource is denied` | `amazonlinux` is not your account name | Tag with `<your-username>/<repository>:<tag>` |

**Sample output of the first error:**

```text
The push refers to repository [docker.io/devopshubg333/batch18d]
An image does not exist locally with the tag: devopshubg333/batch18d
```

---

## 5. Pull and Run from Docker Hub

To prove that the image is on Docker Hub, remove all local images, then pull it.

```bash
docker rmi -f $(docker images -q)
docker images
docker pull devopshubg333/batch18d:git_java
docker images
docker run -it b7b502b50d4d
```

**Sample output:**

```text
REPOSITORY   TAG   IMAGE ID   CREATED   SIZE

git_java: Pulling from devopshubg333/batch18d
Status: Downloaded newer image for devopshubg333/batch18d:git_java

REPOSITORY               TAG        IMAGE ID       SIZE
devopshubg333/batch18d   git_java   b7b502b50d4d   410MB

[root@3c4d5e6f7a8b /]#
```

- The image ID is the same as before, so it is the same image.
- You can run it by the image ID or by the full name.
- Any server with Docker can pull and run this image.

---

## 6. Easy memory trick

- **Tag, Login, Push.**
- **Tag first, because the name must start with your account.**
- **Push = upload to the cloud. Pull = download.**
- **Same image ID everywhere = same image.**

---

## 7. Quick Recap Table

| Item | Key point |
|---|---|
| Docker Hub | Public registry for images |
| Name format | `<username>/<repository>:<tag>` |
| Tag | `docker tag <image_id> <repository_name>:<tag>` |
| Login | `docker login` |
| Push | `docker push <repository_name>:<tag>` |
| Pull | `docker pull <repository_name>:<tag>` |
| Push before login | Access denied |
| Push with a name that is not yours | Access denied |
| Secrets | Never write passwords in notes or in files you push |
