# Automate Jenkins and Tomcat with EC2 User Data

**Topic:** Installing Jenkins and Tomcat automatically, a Freestyle deployment job, and forking the repository

Friends, last time we upgraded Jenkins by hand. Installing servers by hand also takes time. Today we give one script to AWS, and the new EC2 instance installs Jenkins and Tomcat by itself. Then we deploy our own copy of an application with a Freestyle job.

---

## 1. What Is EC2 User Data?

- User data is a script you give to an EC2 instance when you launch it.
- The instance runs it automatically on its first boot.
- It runs as the `root` user.
- Real-world use: create many identical build servers without typing commands on each one.

---

## 2. The Script

```bash
#!/bin/bash

sudo mount -o remount,size=4G /tmp
sudo yum update -y
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
sudo yum upgrade -y
sudo yum install java-21-amazon-corretto -y
sudo yum install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo yum install git maven -y

cd /opt
sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.124/bin/apache-tomcat-9.0.124.tar.gz
sudo tar -xvf /opt/apache-tomcat-9.0.124.tar.gz

cd /opt/apache-tomcat-9.0.124/webapps/manager/META-INF
sudo sed -i '/<Context/,/<\/Context>/c\<Context antiResourceLocking="false" privileged="true" >\n</Context>' context.xml

cd /opt/apache-tomcat-9.0.124/conf
sudo mv tomcat-users.xml tomcat-users_7dec2026.xml.bkp
sudo tee tomcat-users.xml > /dev/null <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<tomcat-users>
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <role rolename="manager-status"/>
  <user username="tomcat" password="tomcat" roles="manager-gui, manager-script, manager-status"/>
</tomcat-users>
EOF

cd /opt/apache-tomcat-9.0.124/conf/
sudo sed -i 's/Connector port="8080"/Connector port="8090"/g' server.xml

sudo /opt/apache-tomcat-9.0.124/bin/startup.sh
```

| Part | Purpose |
|---|---|
| `mount -o remount,size=4G /tmp` | Gives `/tmp` more space |
| Jenkins repo and key | Lets `yum` install Jenkins |
| `java-21-amazon-corretto` | Java for Jenkins and Tomcat |
| `jenkins` | The CI/CD server |
| `git maven` | Download code and build it |
| Tomcat `wget` and `tar` | Download and extract Tomcat |
| `sed` on `context.xml` | Allows remote Manager access |
| `tomcat-users.xml` | Creates the deployment user |
| `sed` on `server.xml` | Moves Tomcat to port 8090 |
| `startup.sh` | Starts Tomcat |

- Use a strong password instead of the example password on any real server.

---

## 3. Launch the Instance with User Data

1. Open EC2 in the AWS console.
2. Click **Launch instance**.
3. Choose Amazon Linux.
4. Allow ports 22, 8080, and 8090 in the security group.
5. Open **Advanced details**.
6. Paste the script into the **User data** box.
7. Click **Launch instance**.

| Port | Used by |
|---|---|
| 22 | SSH |
| 8080 | Jenkins |
| 8090 | Tomcat |

### Check that the script finished

```bash
sudo tail -5 /var/log/cloud-init-output.log
```

**Sample output:**

```text
Using CATALINA_BASE:   /opt/apache-tomcat-9.0.124
...
Tomcat started.
Cloud-init v. ... finished at ...
```

- The script takes a few minutes. The time depends on the instance and network.

### Get the first Jenkins password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

**Sample output:**

```text
(a long random text; it is different on every server)
```

---

## 4. Freestyle Job: Build and Deploy `mindcircuit18d`

- The job builds the Java web application with Maven.
- It deploys the WAR file with the **Deploy to Container** plugin.

| Section | Setting |
|---|---|
| Job type | Freestyle project |
| Source Code Management | Git |
| Repository URL | `https://github.com/devopstraininghub/mindcircuit18d.git` |
| Branch | `*/main` |
| Build step | Invoke top-level Maven targets |
| Goals | `clean install` |
| Post-build action | Deploy war/ear to a container |
| WAR/EAR files | `**/*.war` |
| Context path | `b18app` |
| Container | Tomcat 9.x |
| Credentials ID | `tomcat` |
| Tomcat URL | `http://<TOMCAT_SERVER_IP>:8090/` |

**Sample output (end of Console Output):**

```text
[INFO] BUILD SUCCESS
[DeployPublisher][INFO] Attempting to deploy 1 war file(s)
Finished: SUCCESS
```

- Open `http://<TOMCAT_SERVER_IP>:8090/b18app` to see the application.

---

## 5. Customize the Application for Yourself

1. Fork the repository.
2. Change the application name in `pom.xml` in your fork.
3. Change the repository URL in your Jenkins job to your fork.
4. Change the context path in the Deploy to Container settings.
5. Build the job again.

```xml
<artifactId>yourname-app</artifactId>
```

**Sample output (new WAR name):**

```text
target/yourname-app-<version>.war
```

- The version comes from your `pom.xml`.
- The WAR name can differ if `pom.xml` sets a `finalName`.

---

## 6. How to Fork a Repository

- A fork is your own copy of another person's repository, under your GitHub account.

**Steps:**

1. Log in to GitHub.
2. Open `https://github.com/devopstraininghub/mindcircuit18d`.
3. Click **Fork** at the top right.
4. Choose your account.
5. Click **Create fork**.

```bash
git clone https://github.com/<YOUR_USERNAME>/mindcircuit18d.git
```

**Sample output:**

```text
Cloning into 'mindcircuit18d'...
Receiving objects: 100% (...), done.
```

```bash
cd mindcircuit18d
git add pom.xml
git commit -m "Change application name"
git push
```

**Sample output:**

```text
[main abc1234] Change application name
 1 file changed, 1 insertion(+), 1 deletion(-)
To https://github.com/<YOUR_USERNAME>/mindcircuit18d.git
   ...  main -> main
```

- Commit IDs are different for every commit.

### Benefits of forking

| # | Benefit |
|---|---|
| 1 | You get your own copy to practise on |
| 2 | The original repository stays safe |
| 3 | You can change code without asking for write access |
| 4 | Your Jenkins job can use your own repository |
| 5 | You can send your changes back with a pull request |

---

## 7. Easy memory trick

- **User data = instructions on the box.** The new server reads them when it is first switched on.
- **Fork = your own photocopy of the project.** Write on your copy, and the original stays clean.
- **Clone = bring a repository to your machine. Fork = copy it to your GitHub account.**
- **8080 for Jenkins, 8090 for Tomcat.**

---

## 8. Quick Recap Table

| Item | Key point |
|---|---|
| User data | Script that runs at first boot |
| Script installs | Java, Jenkins, Git, Maven, Tomcat |
| Script log | `/var/log/cloud-init-output.log` |
| Ports | 22, 8080, 8090 |
| Job | Freestyle, `clean install`, Deploy to Container |
| Customize | Fork, change `pom.xml`, change context path |
| Fork | Your own copy on GitHub |
