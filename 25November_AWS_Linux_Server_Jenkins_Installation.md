# AWS Linux Server and Jenkins Installation

**Topic:** AWS Free Tier, Amazon Linux server, installing and managing Jenkins

Friends, last time we saw the DevOps flow and practised basic Linux commands in Git Bash. Today we get a real Linux server on AWS. Then we install Jenkins on it and learn how to start, stop, and check it.

---

## 1. Cancel a Running Command

- Press `Ctrl + C` to cancel a running operation.
- Use it when a command hangs or runs too long.

---

## 2. Account Setup

### 2.1 GitHub account

- Create a GitHub account.
- Developers push application code here.
- Jenkins pulls the code from here.

### 2.2 AWS Free Tier account

- AWS Free Tier lets new users try AWS services without paying immediately.
- It is used for learning AWS.
- It is used for practice.
- It is used for small experiments.
- It is useful for beginners in cloud.

| Use | Example in this course |
|---|---|
| Learning AWS | Launch an EC2 instance |
| Practice | Install Jenkins on that instance |
| Small experiments | Deploy a Java app on Tomcat |

---

## 3. Server: Amazon Linux

- Create an Amazon Linux server (EC2 instance) in AWS.
- Connect to it with SSH.
- Jenkins will be installed on this server.

---

## 4. Install Jenkins on Amazon Linux

- Reference: https://www.jenkins.io/doc/tutorials/tutorial-for-installing-jenkins-on-AWS/

### 4.1 Commands

```bash
sudo mount -o remount,size=4G /tmp
sudo yum update -y
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
sudo yum upgrade -y
sudo yum install java-21-amazon-corretto -y
sudo yum install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

### 4.2 What each command does

| Command | Purpose |
|---|---|
| `sudo mount -o remount,size=4G /tmp` | Makes `/tmp` 4 GB so large installs do not run out of space |
| `sudo yum update -y` | Updates the package list and installed packages |
| `sudo wget -O /etc/yum.repos.d/jenkins.repo ...` | Downloads the Jenkins repository file |
| `sudo rpm --import ...jenkins.io-2026.key` | Imports the key that verifies Jenkins packages |
| `sudo yum upgrade -y` | Upgrades packages again, now with the Jenkins repo |
| `sudo yum install java-21-amazon-corretto -y` | Installs Java 21 (Jenkins needs Java) |
| `sudo yum install jenkins -y` | Installs Jenkins |
| `sudo systemctl start jenkins` | Starts the Jenkins service |
| `sudo systemctl enable jenkins` | Starts Jenkins automatically after a reboot |

### 4.3 Sample output

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

```text
Created symlink /etc/systemd/system/multi-user.target.wants/jenkins.service → /usr/lib/systemd/system/jenkins.service.
```

- The `start` command prints nothing when it works.
- Download sizes, package versions, and timings during `yum` depend on the day you install and your instance.

---

## 5. Manage the Jenkins Service

- Jenkins runs as a `systemd` service.
- Use `systemctl` to control it.

```bash
sudo systemctl start jenkins
```

**Sample output:**

```text
(no output when the service starts successfully)
```

```bash
sudo systemctl stop jenkins
```

**Sample output:**

```text
(no output when the service stops successfully)
```

```bash
sudo systemctl status jenkins
```

**Sample output:**

```text
● jenkins.service - Jenkins Continuous Integration Server
     Loaded: loaded (/usr/lib/systemd/system/jenkins.service; enabled; preset: disabled)
     Active: active (running) since Tue 2026-11-25 10:30:12 UTC; 5min ago
   Main PID: 2345 (java)
```

- The PID, date, and uptime depend on your server.

```bash
sudo systemctl enable jenkins
```

**Sample output:**

```text
(no output if Jenkins is already enabled)
```

| Command | Effect |
|---|---|
| `systemctl start jenkins` | Starts Jenkins |
| `systemctl stop jenkins` | Stops Jenkins |
| `systemctl status jenkins` | Shows if Jenkins is running |
| `systemctl enable jenkins` | Starts Jenkins on every boot |

---

## 6. Easy memory trick

- **`start` = switch on now. `enable` = switch on after every reboot.** You usually need both.
- **`yum` = Red Hat family. `apt` = Ubuntu family.**
- **Java first, Jenkins second.** Jenkins is a Java program and cannot run without Java.

---

## 7. Quick Recap Table

| Topic | Key point |
|---|---|
| `Ctrl + C` | Cancels a running command |
| AWS Free Tier | Free practice account for beginners |
| Server | Amazon Linux EC2 instance |
| Jenkins repo | `/etc/yum.repos.d/jenkins.repo` |
| Java for Jenkins | `java-21-amazon-corretto` |
| Start Jenkins | `sudo systemctl start jenkins` |
| Auto-start on boot | `sudo systemctl enable jenkins` |
| Check status | `sudo systemctl status jenkins` |
