# Jenkins Upgrade

**Topic:** Upgrading Jenkins safely with a backup and a rollback plan (plus `mv` and `cp`)

Friends, last time we built the CI/CD mini project that deploys a WAR file to Tomcat. A real Jenkins server like that must be kept up to date. Today we look at `mv` and `cp`, and then use them to upgrade Jenkins.

---

## 1. `mv` and `cp`

| Command | What it does |
|---|---|
| `mv` | Moves or renames files and directories |
| `cp` | Copies files and directories |

```bash
touch oldfile.txt sourcefile.txt
mv oldfile.txt newfile.txt
cp sourcefile.txt destinationfile.txt
ls
```

**Sample output:**

```text
destinationfile.txt  newfile.txt  sourcefile.txt
```

- After `mv`, the old name is gone.
- After `cp`, both the source and the copy exist.

---

## 2. Why Do We Upgrade Jenkins?

| # | Reason |
|---|---|
| 1 | Security patches (very important) |
| 2 | Bug fixes |
| 3 | New features |
| 4 | Plugin compatibility |
| 5 | Performance improvements |

- Regular upgrades are mandatory in production.

---

## 3. What Is `jenkins.war`?

- `jenkins.war` is the core Jenkins application file.
- The Jenkins service runs using this WAR file.

```text
/usr/share/java/jenkins.war
```

---

## 4. Before You Upgrade

- Always take a backup before upgrading.

| Back up | Location |
|---|---|
| `jenkins.war` file | `/usr/share/java/jenkins.war` |
| Jenkins home directory | `/var/lib/jenkins/` |

---

## 5. Upgrade Steps

### Step 1: Stop Jenkins, back up the WAR, and remove it

```bash
sudo systemctl stop jenkins
sudo cp -rp /usr/share/java/jenkins.war /usr/share/java/jenkins.war.bak_04dec2026
cd /usr/share/java/
sudo rm -rf jenkins.war
ls jenkins*
```

**Sample output:**

```text
jenkins.war.bak_04dec2026
```

- `-p` keeps the ownership, permissions, and dates of the file.
- Put the date in the backup name, so you know when it was taken.

### Step 2: Back up Jenkins home

| Jenkins home contains |
|---|
| Jobs |
| Configurations |
| Plugins |
| Credentials |

```bash
sudo cp -rp /var/lib/jenkins /var/lib/jenkins_backup
sudo du -sh /var/lib/jenkins_backup
```

**Sample output:**

```text
850M	/var/lib/jenkins_backup
```

- The size depends on your jobs and plugins.

### Step 3: Download the new WAR

```bash
cd /usr/share/java/
sudo wget https://get.jenkins.io/war/2.559/jenkins.war
ls jenkins*
```

**Sample output:**

```text
Saving to: ‘jenkins.war’
jenkins.war   100%[=====>]  ...
jenkins.war  jenkins.war.bak_04dec2026
```

- `2.559` is the version number. Change it to the version you want.
- The `/war/` path holds weekly releases.
- The `/war-stable/` path holds LTS (long-term support) releases.

### Step 4: Restart Jenkins

```bash
sudo systemctl restart jenkins
sudo systemctl status jenkins
```

**Sample output:**

```text
● jenkins.service - Jenkins Continuous Integration Server
     Active: active (running) since Fri 2026-12-04 10:20:00 UTC; 20s ago
```

- Dates and times depend on your server.

### Step 5: Verify the upgrade

- Log in to the Jenkins UI.
- Check the version on the dashboard.
- Check that your jobs still work.

---

## 6. Rollback (If Something Goes Wrong)

### 6.1 Restore the old WAR

```bash
sudo systemctl stop jenkins
sudo mv /usr/share/java/jenkins.war.bak_04dec2026 /usr/share/java/jenkins.war
sudo systemctl start jenkins
```

**Sample output:**

```text
(no output when the commands work)
```

### 6.2 Restore Jenkins home (if the data is also affected)

```bash
sudo systemctl stop jenkins
sudo mv /var/lib/jenkins /var/lib/jenkins_failed
sudo cp -rp /var/lib/jenkins_backup /var/lib/jenkins
sudo systemctl start jenkins
```

**Sample output:**

```text
(no output when the commands work)
```

---

## 7. Real DevOps Best Practices

- Test the upgrade in staging first.
- Back up before the upgrade.
- Check plugin compatibility.
- Upgrade plugins after the Jenkins upgrade.
- Monitor logs after the upgrade.

---

## 8. Important File Locations

| Item | Location |
|---|---|
| Jenkins WAR | `/usr/share/java/jenkins.war` |
| Jenkins home | `/var/lib/jenkins/` |
| Log file | `/var/log/jenkins/jenkins.log` |

- On installs managed by `systemd`, the log file may not exist.
- Read the logs there with `sudo journalctl -u jenkins`.

```bash
sudo journalctl -u jenkins -n 5
```

**Sample output:**

```text
Dec 04 10:20:00 jenkins-server jenkins[2345]: ... Jenkins is fully up and running
```

---

## 9. The Upgrade in Short

1. Stop the Jenkins service.
2. Back up `jenkins.war`.
3. Back up the Jenkins home directory.
4. Download the new `jenkins.war` from the official site.
5. Replace the old WAR with the new one.
6. Start the Jenkins service.
7. If there is a problem, restore the old WAR and Jenkins home from the backup.

---

## 10. Easy memory trick

- **S-B-D-S-V:** Stop, Backup, Download, Start, Verify.
- **Two backups, always:** the engine (`jenkins.war`) and the memory (Jenkins home).
- **`mv` = shift the file. `cp` = photocopy the file.**

---

## 11. Quick Recap Table

| Step | Command |
|---|---|
| Stop | `sudo systemctl stop jenkins` |
| Back up WAR | `sudo cp -rp jenkins.war jenkins.war.bak_<date>` |
| Back up home | `sudo cp -rp /var/lib/jenkins /var/lib/jenkins_backup` |
| Download | `sudo wget https://get.jenkins.io/war/<version>/jenkins.war` |
| Restart | `sudo systemctl restart jenkins` |
| Verify | Check the version and run a job |
| Rollback | Restore the old WAR and start Jenkins |
