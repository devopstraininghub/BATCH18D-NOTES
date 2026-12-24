# Docker Introduction

**Topic:** What Docker is, why we need it, images, containers, and the Docker architecture

Friends, in the last class we learned Nexus, which stores our build artifacts. Today we start a new tool: Docker. It packages an application with everything it needs, so that it runs the same way on every machine.

---

## 1. The Problem: "It Works on My Machine"

- A developer builds an application on a laptop. It works.
- The same application fails on the test server or the production server.
- The reason is a difference in the environment: Java version, libraries, settings, or the operating system.
- We saw this problem with the game-of-life project, which needed Java 1.8.

---

## 2. Why Do We Need Docker?

- Docker solves the "it works on my machine" problem.
- It gives consistent environments for development, testing, and deployment.

| # | Benefit |
|---|---|
| 1 | The same environment everywhere |
| 2 | Fast to start, in seconds |
| 3 | Light on resources |
| 4 | Easy to move between machines |
| 5 | Easy to scale up and down |
| 6 | Works well with CI/CD pipelines |

**Think of a shipping container:**

- A shipping container looks the same everywhere.
- Ships, trucks, and trains carry it without caring what is inside.
- A Docker container works the same way for your application.

---

## 3. What Is Docker?

- Docker is a containerization tool.
- It packages an application with all its dependencies into a single unit.

**The package holds:**

| # | Item |
|---|---|
| 1 | Code |
| 2 | Libraries |
| 3 | Runtime |
| 4 | System tools |

- It helps create, deploy, and run applications consistently across different environments.
- Docker is lightweight, portable, and open source.

---

## 4. Physical Machine vs Virtual Machine vs Container

| Point | Physical machine | Virtual machine | Container |
|---|---|---|---|
| What it is | A real server | A computer made by software on a server | An isolated process on a host |
| Operating system | One OS on the hardware | Each VM has its own full OS | Shares the host OS kernel |
| Start time | Minutes | Minutes | Seconds |
| Size | Fixed hardware | Gigabytes | Megabytes |
| Resource use | The whole server | Heavy | Light |
| Isolation | Full | Strong | Process-level |

```text
Virtual machines                    Containers

App A | App B | App C              App A | App B | App C
Guest | Guest | Guest              ---------------------
 OS   |  OS   |  OS               Docker Engine
-----------------------             ---------------------
Hypervisor                          Host OS
-----------------------             ---------------------
Host OS / Hardware                  Hardware
```

---

## 5. Virtualization vs Containerization

| Point | Virtualization | Containerization |
|---|---|---|
| Tool | Hypervisor (VMware, VirtualBox) | Container engine (Docker) |
| What it creates | Virtual machines | Containers |
| Operating system | A full guest OS in every VM | Shares the host OS kernel |
| Speed | Slower to start | Fast to start |
| Weight | Heavy | Lightweight |

---

## 6. What Is a Docker Image?

- A Docker image is a read-only template.
- It is used to create containers.

**An image includes:**

| # | Item |
|---|---|
| 1 | Application code |
| 2 | Runtime, such as Java or Python |
| 3 | Libraries and dependencies |
| 4 | Configuration files |

- Images are static. They do not change.
- Images are stored in registries, such as Docker Hub, ECR, and GCR.

---

## 7. What Is a Docker Container?

- A Docker container is a running instance of a Docker image.
- It is lightweight and isolated.
- It shares the host OS kernel.
- It includes everything needed to run the application.
- It gives consistency across environments.

| Image | Container |
|---|---|
| A read-only template | A running instance of the image |
| Like a recipe | Like the dish made from the recipe |
| One image can make many containers | Each container is separate |

---

## 8. Docker Architecture

| Component | Role |
|---|---|
| Docker Client | The command-line interface to communicate with Docker |
| Docker Daemon | The background service that manages containers and images |
| Docker Images | Read-only templates to create containers |
| Docker Containers | Running instances of images |
| Docker Registry | Stores and distributes images (Docker Hub, ECR, GCR) |

```text
  Docker Client                Docker Host                  Registry
 (docker commands)       +---------------------+         (Docker Hub,
        |                |   Docker Daemon     |           ECR, GCR)
        |  ------------> |   Images            | <-------- pull / push
        |                |   Containers        |
                         +---------------------+
```

- The client sends your command to the daemon.
- The daemon pulls images from the registry and runs the containers.

---

## 9. Easy memory trick

- **Image = recipe. Container = the dish.**
- **VM = a full house. Container = a room in a shared building.**
- **Client talks. Daemon works. Registry stores.**
- **Build once, run anywhere.**

---

## 10. Quick Recap Table

| Item | Key point |
|---|---|
| Problem solved | "It works on my machine" |
| Docker | Containerization tool, lightweight, portable, open source |
| Package holds | Code, libraries, runtime, system tools |
| VM vs container | A VM has a full OS. A container shares the host kernel |
| Image | Read-only template |
| Container | Running instance of an image |
| Registry | Docker Hub, ECR, GCR |
| Client | Command-line interface |
| Daemon | Background service that manages images and containers |
