# Jenkins CI/CD Mini Project

**Topic:** Automated Java web application deployment using a Jenkins Freestyle job, Maven, and Tomcat

Friends, so far we learned the Freestyle job, Manage Jenkins, and how to install Tomcat on port 8081. Today we join all of them in one mini project. A developer pushes code to GitHub, and Jenkins builds a WAR file and deploys it to Tomcat without any manual work.

---

## 1. Project Introduction

**Project name:** Automated Java Web Application Deployment Using Jenkins

- Developers push their application code to GitHub.
- Jenkins clones the source code from GitHub.
- Jenkins downloads the source code into its workspace.
- Jenkins builds the application using Maven.
- Jenkins runs Maven `clean install`.
- Jenkins generates the application artifact (a WAR file).
- Jenkins deploys the WAR file to Apache Tomcat.
- The application becomes available to users.

**GitHub repository:**

```text
https://github.com/devopstraininghub/mindcircuit17d.git
```

**Project objective:**

- Automate the complete build and deployment process.
- Do not build and deploy the application by hand.

---

## 2. What Is CI/CD?

| Term | Full form | Meaning |
|---|---|---|
| CI | Continuous Integration | Developers push code often to a shared Git repository. Jenkins checks out the code and runs the build. |
| CD | Continuous Delivery / Continuous Deployment | After a successful build and test, the artifact is delivered or deployed to the target server. |

**In our project:**

| Part | What we do |
|---|---|
| CI | GitHub code checkout + Maven build |
| CD | Deploy the generated WAR file to Tomcat |

| # | Benefit of CI/CD |
|---|---|
| 1 | Reduces manual work |
| 2 | Faster application delivery |
| 3 | Fewer human errors |
| 4 | Automates build and deployment |
| 5 | Gives build history and logs |
| 6 | Improves teamwork between development and operations |

---

## 3. Tools Used in This Project

| Tool | Purpose |
|---|---|
| GitHub | Source code repository |
| Git | Version control and checkout |
| Jenkins | CI/CD automation server |
| Jenkins Freestyle Job | Configures the automation process |
| Maven | Java build and dependency tool |
| WAR file | Generated application artifact |
| Apache Tomcat | Runs the Java web application |
| Deploy to Container plugin | Jenkins plugin that deploys the WAR |

---

## 4. Project Architecture

```text
                 DEVELOPER
                     |
                Pushes Code
                     |
                     v
                  GITHUB
                     |
              Jenkins Trigger
                     |
                     v
                  JENKINS
                     |
                     v
              FREESTYLE JOB
                     |
                     v
              GIT CHECKOUT
                     |
                     v
             JENKINS WORKSPACE
                     |
                     v
                MAVEN BUILD
                     |
                     v
               CLEAN INSTALL
                     |
                     v
               GENERATE WAR
                     |
                     v
           DEPLOY TO CONTAINER
                  PLUGIN
                     |
                     v
              TOMCAT SERVER
                     |
                     v
             JAVA APPLICATION
                     |
                     v
                 END USER
```

---

## 5. Understand the GitHub Repository

- The repository has a Maven-based Java web application.

| File / folder | Purpose |
|---|---|
| `pom.xml` | Maven project configuration file |
| `src/main/webapp/` | Web application resources |
| `Jenkinsfile` | Jenkins Pipeline configuration. Our project uses a Freestyle job, so we do not need it. |
| `Dockerfile` | Docker image build instructions |

**Important `pom.xml` details:**

| Field | Value |
|---|---|
| Group ID | `com.example` |
| Artifact ID | `facebook` |
| Version | `20.1.0` |
| Packaging | `war` |

- `war` packaging means Maven packages the application as a Web Application Archive.
- Expected artifact: `facebook-20.1.0.war`.
- Expected location: `target/facebook-20.1.0.war`.
- The artifact file name comes from the Maven settings in `pom.xml`.

---

## 6. Project Prerequisites

**Jenkins server:**

| # | Requirement |
|---|---|
| 1 | Jenkins installed and running |
| 2 | Java installed |
| 3 | Git installed |
| 4 | Maven configured |
| 5 | Deploy to Container plugin installed |

**Tomcat server:**

| # | Requirement |
|---|---|
| 1 | Apache Tomcat installed |
| 2 | Java installed |
| 3 | Tomcat service running |
| 4 | Tomcat Manager configured for deployment |
| 5 | Network connection from Jenkins to Tomcat |

```text
Jenkins Server  --------->  Tomcat Server
```

- Jenkins must reach Tomcat by its IP address and configured port.
- In our setup, Jenkins uses port 8080 and Tomcat uses port 8081.
- The Tomcat port must be open in the EC2 security group.

---

## 7. Install the Required Jenkins Plugin

**Plugin name:** Deploy to Container

- This plugin deploys WAR and EAR files to supported application containers such as Tomcat.

**Steps:**

1. Log in to Jenkins.
2. Click **Manage Jenkins**.
3. Open **Plugins**.
4. Select **Available plugins**.
5. Search for `Deploy to Container`.
6. Select the plugin.
7. Click **Install**.
8. Restart Jenkins if required.

**Why we need it:**

- It adds a deployment action to Jenkins.
- It sends the generated artifact to a supported application container.

---

## 8. Configure Tomcat for Jenkins Deployment

- Jenkins needs a login and deployment permission on Tomcat to deploy the WAR file.

### Step 1: Allow remote access to the Manager app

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

### Step 2: Add the deployment user

```bash
sudo vi /opt/apache-tomcat-9.0.124/conf/tomcat-users.xml
```

**Sample output:**

```text
(the vi editor opens the file; no text is printed)
```

- Put this content in the file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<tomcat-users>
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <role rolename="manager-status"/>
  <user username="tomcat" password="tomcat" roles="manager-gui, manager-script, manager-status"/>
</tomcat-users>
```

| Item | Meaning |
|---|---|
| `manager-script` | Allows access to the Tomcat Manager text interface (used by Jenkins) |
| `manager-gui` | Allows the Manager web page |
| `manager-status` | Allows the server status page |
| `username` | The user name Jenkins will use for deployment |
| `password` | The password of the deployment user |

- Use a strong password in production.
- Do not use the example password in production.

### Step 3: Restart Tomcat

```bash
sudo /opt/apache-tomcat-9.0.124/bin/shutdown.sh
sudo /opt/apache-tomcat-9.0.124/bin/startup.sh
```

**Sample output:**

```text
Using CATALINA_BASE:   /opt/apache-tomcat-9.0.124
Using CATALINA_HOME:   /opt/apache-tomcat-9.0.124
Using CATALINA_TMPDIR: /opt/apache-tomcat-9.0.124/temp
Using JRE_HOME:        /usr
Using CLASSPATH:       /opt/apache-tomcat-9.0.124/bin/bootstrap.jar:/opt/apache-tomcat-9.0.124/bin/tomcat-juli.jar
Tomcat stopped.
Using CATALINA_BASE:   /opt/apache-tomcat-9.0.124
...
Tomcat started.
```

- The `JRE_HOME` path depends on how Java is installed.
- Tomcat needs a restart so it reads the new `tomcat-users.xml`.

### Step 4: Tomcat Manager URL

```text
http://TOMCAT-SERVER-IP:8081/manager/text
```

- Jenkins uses the Manager text interface to deploy the application.
- Replace `TOMCAT-SERVER-IP` with your Tomcat server address.

**Check the login from the Tomcat server:**

```bash
curl -u tomcat:tomcat http://localhost:8081/manager/text/list
```

**Sample output:**

```text
OK - Listed applications for virtual host [localhost]
/:running:0:ROOT
/manager:running:0:manager
/docs:running:0:docs
/examples:running:0:examples
/host-manager:running:0:host-manager
```

- The list of applications depends on what is installed in `webapps/`.
- Replace the user and password with your own values.

**Security note:**

- Restrict Tomcat Manager access to trusted systems.
- Do not expose the Manager application to the public.

---

## 9. Configure Jenkins Credentials

- We store the Tomcat deployment login safely inside Jenkins.

**Steps:**

1. Log in to Jenkins.
2. Click **Manage Jenkins**.
3. Open **Credentials**.
4. Select the right credentials store.
5. Click **Add Credentials**.

| Field | Value |
|---|---|
| Kind | Username with password |
| Username | `tomcat` (the user from `tomcat-users.xml`) |
| Password | The Tomcat Manager password from `tomcat-users.xml` |
| ID | `tomcat-credentials` |
| Description | Tomcat deployment credentials |

- Click **Create** (or **Save**).
- Jenkins uses these credentials to log in to Tomcat during deployment.
- Never hardcode passwords in shell commands.
- Never show passwords in build logs.

---

## 10. Create the Jenkins Freestyle Job

**Job name:** `mindcircuit-deployment`

1. Log in to Jenkins.
2. Open the Jenkins Dashboard.
3. Click **New Item**.
4. Enter the job name `mindcircuit-deployment`.
5. Select **Freestyle project**.
6. Click **OK**.

- Jenkins opens the job configuration page.

### A. General

**Description:**

```text
Automated CI/CD project to clone Java application
from GitHub, build using Maven and deploy the
generated WAR file to Apache Tomcat.
```

### B. Source Code Management

| Field | Value |
|---|---|
| SCM | Git |
| Repository URL | `https://github.com/devopstraininghub/mindcircuit17d.git` |
| Credentials | Not needed for a public repository |
| Branch Specifier | `*/main` |

- For a private repository, configure Git credentials.
- Jenkins downloads the source code from the GitHub repository.

**Workspace location:**

```text
/var/lib/jenkins/workspace/mindcircuit-deployment/
```

- The real workspace path depends on the Jenkins installation and workspace settings.

### C. Build Triggers

- For the first run, start the job by hand with **Build Now**.
- Optionally, configure a GitHub webhook.

```text
Developer pushes code
        |
        v
      GitHub
        |
        v
      Webhook
        |
        v
      Jenkins
        |
        v
   Build automatically
```

- A webhook needs setup on both GitHub and Jenkins.

### D. Build Environment

- This section is optional for our basic project.
- You can enable **Add timestamps to the console output**.
- Timestamps show when each build operation happens.

### E. Build Steps

1. Click **Add build step**.
2. Choose **Invoke top-level Maven targets**.

| Field | Value |
|---|---|
| Maven Version | The Maven installation configured in Jenkins |
| Root POM | `pom.xml` |
| Goals | `clean install` |

| Goal | Meaning |
|---|---|
| `clean` | Removes the previous build output from the `target` directory |
| `install` | Runs the Maven lifecycle up to the `install` phase |

**Maven build flow:**

```text
clean
  |
  v
compile
  |
  v
test
  |
  v
package
  |
  v
verify
  |
  v
install
```

- `clean` has its own lifecycle and runs first.
- The other phases belong to the default lifecycle and run in this order.

**Expected artifact:**

```text
target/facebook-20.1.0.war
```

### F. Post-build Actions

1. Click **Add post-build action**.
2. Select **Deploy war/ear to a container**.

- This option comes from the Deploy to Container plugin.

| # | Field | Value | Meaning |
|---|---|---|---|
| 1 | WAR/EAR files | `target/*.war` | Jenkins picks the generated WAR from the `target` directory |
| 2 | Context path | `/facebook` | The app is available under the `/facebook` URL path |
| 3 | Container | The Tomcat version your plugin and server support (for example Tomcat 9.x) | Tells the plugin how to talk to Tomcat |
| 4 | Credentials | `tomcat-credentials` | The credentials created earlier |
| 5 | Tomcat URL | `http://TOMCAT-SERVER-IP:8081` | Replace with your real Tomcat address |
| 6 | Deploy on failure | Keep unchecked | Do not deploy when the Maven build has failed |

### G. Save the Job

- Click **Save**.
- The Freestyle job configuration is complete.

---

## 11. Execute the Jenkins Job

1. Open the Jenkins job `mindcircuit-deployment`.
2. Click **Build Now**.
3. Open **Build History**.
4. Click the latest build number.
5. Click **Console Output**.

**What happens during execution:**

| Step | Action |
|---|---|
| 1 | Jenkins starts the build |
| 2 | Jenkins checks out the source code from GitHub |
| 3 | The source code is downloaded into the workspace |
| 4 | Maven runs `clean install` |
| 5 | The application code is compiled |
| 6 | The configured tests run |
| 7 | The WAR artifact is generated |
| 8 | The Deploy to Container plugin runs |
| 9 | The plugin connects to Tomcat Manager |
| 10 | The WAR file is deployed to Tomcat |

**Sample output (shortened):**

```text
Started by user admin
Running as SYSTEM
Building in workspace /var/lib/jenkins/workspace/mindcircuit-deployment
 > git rev-parse --resolve-git-dir ...
Fetching upstream changes from https://github.com/devopstraininghub/mindcircuit17d.git
Checking out Revision ... (refs/remotes/origin/main)
[INFO] Building war: /var/lib/jenkins/workspace/mindcircuit-deployment/target/facebook-20.1.0.war
[INFO] BUILD SUCCESS
[DeployPublisher][INFO] Attempting to deploy 1 war file(s)
[DeployPublisher][INFO] Deploying /var/lib/jenkins/workspace/mindcircuit-deployment/target/facebook-20.1.0.war to container Tomcat 9.x Remote with context facebook
Finished: SUCCESS
```

- The exact output depends on the Jenkins, Maven, and plugin versions.
- Commit IDs, paths, and timings are different on every run.
- The expected final line is `Finished: SUCCESS`.

---

## 12. Verify the Application Deployment

- After a successful deployment, open a browser.

```text
http://TOMCAT-SERVER-IP:8081/facebook
```

| Part | Meaning |
|---|---|
| `TOMCAT-SERVER-IP` | IP address of the Tomcat server |
| `8081` | Tomcat HTTP port in our setup |
| `facebook` | Application context path set in Jenkins |

- If the deployment worked and the app has a valid home page, it opens.

**Check from the terminal:**

```bash
curl -I http://TOMCAT-SERVER-IP:8081/facebook/
```

**Sample output:**

```text
HTTP/1.1 200
Content-Type: text/html;charset=UTF-8
```

- The status code depends on the application home page.
- On HTTP 404, check the deployment context path.
- On HTTP 404, check the application endpoints.
- On HTTP 404, check the Tomcat logs.

---

## 13. Complete CI/CD Execution Flow

```text
Developer pushes code
          |
          v
       GitHub
          |
          v
    Jenkins Webhook
          |
          v
     Freestyle Job
          |
          v
     Git Checkout
          |
          v
    Jenkins Workspace
          |
          v
   Maven clean install
          |
          v
     Compile + Test
          |
          v
      Package WAR
          |
          v
facebook-20.1.0.war
          |
          v
Deploy to Container Plugin
          |
          v
     Tomcat Manager
          |
          v
      Tomcat Server
          |
          v
    Application Running
          |
          v
        End User
```

---

## 14. Common Errors and Solutions

| # | Error | Possible reasons | Solution |
|---|---|---|---|
| 1 | GitHub checkout failed | Wrong repository URL; Git not installed; wrong branch name; invalid credentials for a private repository | Check the repository URL, Git installation, and credentials |
| 2 | Maven build failure | Java version mismatch; Maven not configured; compilation errors; dependency download failure; test failures | Read the Console Output and check the Java and Maven setup |
| 3 | WAR file not found | Wrong artifact path | Check `target/*.war` and confirm Maven generated the WAR |
| 4 | Tomcat Manager 401 | Authentication failed | Check the Jenkins Tomcat user name and password |
| 5 | Tomcat Manager 403 | Missing `manager-script` role; Manager IP restrictions; wrong Manager configuration | Check `tomcat-users.xml` and the Manager access settings |
| 6 | Connection refused | Tomcat stopped; wrong IP or port; firewall block; security group block | Check Tomcat status and network connection |
| 7 | Application shows 404 | Wrong context path; WAR deployment failed; the app has no such endpoint; deployment error | Check the Tomcat logs and the application URL |

---

## 15. Important Project Concepts

| Term | Meaning |
|---|---|
| Jenkins workspace | The directory where Jenkins checks out source code and runs build steps |
| Maven | A Java build and dependency management tool |
| `clean install` | Removes old build output and runs the Maven lifecycle through the `install` phase |
| Artifact | The generated output of the build (in our project `facebook-20.1.0.war`) |
| WAR file | Web Application Archive; packages a Java web application for deployment |
| Tomcat | A Java web server and Servlet container |
| Deploy to Container plugin | A Jenkins plugin that deploys WAR/EAR files to supported containers |
| Context path | The URL path under which an app runs in Tomcat (for example `/facebook`) |

---

## 16. Easy memory trick

| Part | Remember as |
|---|---|
| GitHub | Source code |
| Jenkins | Automation |
| Freestyle | Job configuration |
| Workspace | Source code checkout location |
| Maven | Build tool |
| Clean install | Build and install |
| WAR | Generated application artifact |
| Deploy to Container | Deployment plugin |
| Tomcat | Runs the Java web application |

**Final flow:** GitHub -> Jenkins -> Workspace -> Maven clean install -> WAR file -> Deploy to Container plugin -> Tomcat -> Application live.

- **Courier service:** GitHub holds the parcel (code). Jenkins packs it (WAR). The plugin delivers it to Tomcat's address (URL and port).
- **401 = wrong password. 403 = right password, wrong permission.**
- **Port check:** Jenkins 8080, Tomcat 8081.

---

## 17. Quick Recap Table

| Item | Key point | Example |
|---|---|---|
| Project | Freestyle CI/CD to Tomcat | `mindcircuit-deployment` |
| Repository | Maven web app on GitHub | `devopstraininghub/mindcircuit17d` |
| Plugin | Deploys the WAR | Deploy to Container |
| Tomcat user | Needs `manager-script` | `tomcat-users.xml` |
| Credentials ID | Stored in Jenkins | `tomcat-credentials` |
| Build step | Maven goals | `clean install` |
| Artifact | Built by Maven | `target/facebook-20.1.0.war` |
| Post-build action | Deploy war/ear to a container | `target/*.war`, `/facebook` |
| Tomcat URL | Server address and port | `http://TOMCAT-SERVER-IP:8081` |
| Verify | Open the app URL | `http://TOMCAT-SERVER-IP:8081/facebook` |
| Errors | 401 login, 403 role, 404 path | See the error table |
