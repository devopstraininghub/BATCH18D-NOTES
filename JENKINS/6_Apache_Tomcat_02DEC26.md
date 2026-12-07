# Apache Tomcat

**Topic:** What Tomcat is, its layout, and installing Tomcat 9 on a Linux server

Friends, in the last class we learned the Jenkins Freestyle job and Linux cron jobs. A Jenkins job builds a Java application and creates a WAR file. That WAR file needs a server to run on. Today we learn Apache Tomcat, that server, and install it on our Amazon Linux machine.

---

## 1. What Is Apache Tomcat?

- Apache Tomcat is an open-source web server and Servlet container.
- It runs Java-based web applications.

| # | Java technology Tomcat supports |
|---|---|
| 1 | Java Servlets |
| 2 | JavaServer Pages (JSP) |
| 3 | WebSocket |
| 4 | Jakarta Servlet applications |

**Simple definition:** Tomcat is a server used to deploy and run Java web applications.

| # | Why we use Tomcat |
|---|---|
| 1 | Host Java web applications |
| 2 | Deploy WAR files |
| 3 | Run Java Servlet applications |
| 4 | Give HTTP access to applications |
| 5 | Manage Java application requests |

**Real-world DevOps example:**

- A developer writes a Java web application.
- The developer generates a WAR file.
- The DevOps engineer deploys the WAR file into Tomcat.
- Users open the application in a browser.

```text
Developer
    |
    v
Java Application
    |
    v
Build using Maven
    |
    v
Generate WAR File
    |
    v
Deploy WAR to Tomcat
    |
    v
User accesses application
```

---

## 2. What Is a WAR File?

- WAR means Web Application Archive.
- A WAR file is a packaged Java web application.

```text
myapp.war
```

| # | A WAR file contains |
|---|---|
| 1 | Java application classes |
| 2 | Libraries |
| 3 | Web resources |
| 4 | Application configuration |

- Without a WAR file, we would copy many files one by one.
- With a WAR file, we package the application into one file.
- Tomcat can deploy this one file.

---

## 3. Tomcat Architecture (Basic)

```text
USER / BROWSER
      |
      v
HTTP REQUEST
      |
      v
TOMCAT SERVER
      |
      v
CONNECTOR
      |
      v
SERVLET CONTAINER
      |
      v
JAVA WEB APPLICATION
      |
      v
HTTP RESPONSE
```

| Component | Role |
|---|---|
| Connector | Receives HTTP requests from users |
| Servlet Container | Runs Servlets and manages web application requests |
| Host | Represents a virtual host in Tomcat |
| Context | Represents one web application |

- The default HTTP port is 8080.

---

## 4. Tomcat Default Ports

| Port | Purpose |
|---|---|
| 8080 | Default HTTP connector port |
| 8443 | Common HTTPS connector port |
| 8005 | Traditional shutdown port |
| 8009 | AJP connector port (if enabled) |

- The real ports depend on `server.xml` and the Tomcat version.
- Do not expose management ports to the public.
- Do not expose the shutdown port to the public.

---

## 5. Tomcat Important Directories

| Directory | Contains |
|---|---|
| `bin/` | Startup and shutdown scripts |
| `conf/` | Configuration files |
| `lib/` | Tomcat libraries |
| `logs/` | Server and application logs |
| `webapps/` | Deployed web applications |
| `work/` | Generated working files |
| `temp/` | Temporary files |

| File | Purpose |
|---|---|
| `conf/server.xml` | Main server configuration |
| `conf/web.xml` | Default web application configuration |
| `conf/tomcat-users.xml` | Users and roles for the management applications |
| `bin/startup.sh` | Starts Tomcat on Linux |
| `bin/shutdown.sh` | Stops Tomcat on Linux |

---

## 6. Requirements Before Installation

| # | Requirement |
|---|---|
| 1 | Linux server (Amazon Linux / RHEL / Ubuntu) |
| 2 | SSH access to the server |
| 3 | Java JDK installed |
| 4 | Tomcat distribution |
| 5 | Firewall or security-group access |
| 6 | Enough disk space and memory |

- Tomcat needs a compatible Java version.
- Always check the Java requirement of the Tomcat release you install.

---

#!/bin/bash

sudo yum install java-21-amazon-corretto -y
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


## 7. Install Tomcat 9 on Amazon Linux

- Jenkins already uses port 8080 on this server.
- So we change the Tomcat port to 8081.

### Step 1: Install Java

```bash
sudo yum install java-21-amazon-corretto -y
```

**Sample output:**

```text
Package java-21-amazon-corretto-1:21.0.x-1.amzn2023.1.x86_64 is already installed.
Dependencies resolved.
Nothing to do.
Complete!
```

- If Java is not installed yet, `yum` installs it. Versions depend on the repository.

### Step 2: Download and extract Tomcat

```bash
cd /opt
sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.124/bin/apache-tomcat-9.0.124.tar.gz
sudo tar -xvf /opt/apache-tomcat-9.0.124.tar.gz
```

**Sample output:**

```text
HTTP request sent, awaiting response... 200 OK
Length: ... [application/x-gzip]
Saving to: ‘apache-tomcat-9.0.124.tar.gz’

apache-tomcat-9.0.124.tar.gz  100%[=====>]  ...

apache-tomcat-9.0.124/conf/
apache-tomcat-9.0.124/conf/catalina.policy
apache-tomcat-9.0.124/conf/server.xml
apache-tomcat-9.0.124/conf/tomcat-users.xml
...
```

- File size, speed, and the full file list depend on the release and your network.
- The download site keeps only current releases.
- If you get `404 Not Found`, open the Tomcat 9 download page and use the current version number in the URL.

### Step 3: Allow remote access to the Manager app

```bash
cd /opt/apache-tomcat-9.0.124/webapps/manager/META-INF
sudo sed -i '/<Context/,/<\/Context>/c\<Context antiResourceLocking="false" privileged="true" >\n</Context>' context.xml
cat context.xml
```

**Sample output:**

```text
<Context antiResourceLocking="false" privileged="true" >
</Context>
```

- The `sed` command replaces the whole `<Context>` block.
- The old block had a rule that allowed only local access to Manager.
- The new block removes that rule, so Manager opens from a remote browser.

### Step 4: Create the Tomcat users file

```bash
cd /opt/apache-tomcat-9.0.124/conf
sudo mv tomcat-users.xml tomcat-users_2dec2026.xml.bkp
sudo tee tomcat-users.xml > /dev/null <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<tomcat-users>
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <role rolename="manager-status"/>
  <user username="tomcat" password="tomcat" roles="manager-gui, manager-script, manager-status"/>
</tomcat-users>
EOF
ls
cat tomcat-users.xml
```

**Sample output:**

```text
catalina.policy  catalina.properties  context.xml  jaspic-providers.xml  jaspic-providers.xsd  logging.properties  server.xml  tomcat-users.xml  tomcat-users.xsd  tomcat-users_2dec2026.xml.bkp  web.xml
<?xml version="1.0" encoding="utf-8"?>
<tomcat-users>
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <role rolename="manager-status"/>
  <user username="tomcat" password="tomcat" roles="manager-gui, manager-script, manager-status"/>
</tomcat-users>
```

- The first command keeps a backup of the original file.
- The second command creates the new file with `sudo tee`, because the `conf` folder belongs to root.
- The file list can differ slightly between Tomcat releases.

| Role | Allows |
|---|---|
| `manager-gui` | Use the Manager web page |
| `manager-script` | Use Manager through scripts and tools |
| `manager-status` | View server status |

### Step 5: Change the port from 8080 to 8081

```bash
cd /opt/apache-tomcat-9.0.124/conf/
sudo sed -i 's/Connector port="8080"/Connector port="8081"/g' server.xml
grep 'Connector port' server.xml
```

**Sample output:**

```text
    <Connector port="8081" protocol="HTTP/1.1"
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
```

- The second line is a commented-out HTTPS example in the default file.
- Its exact text depends on the Tomcat release.

### Step 6: Start Tomcat

```bash
sudo /opt/apache-tomcat-9.0.124/bin/startup.sh
```

**Sample output:**

```text
Using CATALINA_BASE:   /opt/apache-tomcat-9.0.124
Using CATALINA_HOME:   /opt/apache-tomcat-9.0.124
Using CATALINA_TMPDIR: /opt/apache-tomcat-9.0.124/temp
Using JRE_HOME:        /usr
Using CLASSPATH:       /opt/apache-tomcat-9.0.124/bin/bootstrap.jar:/opt/apache-tomcat-9.0.124/bin/tomcat-juli.jar
Using CATALINA_OPTS:
Tomcat started.
```

- The `JRE_HOME` path depends on how Java is installed.

### Step 7: Open Tomcat in the browser

- Open port 8081 in the EC2 security group first.
- Then open the URL in a browser.

```text
http://<SERVER_PUBLIC_IP>:8081
http://<SERVER_PUBLIC_IP>:8081/manager/html
```

- The first URL shows the Tomcat home page.
- The second URL opens the Manager app.
- Log in with the user from `tomcat-users.xml`.
- Your server IP is different for every instance.

### Step 8: Check Tomcat from the terminal (optional)

```bash
curl -I http://localhost:8081
```

**Sample output:**

```text
HTTP/1.1 200
Content-Type: text/html;charset=UTF-8
```

- Other header lines also appear; their values depend on the release.

---

## 8. Install Steps at a Glance

| Step | Command | Purpose |
|---|---|---|
| 1 | `sudo yum install java-21-amazon-corretto -y` | Install Java |
| 2 | `sudo wget <tomcat-url>` | Download Tomcat |
| 3 | `sudo tar -xvf <file>.tar.gz` | Extract Tomcat |
| 4 | `sudo sed -i ... context.xml` | Allow remote Manager access |
| 5 | `sudo mv` + `sudo tee tomcat-users.xml` | Back up and create the users file |
| 6 | `sudo sed -i ... server.xml` | Change port to 8081 |
| 7 | `sudo .../bin/startup.sh` | Start Tomcat |

---

## 9. Easy memory trick

- **WAR = the lunch box.** Pack all the application files into one box, then hand the box to Tomcat.
- **Tomcat = the restaurant that serves Java apps.** The Connector is the front door, and the Servlet container is the kitchen.
- **Two servers, two ports.** Jenkins has 8080, so Tomcat moves to 8081.
- **Folder names tell the job:** `bin` starts it, `conf` configures it, `logs` records it, `webapps` holds the apps.

---

## 10. Quick Recap Table

| Item | Key point | Example |
|---|---|---|
| Tomcat | Web server and Servlet container for Java apps | Runs `myapp.war` |
| WAR file | Packaged Java web application | `myapp.war` |
| Connector | Receives HTTP requests | Port 8080 by default |
| Context | One web application | `/myapp` |
| `conf/server.xml` | Main configuration | Change the port here |
| `conf/tomcat-users.xml` | Manager users and roles | `manager-gui` |
| `webapps/` | Deployed apps | `webapps/manager` |
| `bin/startup.sh` | Start Tomcat | `sudo .../bin/startup.sh` |
| `bin/shutdown.sh` | Stop Tomcat | `sudo .../bin/shutdown.sh` |
| Port change | Jenkins uses 8080, Tomcat uses 8081 | `sed -i 's/Connector port="8080"/Connector port="8081"/g' server.xml` |
