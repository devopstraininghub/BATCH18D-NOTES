# Jenkins Freestyle Project

**Topic:** Creating and configuring your first Freestyle job

Friends, last time we explored Manage Jenkins and saw where plugins, tools, credentials, and nodes live. Today we use them. We create our first Freestyle job and go through every section of its configuration page.

---

## 1. What Is a Freestyle Project?

- A Freestyle project is a traditional Jenkins job.
- It automates software development and DevOps activities.

| # | What a Freestyle job can do |
|---|---|
| 1 | Download source code from GitHub |
| 2 | Compile applications |
| 3 | Build applications |
| 4 | Execute shell commands |
| 5 | Run test cases |
| 6 | Generate build artifacts |
| 7 | Archive generated files |
| 8 | Send email notifications |
| 9 | Trigger other Jenkins jobs |
| 10 | Automate deployment activities |

- Instead of typing the same commands every time, we configure Jenkins to run them.

**Real-world example:** a developer pushes Java code to GitHub. Jenkins then:

1. Downloads the source code.
2. Runs Maven commands.
3. Compiles the Java code.
4. Runs unit tests.
5. Generates a JAR file.
6. Archives the JAR file.

---

## 2. Create Your First Freestyle Job

1. Log in to Jenkins.
2. Open the Jenkins Dashboard.
3. Click **New Item**.
4. Enter the job name `first-freestyle-job`.
5. Select **Freestyle project**.
6. Click **OK**.

- Jenkins opens the job configuration page.
- The page has several sections.

| Section | Question it answers |
|---|---|
| General | What is this job? |
| Source Code Management | Where is the code? |
| Build Triggers | When should it start? |
| Build Environment | How should the build be prepared? |
| Build Steps | What should it run? |
| Post-build Actions | What happens after the build? |

---

## 3. General Section

- It holds basic job settings.

### 3.1 Description

- It describes the purpose of the job.

```text
This job downloads source code from GitHub,
builds the Java application using Maven and
archives the generated JAR file.
```

- An organization may have hundreds of jobs.
- Descriptions help admins understand each job.

### 3.2 Discard Old Builds

- It removes old build records automatically.
- It controls Jenkins disk usage.

```text
Days to keep builds          = 30
Max number of builds to keep = 10
```

- Keep builds for up to 30 days.
- Keep a maximum of 10 builds.

**Real-world example:**

- Jenkins runs 100 builds every day.
- Keeping every record forever uses a lot of disk space.
- Discard Old Builds controls this.

### 3.3 GitHub Project

- It takes the GitHub project URL.

```text
https://github.com/company/java-project
```

- It adds a link to the project on the Jenkins job page.

### 3.4 This Project Is Parameterized

- It passes inputs to a job before it runs.

```text
Parameter type: Choice Parameter
Name:           ENVIRONMENT
Choices:        dev
                test
                prod
```

- The user selects the environment before starting the job.
- The same job can deploy to different environments.

### 3.5 Throttle Builds

- It controls how often or how many times a job runs together.
- The exact options depend on the installed plugin and settings.
- It stops too many builds of the same application from running at once.

### 3.6 Execute Concurrent Builds If Necessary

- It controls whether many builds of the same job can run at the same time.

| State | Behaviour |
|---|---|
| Unchecked | A new build waits while the previous build runs |
| Checked | Jenkins can run many builds at once, if executors are free |

**Real-world example:**

- Many developers trigger builds at the same time.
- Concurrent builds improve throughput.

- If many builds deploy to the same server, conflicts can occur.
- If many builds change the same files, conflicts can occur.

### 3.7 Restrict Where This Project Can Be Run

- It selects a specific agent using labels.

```text
Label Expression: linux
```

- Jenkins schedules the job on an available node with the `linux` label.

| Agent | Work |
|---|---|
| Linux Agent | Maven builds |
| Docker Agent | Docker image builds |
| Deploy Agent | Application deployment |

### 3.8 Quiet Period

- It sets how long Jenkins waits before it starts a build after a trigger.

```text
Quiet period = 5 seconds
```

- It helps when many trigger events arrive close together.

### 3.9 Other General Options

- More options appear depending on version and plugins.

| # | Example |
|---|---|
| 1 | Build environment preparation |
| 2 | Custom workspace |
| 3 | Job retention |
| 4 | Advanced job properties |

---

## 4. Source Code Management (SCM)

- SCM tells Jenkins where to download the source code.

| # | Option |
|---|---|
| 1 | None |
| 2 | Git |
| 3 | Subversion (if the plugin is installed) |

- In our example, select **Git**.

### 4.1 Repository URL

```text
https://github.com/USERNAME/REPOSITORY.git
https://github.com/example/java-project.git
```

- Jenkins uses this URL to download the code.

### 4.2 Credentials

- If the GitHub repository is private, add credentials.
- Example credential ID: `github-token`.
- For public repositories, credentials may not be needed.

```text
Manage Jenkins -> Credentials -> Add Credentials
```

### 4.3 Branch Specifier

- It decides which branch Jenkins checks out.

| Value | Branch checked out |
|---|---|
| `*/main` | main |
| `*/develop` | develop |
| `*/feature-login` | feature-login |
| `*/release` | release |

### 4.4 Repository Browser

- It is optional.
- It links repository changes to an external repository browser.

### 4.5 Additional Behaviours

- The Git plugin gives extra checkout options.

| # | Option |
|---|---|
| 1 | Clean before checkout |
| 2 | Shallow clone |
| 3 | Checkout to a specific local branch |
| 4 | Sparse checkout |
| 5 | Custom refspec |

**Real-world example:**

- A developer pushes code to the main branch.
- Jenkins downloads the latest code from GitHub.
- Jenkins places it in the job workspace.

```text
/var/lib/jenkins/workspace/first-freestyle-job/
```

---

## 5. Build Triggers

- Build Triggers decide **when** Jenkins starts the job.

### 5.1 Trigger Builds Remotely

- It starts a job through an authenticated remote request.
- Example use: another automation system must start a Jenkins job.
- Set an **Authentication Token** in the job, then call the job URL with that token.

```bash
curl -i "http://98.81.164.66:8080/job/prod-cicd-job/build?token=abc123"
```

**Sample output:**

```text
HTTP/1.1 201 Created
Location: http://98.81.164.66:8080/queue/item/12/
```

- The queue item number depends on your Jenkins.
- If Jenkins needs a login, the reply can be `403 Forbidden` until you add user credentials to the request.

### 5.2 Build After Other Projects Are Built

- It starts a job after another job finishes.

```text
Job 1: Build Application
          |
          v
Job 2: Deploy Application
```

- Job 2 starts based on the upstream result condition you set.

### 5.3 Build Periodically

- It runs a job on a schedule.

| Schedule | Meaning |
|---|---|
| `H 2 * * *` | About once a day around 2 AM |
| `H/15 * * * *` | About every 15 minutes |

- It runs on the schedule.
- It does not need source code changes.

### 5.4 GitHub Hook Trigger for GITScm Polling

- It works with GitHub webhook integration.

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
   Build starts
```

- When a developer pushes code, GitHub sends a webhook message to Jenkins.
- Jenkins can start the build automatically.

### 5.5 Poll SCM

- Jenkins checks the Git repository for changes from time to time.

```text
H/5 * * * *
```

- Jenkins checks about every five minutes.
- If it finds changes, it starts a build.

| Trigger | How it works |
|---|---|
| Build Periodically | Runs the job on a schedule |
| Poll SCM | Checks the repository and builds only when changes are found |
| GitHub Webhook | GitHub tells Jenkins when an event happens |

---

## 6. Build Environment

- It sets up the environment for the build.
- The options depend on the installed plugins.

### 6.1 Delete Workspace Before Build Starts

- It deletes the old workspace content before the next build.

```text
/var/lib/jenkins/workspace/first-freestyle-job/
```

- It stops old files from affecting the current build.

**Real-world example:**

- A previous build created an old JAR file.
- Cleaning the workspace avoids confusion between old and new artifacts.

### 6.2 Use Secret Text(s) or File(s)

- It makes Jenkins credentials available to build steps.

```text
Credential ID: github-token
Variable:      GITHUB_TOKEN
```

- Use it when a build needs authentication.
- Never print real tokens or passwords in console logs.

### 6.3 Add Timestamps to the Console Output

- It adds a time to every log line.

```text
15:30:01 Started by user admin
15:30:03 Checking out source code
15:30:10 Build started
15:30:25 Build completed
```

- It shows when each operation started.
- It shows how long the build took.

### 6.4 Abort the Build If It Is Stuck

- It stops a build when a timeout or inactivity limit is reached.
- The exact option depends on the plugin.

**Real-world example:**

- A build waits forever for a server reply.
- A timeout stops it from running forever.

### 6.5 Inject Environment Variables

- Where available, it sets environment variables for the build.

```text
ENVIRONMENT=dev
APPLICATION_NAME=myapp
```

- Build steps can use these variables.

### 6.6 Other Environment Options

| # | Option |
|---|---|
| 1 | Ant-related settings |
| 2 | Credential bindings |
| 3 | Environment preparation |
| 4 | Build timeout |
| 5 | Workspace cleanup |

---

## 7. Build Steps

- Build Steps decide **what** Jenkins runs.
- Click **Add build step**.

| # | Common option |
|---|---|
| 1 | Execute shell |
| 2 | Execute Windows batch command |
| 3 | Invoke top-level Maven targets |
| 4 | Invoke Ant |
| 5 | Plugin-provided build steps |

### 7.1 Execute Shell

- It runs Linux shell commands.

```bash
echo "Welcome to Jenkins"

echo "Checking Java version"
java -version

echo "Checking Maven version"
mvn -version

echo "Build completed"
```

**Sample output:**

```text
Welcome to Jenkins
Checking Java version
openjdk version "21.0.x" ...
Checking Maven version
Apache Maven 3.9.x ...
Build completed
```

- Java and Maven versions depend on what is installed on the agent.
- Use it for Linux commands, scripts, Docker commands, and deployment scripts.

### 7.2 Execute Windows Batch Command

- It runs Windows CMD commands.

```bat
echo Welcome to Jenkins

java -version

mvn -version
```

**Sample output:**

```text
Welcome to Jenkins
java version "21.0.x" ...
Apache Maven 3.9.x ...
```

- Use it when the job runs on a Windows agent.

### 7.3 Invoke Top-level Maven Targets

- It is available when the Maven integration plugin is installed.
- It runs Maven goals.

```text
Goals: clean package
```

| Goal | Meaning |
|---|---|
| `clean` | Removes previous build output |
| `package` | Compiles, tests, and packages the application by the Maven lifecycle |

| # | Other common goals |
|---|---|
| 1 | `clean` |
| 2 | `compile` |
| 3 | `test` |
| 4 | `package` |
| 5 | `install` |
| 6 | `clean package` |
| 7 | `clean install` |

```text
GitHub -> Jenkins -> Maven -> Compile Java code -> Run unit tests -> Create JAR file
```

### 7.4 Multiple Build Steps

- You can add many build steps in one job.

```text
BUILD STEP 1 - EXECUTE SHELL
echo "Starting Java build"

BUILD STEP 2 - MAVEN
clean package

BUILD STEP 3 - EXECUTE SHELL
echo "Build completed"
ls -l target/
```

**Sample output:**

```text
Starting Java build
[INFO] BUILD SUCCESS
Build completed
total 8
-rw-r--r-- 1 jenkins jenkins 4521 Nov 25 15:30 myapp-1.0.jar
```

- File size, owner, and date depend on your project and server.
- Jenkins runs the steps in order.
- If a step fails, the job normally becomes FAILED.
- Later steps do not run unless you handle the failure explicitly.

---

## 8. Post-build Actions

- Post-build Actions decide what Jenkins does **after** the build steps.
- The options depend on installed plugins.

### 8.1 Archive the Artifacts

- It stores generated files inside Jenkins.

```text
Files to archive: target/*.jar
```

- Maven generates `target/myapp-1.0.jar`.
- Jenkins archives the JAR and shows it on the build page.

| # | Why archive |
|---|---|
| 1 | Download build output |
| 2 | Keep generated packages |
| 3 | Link artifacts to a build |
| 4 | Support testing and deployment |

### 8.2 Publish JUnit Test Result Report

- It publishes JUnit-compatible test results.

```text
Test report XML files: **/target/surefire-reports/*.xml
```

```text
Total Tests: 100
Passed:       95
Failed:        3
Skipped:       2
```

- The numbers above are an example.
- Jenkins shows the results on the job page.
- The test run must create JUnit XML reports.

### 8.3 Publish HTML Reports

- It comes from the HTML Publisher plugin.

```text
HTML directory: target/site/
Index page:     index.html
Report title:   Application Test Report
```

| # | Useful for |
|---|---|
| 1 | Test reports |
| 2 | Code coverage reports |
| 3 | HTML application reports |

### 8.4 Email Notification

- It sends emails about build results.

**Real-world example:** a production build fails and Jenkins emails the DevOps team.

| # | Email plugin can set |
|---|---|
| 1 | Recipient addresses |
| 2 | Success notifications |
| 3 | Failure notifications |
| 4 | Build details |

### 8.5 Build Other Projects

- It triggers another job after the current job finishes.

```text
Job 1: Build-Java-App
          |
          v
Job 2: Deploy-Java-App
```

- Example: after a successful build, start the deployment job automatically.

### 8.6 Other Post-build Actions

| # | Example |
|---|---|
| 1 | Docker image publishing |
| 2 | Test reporting |
| 3 | Static code analysis |
| 4 | Notifications |
| 5 | Artifact repository publishing |
| 6 | Deployment integrations |

- A post-build action does not run after every failure automatically.
- It runs based on its configured conditions.

---

## 9. Save and Apply

| Button | What it does |
|---|---|
| Save | Saves the job and returns to the job page |
| Apply | Saves the job and keeps the configuration page open |

- After you finish configuring, click **Save**.

---

## 10. Build Now

1. Open the Jenkins Dashboard.
2. Click `first-freestyle-job`.
3. Click **Build Now**.
4. Open **Build History**.
5. Click the latest build number.
6. Click **Console Output**.

- Console Output shows the commands Jenkins ran and their output.

**Sample output:**

```text
Started by user admin
Running as SYSTEM
Building in workspace /var/lib/jenkins/workspace/first-freestyle-job
Welcome to Jenkins
Checking Java version
openjdk version "21.0.x" ...
Checking Maven version
Apache Maven 3.9.x ...
Build completed
Finished: SUCCESS
```

- Java and Maven versions depend on your server.

| Build status | Meaning |
|---|---|
| SUCCESS | Build completed successfully |
| FAILURE | Build failed |
| UNSTABLE | Build finished but reported issues, usually test failures |
| ABORTED | Build was stopped or interrupted |

---

## 11. Practical 1: Hello Jenkins Job

**Job name:** `hello-jenkins`

| Section | Setting |
|---|---|
| General | Description = `My first Jenkins job` |
| Source Code Management | None |
| Build Triggers | None |
| Build Environment | No options needed |
| Build Steps | Execute shell |

**Execute shell commands:**

```bash
echo "================================"
echo "Welcome to Jenkins"
echo "My first freestyle job"
echo "================================"

echo "Current user:"
whoami

echo "Current directory:"
pwd

echo "Current date:"
date

echo "Java version:"
java -version

echo "Job completed successfully"
```

**Sample output:**

```text
Started by user admin
Running as SYSTEM
Building in workspace /var/lib/jenkins/workspace/hello-jenkins
+ echo ================================
================================
+ echo 'Welcome to Jenkins'
Welcome to Jenkins
+ echo 'My first freestyle job'
My first freestyle job
+ echo ================================
================================
+ echo 'Current user:'
Current user:
+ whoami
jenkins
+ echo 'Current directory:'
Current directory:
+ pwd
/var/lib/jenkins/workspace/hello-jenkins
+ echo 'Current date:'
Current date:
+ date
Tue Nov 25 10:45:12 UTC 2026
+ echo 'Java version:'
Java version:
+ java -version
openjdk version "21.0.x" ...
+ echo 'Job completed successfully'
Job completed successfully
Finished: SUCCESS
```

- The date, time, and Java version depend on your server.

**Flow:** Save -> Build Now -> Console Output.

- If all commands run, the status is SUCCESS.

---

## 12. Practical 2: Java Maven Build Job

**Job name:** `java-maven-build`

| Section | Setting |
|---|---|
| General | Description = `Java Maven Application Build` |
| Source Code Management | Git |
| Repository URL | `https://github.com/USERNAME/REPOSITORY.git` |
| Credentials | Select the right Git credentials if required |
| Branch | `*/main` |
| Build Triggers | Configure a GitHub webhook or Poll SCM |
| Build Environment | Enable timestamps if required |
| Build Steps | Invoke top-level Maven targets |
| Root POM | `pom.xml` |
| Goals | `clean package` |
| Post-build: Archive Artifacts | `target/*.jar` |
| Post-build: Publish JUnit Test Result Report | `**/target/surefire-reports/*.xml` |

**Sample output (end of Console Output):**

```text
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[INFO] Building jar: /var/lib/jenkins/workspace/java-maven-build/target/myapp-1.0.jar
[INFO] BUILD SUCCESS
Archiving artifacts
Recording test results
Finished: SUCCESS
```

- Test counts, JAR name, and paths depend on your project.
- The repository must have a valid Maven project with a `pom.xml`.
- The agent must have Java, Maven, and Git available.

---

## 13. Complete Freestyle Job Execution Flow

```text
Developer pushes code to GitHub
             |
             v
        GitHub Webhook
             |
             v
       Jenkins Job Starts
             |
             v
       Source Code Checkout
             |
             v
       Build Environment
             |
             v
       Maven clean package
             |
             v
       Compile Java Code
             |
             v
       Execute Unit Tests
             |
             v
       Generate JAR File
             |
             v
       Archive Artifacts
             |
             v
       Publish Test Reports
             |
             v
       Build SUCCESS
```

---

## 14. Common Errors and Troubleshooting

| # | Error | Solution |
|---|---|---|
| 1 | Git repository not found | Check the repository URL and access |
| 2 | Authentication failed | Check the Jenkins Git credentials |
| 3 | Git command not found | Install Git on the machine that runs the job |
| 4 | Maven command not found | Configure Maven, or install it on the agent |
| 5 | Java version mismatch | Check the Java install and `JAVA_HOME` |
| 6 | Permission denied | Check workspace and file permissions |
| 7 | No matching agent | Check agent labels and agent status |
| 8 | JAR file not archived | Check the artifact path |
| 9 | JUnit reports not available | Check test report creation and the XML file pattern |
| 10 | Build waits in queue | Check executor availability and agent status |

---

## 15. Freestyle vs Pipeline

| Point | Freestyle | Pipeline |
|---|---|---|
| Set up | Mainly through the Jenkins UI | Written in a Jenkinsfile |
| Build steps | Added by hand | Defined as code |
| Best for | Simple automation | Complex CI/CD |
| Style | Traditional Jenkins job | Configuration as code with stages |

```text
FREESTYLE:  Select Execute Shell -> Enter Maven commands
PIPELINE:   Write Jenkinsfile -> Define stages -> Execute pipeline
```

---

## 16. Easy memory trick

| Section | Remember as |
|---|---|
| General | Job details |
| Source Code Management | Where to get code |
| Build Triggers | When to start |
| Build Environment | Prepare the environment |
| Build Steps | What to execute |
| Post-build Actions | What to do after the build |

**Final flow:** Create job -> Configure -> Save -> Build Now -> Console Output -> Verify SUCCESS.

- **Triggers = the alarm clock. Steps = the work list.** The alarm decides when you wake up; the list decides what you do.
- **Poll SCM = you keep asking "any new code?".** **Webhook = GitHub rings your doorbell.**

---

## 17. Quick Recap Table

| Item | Purpose | Example |
|---|---|---|
| General | Job details and limits | Discard Old Builds, parameters |
| SCM | Where the code is | `*/main` on GitHub |
| Build Triggers | When to start | Poll SCM `H/5 * * * *` |
| Build Environment | Prepare the build | Timestamps, delete workspace |
| Build Steps | What to run | `clean package` |
| Post-build Actions | After the build | Archive `target/*.jar` |
| Save / Apply | Keep the settings | Save returns to job page |
| Build Now | Run the job | Dashboard -> job -> Build Now |
| Console Output | See what happened | `Finished: SUCCESS` |
| Build status | Result of a build | SUCCESS, FAILURE, UNSTABLE, ABORTED |
