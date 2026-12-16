# Jenkins General Troubleshooting

**Topic:** First checks when Jenkins or a deployment does not work

Friends, in the last class we learned webhooks, ROOT deployment, and basic Git commands. Today, before new pipeline topics, we learn the first three things to check when something does not work.

---

## 1. The Three First Checks

| # | Check | Question to ask |
|---|---|---|
| 1 | Security group | Is the port open on the server? |
| 2 | Jenkins service status | Is Jenkins running? |
| 3 | Tomcat port | Is Tomcat listening on the port you are using? |

---

## 2. Security Group

- A security group is the firewall of an EC2 server.
- If a port is closed, the browser keeps loading and then times out.
- In class practice we allowed all traffic.

**Check or change it in AWS:**

1. Open the EC2 console.
2. Select the server.
3. Open the **Security** tab.
4. Click the security group.
5. Click **Edit inbound rules**.
6. Add the rule and save.

| Practice setup | Real project setup |
|---|---|
| All traffic is allowed | Only the required ports are open |

| Port | Used for |
|---|---|
| 22 | SSH login |
| 8080 | Jenkins |
| 8081 or 8090 | Tomcat, as configured |

- "Allow all traffic" is only for short practice. It is risky on a real server.

**Test a port from your machine (PowerShell):**

```powershell
Test-NetConnection <SERVER_IP> -Port 8080
```

**Sample output:**

```text
TcpTestSucceeded : True
```

---

## 3. Check the Jenkins Service Status

```bash
sudo systemctl status jenkins
```

**Sample output:**

```text
jenkins.service - Jenkins Continuous Integration Server
   Active: active (running)
```

**If it is not running:**

```bash
sudo systemctl start jenkins
sudo systemctl status jenkins
```

**Sample output:**

```text
Active: active (running)
```

**Read the logs if it does not start:**

```bash
sudo journalctl -u jenkins -n 50
```

**Sample output (shortened):**

```text
jenkins[1234]: <error or startup messages>
```

---

## 4. Check the Tomcat Port

**Find the port in the configuration:**

```bash
grep "Connector port" /opt/apache-tomcat-9.0.124/conf/server.xml
```

**Sample output:**

```text
<Connector port="8081" protocol="HTTP/1.1"
```

**Check that Tomcat is listening:**

```bash
sudo ss -tulnp | grep 8081
```

**Sample output:**

```text
tcp   LISTEN 0  100   *:8081   *:*   users:(("java",pid=2345,fd=45))
```

- No output means nothing is listening on that port. Start Tomcat.
- Paths and port numbers depend on your setup.

---

## 5. Easy memory trick

- **Door, Engine, Address.**
- **Door:** security group (is the port open?).
- **Engine:** Jenkins service (is it running?).
- **Address:** Tomcat port (are you calling the right one?).

---

## 6. Quick Recap Table

| Item | Key point |
|---|---|
| Security group | Server firewall, open the needed ports |
| Jenkins status | `systemctl status jenkins` |
| Jenkins start | `systemctl start jenkins` |
| Jenkins logs | `journalctl -u jenkins` |
| Tomcat port | Check `conf/server.xml` |
| Listening port | `ss -tulnp` |
