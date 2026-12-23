# Nexus Repository Manager

**Topic:** What Nexus is, how to install it on Linux, and how to upload Maven artifacts to it

Friends, in the last class we prepared Jenkins interview questions. Today we start a new tool: Nexus. We have built WAR files with Maven many times, but the file stays inside the `target` folder. Nexus gives us a proper store for these artifacts.

---

## 1. What Is Nexus?

- Nexus is an artifact repository manager.
- It is made by Sonatype.
- It is open source.
- It is a Java-based software.
- It listens on port `8081`.
- It stores build artifacts such as JAR and WAR files.

| Tool | Used for |
|---|---|
| Git | Code and source code management (SCM) |
| Nexus | Artifacts |

---

## 2. Why Do We Need Nexus?

| # | Reason |
|---|---|
| 1 | Maven builds create artifacts. Nexus keeps them in one central place |
| 2 | Artifacts stay in the store with their version, not only in a build folder |
| 3 | Release and snapshot builds are kept in separate repositories |
| 4 | The team can download any version of an artifact |
| 5 | Jenkins uploads the artifact once. Other servers download it from Nexus |
| 6 | It can also store the libraries (dependencies) that Maven downloads |

**Flow:**

```text
Developer -> GitHub -> Jenkins -> Maven build -> Nexus (store artifact)
                                                    |
                                                    v
                                            Deploy to servers
```

---

## 3. Release and SNAPSHOT Versions

| Version | Meaning | Repository |
|---|---|---|
| `8.2.0` | Release: going to be released | Release repository |
| `8.2.0-SNAPSHOT` | Under development, work in progress | Snapshot repository |

- Maven decides the repository from the version in `pom.xml`.

---

## 4. Dependencies

- Nexus needs Java. In this class we use Java 17.
- The server needs enough CPU and memory. Check them first.

```bash
lscpu
free -g
```

**Sample output (shortened):**

```text
CPU(s):                          2
              total        used        free
Mem:              7           0           6
```

- Values depend on your server.

---

## 5. Linux Commands Used with Nexus

| Command | What it does |
|---|---|
| `chown -R user:group file/dir` | Changes the owner of a file or folder, with everything inside it |
| `chkconfig <service> on` | Starts a service at boot. It works like `systemctl enable` |

**Example:**

```bash
sudo chown -R nexus:nexus /app/nexus
```

**Sample output:**

```text
(no output on success)
```

---

## 6. Install Nexus on Linux

Log in to the Nexus server as root, or use `sudo`.

### 6.1 Update the server and install the tools

```bash
sudo yum update -y
sudo yum install wget -y
sudo yum install java-17-amazon-corretto -y
java --version
```

**Sample output:**

```text
openjdk 17.0.x
OpenJDK Runtime Environment Corretto-17.0.x
```

- Versions depend on your server.

### 6.2 Download and extract Nexus

```bash
mkdir /app
cd /app/
wget -O nexus.tar.gz https://download.sonatype.com/nexus/3/nexus-3.99.2-01-linux-x86_64.tar.gz
tar -xvf nexus.tar.gz
mv nexus-3.99.2-01 nexus
ll
```

**Sample output:**

```text
drwxr-xr-x. 10 root root 4096 Dec 23 10:00 nexus
drwxr-xr-x.  3 root root   20 Dec 23 10:00 sonatype-work
-rw-r--r--.  1 root root  ... nexus.tar.gz
```

- `/app/nexus` is the Nexus software.
- `/app/sonatype-work` holds the Nexus data, such as repositories and settings.
- The version number in the download link can change. Use the current one from the Sonatype download page.

### 6.3 Create a user for Nexus

```bash
adduser nexus
cat /etc/passwd | grep nexus
```

**Sample output:**

```text
nexus:x:1001:1001::/home/nexus:/bin/bash
```

- Nexus should not run as root.

### 6.4 Give the user ownership

```bash
sudo chown -R nexus:nexus /app/nexus
sudo chown -R nexus:nexus /app/sonatype-work/
ll
```

**Sample output:**

```text
drwxr-xr-x. 10 nexus nexus 4096 Dec 23 10:00 nexus
drwxr-xr-x.  3 nexus nexus   20 Dec 23 10:00 sonatype-work
```

### 6.5 Tell Nexus which user to run as

```bash
cd /app/nexus/bin/
sudo vi /app/nexus/bin/nexus.rc
cat /app/nexus/bin/nexus.rc
```

Set this line in the file:

```text
run_as_user="nexus"
```

- Check the memory settings in `nexus.vmoptions` also.

```bash
cat nexus.vmoptions
```

**Sample output (shortened):**

```text
-Xms2703m
-Xmx2703m
```

- The values depend on the Nexus version.

### 6.6 Create a service file

```bash
sudo vi /etc/systemd/system/nexus.service
```

```ini
[Unit]
Description=nexus service
After=network.target

[Service]
Type=forking
LimitNOFILE=65536
ExecStart=/app/nexus/bin/nexus start
ExecStop=/app/nexus/bin/nexus stop
User=nexus
Restart=on-abort
TimeoutSec=600

[Install]
WantedBy=multi-user.target
```

### 6.7 Start Nexus

```bash
sudo systemctl daemon-reload
sudo systemctl enable nexus
sudo systemctl start nexus
sudo systemctl status nexus
```

**Sample output:**

```text
nexus.service - nexus service
   Active: active (running)
```

- `chkconfig nexus on` does the same job as `systemctl enable nexus`.
- Nexus takes a few minutes to start the first time.

### 6.8 Get the first admin password

```bash
cat /app/sonatype-work/nexus3/admin.password
```

**Sample output:**

```text
<random-generated-password>
```

- The password is different on every installation.

---

## 7. First Login

1. Open the Nexus address in a browser.
2. Click **Sign in**.
3. Enter the user `admin` and the password from `admin.password`.
4. Follow the setup wizard and set a new password.
5. Choose whether to allow anonymous access.

```text
http://<NEXUS_SERVER_IP>:8081
```

- Allow port `8081` in the security group.
- Tomcat also used `8081` in our earlier practice. Run Nexus on a separate server, or use a different port for one of them.

---

## 8. Create the Repositories

We need one repository for releases and one for snapshots.

1. Click the gear icon (**Server administration and configuration**).
2. Click **Repositories**, then **Create repository**.
3. Select **maven2 (hosted)**.
4. Create the release repository.
5. Create the snapshot repository.

| Field | Release repository | Snapshot repository |
|---|---|---|
| Name | `batch18d-repo-release` | `batch18d-repo-snapshot` |
| Version policy | Release | Snapshot |

**Repository URLs:**

```text
http://<NEXUS_SERVER_IP>:8081/repository/batch18d-repo-release/
http://<NEXUS_SERVER_IP>:8081/repository/batch18d-repo-snapshot/
```

- In the previous batch the names were `batch17d-repo-release` and `batch17d-repo-snapshot`.

---

## 9. Configure Maven to Upload to Nexus

### 9.1 In `pom.xml` of the project

```xml
<distributionManagement>
    <snapshotRepository>
        <id>NexusRepo</id>
        <url>http://<NEXUS_SERVER_IP>:8081/repository/batch18d-repo-snapshot/</url>
    </snapshotRepository>

    <repository>
        <id>NexusRepo</id>
        <url>http://<NEXUS_SERVER_IP>:8081/repository/batch18d-repo-release/</url>
    </repository>
</distributionManagement>
```

| Tag | Meaning |
|---|---|
| `snapshotRepository` | Where `-SNAPSHOT` versions go |
| `repository` | Where release versions go |
| `id` | A name that links to the login in `settings.xml` |
| `url` | The repository address in Nexus |

### 9.2 In `settings.xml` of the Jenkins and Maven server

- File: `/etc/maven/settings.xml`
- Add this inside the `<servers>` block:

```xml
<server>
    <id>NexusRepo</id>
    <username><NEXUS_USERNAME></username>
    <password><NEXUS_PASSWORD></password>
</server>
```

- The `id` here must match the `id` in `pom.xml`.
- Replace `<NEXUS_USERNAME>` and `<NEXUS_PASSWORD>` with your own Nexus login.
- Do not put the real password in a file you push to GitHub.

---

## 10. Upload the Artifact

```bash
mvn clean deploy
```

**Sample output (shortened):**

```text
[INFO] --- maven-deploy-plugin:deploy ---
Uploading to NexusRepo: http://<NEXUS_SERVER_IP>:8081/repository/batch18d-repo-snapshot/.../devops-24.2.0-SNAPSHOT.war
Uploaded to NexusRepo: ... (30 kB at 120 kB/s)
[INFO] BUILD SUCCESS
```

- The upload goes to the snapshot repository when the version ends with `-SNAPSHOT`, and to the release repository when it does not.
- Names, sizes, and timings depend on your project.
- Check the file in Nexus: **Browse**, then select the repository.
- A release repository usually does not allow the same version to be uploaded twice. Change the version for each release.

---

## 11. Easy memory trick

- **Git = the code store. Nexus = the artifact store.**
- **Nexus listens on `8081`.**
- **Install flow: Java, download, extract, user, owner, service, start.**
- **`chown` = change owner. `chkconfig on` = start at boot.**
- **SNAPSHOT = still cooking. Release = served.**
- **`id` in `pom.xml` = `id` in `settings.xml`.**

---

## 12. Quick Recap Table

| Item | Key point |
|---|---|
| Nexus | Artifact repository manager from Sonatype |
| Type | Open source, Java-based |
| Port | `8081` |
| Java | Java 17 in this class |
| Install folder | `/app/nexus` |
| Data folder | `/app/sonatype-work` |
| Run as | `nexus` user (`nexus.rc`) |
| Service | `/etc/systemd/system/nexus.service` |
| Start at boot | `systemctl enable nexus` or `chkconfig nexus on` |
| First password | `/app/sonatype-work/nexus3/admin.password` |
| Release version | `8.2.0` |
| Snapshot version | `8.2.0-SNAPSHOT` |
| Repositories | Release and snapshot (`maven2 (hosted)`) |
| `pom.xml` | `distributionManagement` |
| `settings.xml` | `/etc/maven/settings.xml`, `server` block |
| Upload command | `mvn clean deploy` |
