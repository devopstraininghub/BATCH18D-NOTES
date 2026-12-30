# Dockerizing a Python Flask Web Application

**Topic:** Running a Python Flask application manually, then writing a Dockerfile for it

Friends, in the last part we wrote a Dockerfile for `httpd`. Today we dockerize a Python web application. We follow the same real-time rule: first run it manually, then write the Dockerfile.

---

## 1. The Application Code

File: `/opt/app.py`

```python
import os
from flask import Flask

app = Flask(__name__)

@app.route("/")
def main():
    return "Welcome to Batch18-D!"

@app.route("/how are you")
def hello():
    return "I am good, how about you?"

if __name__ == "__main__":
    app.run()
```

| Part | Meaning |
|---|---|
| `Flask(__name__)` | Creates the web application |
| `@app.route("/")` | The home page URL |
| `@app.route("/how are you")` | A second page, at `/how are you` |
| `app.run()` | Starts the built-in web server |

- A browser writes the spaces in `/how are you` as `%20`.
- In class we kept the project in a folder: `/opt/python_flask_app/` (first named `python_flasapp`, then renamed).

---

## 2. Step 1: Run It Manually

Run the commands on a Linux server, as root.

```bash
yum update -y
yum install python3 python3-pip pip -y
pip install flask
mkdir -p /opt/python_flask_app
cp /opt/app.py /opt/python_flask_app/app.py
FLASK_APP=/opt/python_flask_app/app.py flask run --host=0.0.0.0 --port=8080
```

**Sample output (shortened):**

```text
Successfully installed flask-3.x.x ...
 * Serving Flask app '/opt/python_flask_app/app.py'
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8080
 * Running on http://172.31.x.x:8080
```

| Step | What it does |
|---|---|
| `yum update -y` | Updates the packages |
| `yum install python3 python3-pip pip -y` | Installs Python and the package installer |
| `pip install flask` | Installs the Flask library |
| `FLASK_APP=... flask run` | Starts the application |
| `--host=0.0.0.0` | Accepts connections from outside the server |
| `--port=8080` | Listens on port 8080 |

**Open it in a browser:**

```text
http://<SERVER_IP>:8080/
http://<SERVER_IP>:8080/how%20are%20you
```

**Sample view:**

```text
Welcome to Batch18-D!
I am good, how about you?
```

- Allow port 8080 in the security group.
- Without `--host=0.0.0.0`, Flask listens only on `127.0.0.1`, and nobody outside can reach it.
- Press `Ctrl + C` to stop it.
- The path in `FLASK_APP` must match the real location of `app.py`.

**What happened in class:**

```bash
FLASK_APP=/opt/python_app/app.py flask run --host=0.0.0.0 --port=8080
```

**Sample output:**

```text
Error: Could not locate a Flask application. Use the 'flask --app' option...
```

- The file was in another folder, so Flask could not find it.
- We renamed the folder to `python_flask_app` and used the matching path:

```bash
mv python_flasapp/ python_flask_app/
cd python_flask_app/
FLASK_APP=/opt/python_flask_app/app.py flask run --host=0.0.0.0 --port=8080
```

- After the run, Python creates a `__pycache__` folder. Remove it before you build the image:

```bash
rm -rf __pycache__
```

---

## 3. Step 2: Write the Dockerfile

Put `Dockerfile` and `app.py` in the same folder.

```dockerfile
FROM amazonlinux
RUN yum update -y
RUN yum install python3 python3-pip pip -y
RUN pip install flask
COPY app.py /opt/python_flask_app/app.py
CMD FLASK_APP=/opt/python_flask_app/app.py flask run --host=0.0.0.0 --port=8080
EXPOSE 8080
```

| Line | Same as the manual step |
|---|---|
| `FROM amazonlinux` | The base server |
| `RUN yum update -y` | `yum update -y` |
| `RUN yum install python3 python3-pip pip -y` | Install Python and pip |
| `RUN pip install flask` | `pip install flask` |
| `COPY app.py /opt/python_flask_app/app.py` | Copy the code into the image (Docker creates the folder) |
| `CMD FLASK_APP=... flask run ...` | The command that starts the application |
| `EXPOSE 8080` | Documents port 8080 |

- Every manual step becomes one line in the Dockerfile.
- `CMD` here is in shell form, so the `FLASK_APP=...` variable works in front of the command.

---

## 4. Build, Tag, and Run

```bash
docker build -t pythonapp:v1 -f Dockerfile .
docker tag 038e84cddfe3 devopshubg333/batch18d:pythonapp_v1
docker images
```

**Sample output (shortened):**

```text
[+] Building 60.1s (9/9) FINISHED
 => [2/5] RUN yum update -y
 => [3/5] RUN yum install python3 python3-pip pip -y
 => [4/5] RUN pip install flask
 => [5/5] COPY app.py /opt/python_flask_app/app.py
 => => naming to docker.io/library/pythonapp:v1

REPOSITORY                TAG            IMAGE ID       SIZE
devopshubg333/batch18d    pythonapp_v1   038e84cddfe3   450MB
pythonapp                 v1             038e84cddfe3   450MB
```

- Times, sizes, and IDs depend on your server.

**Run the container:**

```bash
docker run -itd -p 8080:8080 --name pyct pythonapp:v1
docker ps
docker logs pyct
```

**Sample output:**

```text
CONTAINER ID   IMAGE          PORTS                    NAMES
f6a7b8c9d0e1   pythonapp:v1   0.0.0.0:8080->8080/tcp   pyct

 * Serving Flask app '/opt/python_flask_app/app.py'
 * Running on all addresses (0.0.0.0)
```

**Open it in a browser:**

```text
http://<SERVER_IP>:8080/
```

**Sample view:**

```text
Welcome to Batch18-D!
```

---

## 5. What We Did in Class

### 5.1 A Dockerfile without `COPY` (on purpose)

- We first left out the `COPY` line, to see what happens.

```dockerfile
FROM amazonlinux
RUN yum update -y
RUN yum install python3 python3-pip pip -y
RUN pip install flask
CMD FLASK_APP=/opt/python_flask_app/app.py flask run --host=0.0.0.0 --port=8080
EXPOSE 8080
```

```bash
docker build -t pythonapp:v1 -f Dockerfile .
docker images
docker run -itd --name py_ct1 -p 8090:8080 pythonapp:v1
docker ps -a
docker run -it --name py_ct2 -p 8090:8080 pythonapp:v1
```

**Sample output:**

```text
CONTAINER ID   IMAGE          STATUS                      PORTS   NAMES
c9d0e1f2a3b4   pythonapp:v1   Exited (1) 2 seconds ago            py_ct1

Error: Could not locate a Flask application.
```

- The image has no `app.py`, so Flask cannot start. The container stops.
- Without the code in the image, the image is useless.

### 5.2 Fix the Dockerfile and build again

- We added the `COPY app.py /opt/python_flask_app/app.py` line.

```bash
vim Dockerfile
docker build -t pythonapp:v1 -f Dockerfile .
docker images
```

**Sample output:**

```text
REPOSITORY   TAG      IMAGE ID       CREATED          SIZE
pythonapp    v1       038e84cddfe3   10 seconds ago   450MB
<none>       <none>   9f8e7d6c5b4a   10 minutes ago   440MB
```

### 5.3 Run the fixed image

```bash
docker run -itd --name py_ct3 -p 8091:8080 pythonapp:V1
docker run -itd --name py_ct3 -p 8091:8080 pythonapp:v1
docker ps
```

**Sample output:**

```text
Unable to find image 'pythonapp:V1' locally
docker: Error response from daemon: pull access denied for pythonapp, repository does not exist

CONTAINER ID   IMAGE          PORTS                    NAMES
d0e1f2a3b4c5   pythonapp:v1   0.0.0.0:8091->8080/tcp   py_ct3
```

- Tags are case sensitive. `V1` is not `v1`.
- The first command fails, so no container is created. The second command, with the right tag, works.
- We used a new container name (`py_ct3`) and a new host port (`8091`). Two running containers cannot share the same host port.
- Open `http://<SERVER_IP>:8091/` in a browser.

### 5.4 Push to Docker Hub

```bash
docker login
docker push pythonapp:v1
docker tag 038e84cddfe3 devopshubg333/batch18d:pythonapp_v1
docker images
docker push devopshubg333/batch18d:pythonapp_v1
```

**Sample output:**

```text
denied: requested access to the resource is denied

The push refers to repository [docker.io/devopshubg333/batch18d]
pythonapp_v1: digest: sha256:abc123... size: 1160
```

- The first push fails, because `pythonapp` is not under your Docker Hub account.
- After you tag the image as `devopshubg333/batch18d:pythonapp_v1`, the push works.
- We also pushed the `httpd` image as `devopshubg333/batch18d:httpd_dockerfile`.

### 5.5 Pull and run on a clean server

```bash
docker rm -f $(docker ps -qa)
docker rmi -f $(docker images -q)
docker images
docker pull devopshubg333/batch18d:pythonapp_v1
docker images
docker history 038e84cddfe3
docker run -it --name tct -p 8088:8080 devopshubg333/batch18d:pythonapp_v1
```

**Sample output (shortened):**

```text
pythonapp_v1: Pulling from devopshubg333/batch18d
Status: Downloaded newer image for devopshubg333/batch18d:pythonapp_v1

IMAGE          CREATED BY                                        SIZE
038e84cddfe3   /bin/sh -c #(nop)  EXPOSE 8080                    0B
<missing>      /bin/sh -c #(nop)  CMD ["/bin/sh" "-c" "FLASK...  0B
<missing>      /bin/sh -c #(nop) COPY file:... in /opt/pytho...  1kB

 * Serving Flask app '/opt/python_flask_app/app.py'
 * Running on all addresses (0.0.0.0)
```

- The application runs on a new server with no manual setup.
- Open `http://<SERVER_IP>:8088/` in a browser.
- `docker history` shows each Dockerfile line as a layer.

---

## 6. Easy memory trick

- **Manual first. Then every manual step becomes one Dockerfile line.**
- **`--host=0.0.0.0` = open the door to outsiders.**
- **`-p HostPort:ContainerPort` = the same 8080 on both sides here.**
- **`COPY` the code, `RUN` the installs, `CMD` the start.**

---

## 7. Quick Recap Table

| Item | Key point |
|---|---|
| Application | Flask web app in `app.py` |
| Manual run | Install Python and Flask, then `flask run` |
| Host and port | `--host=0.0.0.0 --port=8080` |
| Dockerfile | `FROM`, `RUN`, `COPY`, `CMD`, `EXPOSE` |
| Build | `docker build -t pythonapp:v1 -f Dockerfile .` |
| Tag | `docker tag 038e84cddfe3 devopshubg333/batch18d:pythonapp_v1` |
| Run | `docker run -itd -p 8080:8080 --name pyct pythonapp:v1` |
| URL | `http://<SERVER_IP>:8080/` |
| Missing `COPY` | The image has no code, and the container stops |
| Tags | Case sensitive, `v1` is not `V1` |
| Host ports | Two running containers cannot share a host port (8090, 8091, 8088 in class) |
| Push error | `denied` until the image is tagged with your account name |
