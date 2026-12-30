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
    return "Welcome to Batch18d!"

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

---

## 2. Step 1: Run It Manually

Run the commands on a Linux server, as root.

```bash
yum update -y
yum install python3 python3-pip pip -y
pip install flask
mkdir -p /opt/python_app
cp /opt/app.py /opt/python_app/app.py
FLASK_APP=/opt/python_app/app.py flask run --host=0.0.0.0 --port=8080
```

**Sample output (shortened):**

```text
Successfully installed flask-3.x.x ...
 * Serving Flask app '/opt/python_app/app.py'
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
Welcome to Batch18d!
I am good, how about you?
```

- Allow port 8080 in the security group.
- Without `--host=0.0.0.0`, Flask listens only on `127.0.0.1`, and nobody outside can reach it.
- Press `Ctrl + C` to stop it.

---

## 3. Step 2: Write the Dockerfile

Put `Dockerfile` and `app.py` in the same folder.

```dockerfile
FROM amazonlinux
RUN yum update -y
RUN yum install python3 python3-pip pip -y
RUN pip install flask
COPY app.py /opt/python_app/app.py
CMD FLASK_APP=/opt/python_app/app.py flask run --host=0.0.0.0 --port=8080
EXPOSE 8080
```

| Line | Same as the manual step |
|---|---|
| `FROM amazonlinux` | The base server |
| `RUN yum update -y` | `yum update -y` |
| `RUN yum install python3 python3-pip pip -y` | Install Python and pip |
| `RUN pip install flask` | `pip install flask` |
| `COPY app.py /opt/python_app/app.py` | Copy the code into the image (Docker creates the folder) |
| `CMD FLASK_APP=... flask run ...` | The command that starts the application |
| `EXPOSE 8080` | Documents port 8080 |

- Every manual step becomes one line in the Dockerfile.
- `CMD` here is in shell form, so the `FLASK_APP=...` variable works in front of the command.

---

## 4. Build, Tag, and Run

```bash
docker build -t pythonimg:v1 -f Dockerfile .
docker tag 94b3631fb8d0 devopshubg333/batch18d:pythonimg_v1
docker images
```

**Sample output (shortened):**

```text
[+] Building 60.1s (9/9) FINISHED
 => [2/5] RUN yum update -y
 => [3/5] RUN yum install python3 python3-pip pip -y
 => [4/5] RUN pip install flask
 => [5/5] COPY app.py /opt/python_app/app.py
 => => naming to docker.io/library/pythonimg:v1

REPOSITORY                TAG            IMAGE ID       SIZE
devopshubg333/batch18d    pythonimg_v1   94b3631fb8d0   450MB
pythonimg                 v1             94b3631fb8d0   450MB
```

- Times, sizes, and IDs depend on your server.

**Run the container:**

```bash
docker run -itd -p 8080:8080 --name pyct pythonimg:v1
docker ps
docker logs pyct
```

**Sample output:**

```text
CONTAINER ID   IMAGE          PORTS                    NAMES
f6a7b8c9d0e1   pythonimg:v1   0.0.0.0:8080->8080/tcp   pyct

 * Serving Flask app '/opt/python_app/app.py'
 * Running on all addresses (0.0.0.0)
```

**Open it in a browser:**

```text
http://<SERVER_IP>:8080/
```

**Sample view:**

```text
Welcome to Batch18d!
```

---

## 5. Easy memory trick

- **Manual first. Then every manual step becomes one Dockerfile line.**
- **`--host=0.0.0.0` = open the door to outsiders.**
- **`-p HostPort:ContainerPort` = the same 8080 on both sides here.**
- **`COPY` the code, `RUN` the installs, `CMD` the start.**

---

## 6. Quick Recap Table

| Item | Key point |
|---|---|
| Application | Flask web app in `app.py` |
| Manual run | Install Python and Flask, then `flask run` |
| Host and port | `--host=0.0.0.0 --port=8080` |
| Dockerfile | `FROM`, `RUN`, `COPY`, `CMD`, `EXPOSE` |
| Build | `docker build -t pythonimg:v1 -f Dockerfile .` |
| Tag | `docker tag 94b3631fb8d0 devopshubg333/batch18d:pythonimg_v1` |
| Run | `docker run -itd -p 8080:8080 --name pyct pythonimg:v1` |
| URL | `http://<SERVER_IP>:8080/` |
