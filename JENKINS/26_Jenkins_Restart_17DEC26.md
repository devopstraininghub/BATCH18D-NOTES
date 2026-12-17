# Restarting Jenkins

**Topic:** Ways to start, stop, and restart Jenkins from the command line and from the browser

Friends, after installing a plugin or changing a setting, Jenkins often needs a restart. Today we learn the safe ways to do it.

---

## 1. Restart from the Command Line

Jenkins runs as a service. Use `systemctl`.

| Command | What it does |
|---|---|
| `sudo systemctl start jenkins` | Starts Jenkins |
| `sudo systemctl stop jenkins` | Stops Jenkins |
| `sudo systemctl status jenkins` | Shows the current state |
| `sudo systemctl restart jenkins` | Stops and starts Jenkins |

```bash
sudo systemctl restart jenkins
sudo systemctl status jenkins
```

**Sample output:**

```text
jenkins.service - Jenkins Continuous Integration Server
   Active: active (running)
```

- Restart with `systemctl` stops running builds at once.

---

## 2. Restart from the Browser (GUI)

| URL | What it does |
|---|---|
| `http://<JENKINS_SERVER_IP>:8080/restart` | Restarts Jenkins now |
| `http://<JENKINS_SERVER_IP>:8080/safeRestart` | Waits for running builds to finish, then restarts |

- Open the URL after you log in.
- Jenkins asks you to confirm. Click **Yes**.

**Sample screen:**

```text
Are you sure you want to restart Jenkins?
[ Yes ]
```

**After the restart:**

```text
Please wait while Jenkins is restarting
Your browser will reload automatically when Jenkins is ready.
```

---

## 3. Which One to Use?

| Situation | Use |
|---|---|
| No builds are running, or a quick lab restart | `/restart` |
| Builds are running and you do not want to stop them | `/safeRestart` |
| The Jenkins page does not open | `systemctl restart jenkins` |
| Jenkins is stopped | `systemctl start jenkins` |

- On a real server, prefer `/safeRestart`.

---

## 4. Easy memory trick

- **`restart` = switch off the light now. `safeRestart` = wait until everyone leaves the room.**
- **Browser needs Jenkins alive. `systemctl` works even when the page is dead.**

---

## 5. Quick Recap Table

| Item | Key point |
|---|---|
| Command line | `systemctl start/stop/status/restart jenkins` |
| Browser restart | `/restart` |
| Safe restart | `/safeRestart`, waits for running builds |
| Port | 8080 by default |
| Prefer on a real server | `/safeRestart` |
