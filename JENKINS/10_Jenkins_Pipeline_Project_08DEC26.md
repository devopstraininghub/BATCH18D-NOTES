# Jenkins Pipeline Project

**Topic:** Pipeline basics, the Jenkinsfile, and the first pipeline script to check out, build, and deploy a Java web application

Friends, in the last few classes we built the CI/CD mini project with a Freestyle job. There we filled in every setting by clicking in the UI. Today we do the same work with a Jenkins pipeline, where the whole process is written as code.

---

## 1. What Is a Pipeline in Jenkins?

- A pipeline is your CI/CD process written as code.
- It automates build, test, and deploy.
- A pipeline script uses a Groovy-based DSL (Domain Specific Language).
- It automates software delivery from source code management to deployment.
- The code is written in a file called `Jenkinsfile`.
- Freestyle uses manual steps in the UI. Pipeline uses code.

---

## 2. Why Is a Pipeline Required?

**Problems with Freestyle jobs:**

| # | Problem |
|---|---|
| 1 | Manual configuration |
| 2 | Hard to track changes |
| 3 | Not reusable |
| 4 | Difficult for complex workflows |
| 5 | Based on the UI |

**What a pipeline solves:**

| # | Benefit |
|---|---|
| 1 | Code-based configuration (Pipeline as Code) |
| 2 | Version control with Git |
| 3 | Easy automation |
| 4 | Supports complex workflows |
| 5 | Reusable |
| 6 | Supports parallel execution |
| 7 | Better visibility |
| 8 | Supports CI/CD fully |
| 9 | Every change to the process has a history |
| 10 | The team can review changes |
| 11 | You can see which stage failed |

| Point | Freestyle job | Pipeline |
|---|---|---|
| Setup | Clicks in the UI | Code |
| Stored in Git | No | Yes, as a `Jenkinsfile` |
| Stages | No built-in stages | Clear stages |
| Reuse | Hard | Easy |

---

## 3. What Is a Jenkinsfile?

- A `Jenkinsfile` is a file that contains the pipeline code.
- It is stored in the project repository (GitHub).

**Example:**

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Build started"
            }
        }
    }
}
```

**Sample output:**

```text
[Pipeline] stage
[Pipeline] { (Build)
Build started
Finished: SUCCESS
```

- Output lines can differ slightly between Jenkins versions.

---

## 4. Typical Pipeline Stages

| # | Stage | Purpose |
|---|---|---|
| 1 | Checkout | Get the code from Git |
| 2 | Build | Compile the code |
| 3 | Test | Run the tests |
| 4 | Package | Create the WAR or JAR |
| 5 | Deploy | Send the package to the server |

---

## 5. Types of Pipelines

| Type | Style |
|---|---|
| Declarative | Simple and structured |
| Scripted | Full programming control |

### 5.1 Declarative Pipeline

- It has a simple and structured syntax.
- It uses predefined blocks: `pipeline { }`, `stages { }`, `steps { }`.

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building app"
            }
        }

        stage('Test') {
            steps {
                echo "Testing app"
            }
        }
    }
}
```

**Sample output:**

```text
[Pipeline] { (Build)
Building app
[Pipeline] { (Test)
Testing app
Finished: SUCCESS
```

### 5.2 Scripted Pipeline

- It starts with a `node` block.
- You write each `stage` inside it.

```groovy
node {
    stage('Build') {
        echo "Building app"
    }

    stage('Test') {
        echo "Testing app"
    }
}
```

**Sample output:**

```text
[Pipeline] { (Build)
Building app
[Pipeline] { (Test)
Testing app
Finished: SUCCESS
```

**Features of scripted pipeline:**

- Full programming control
- Complex logic is possible
- Harder to understand

| Point | Declarative | Scripted |
|---|---|---|
| Starts with | `pipeline { }` | `node { }` |
| Syntax | Structured, predefined blocks | Free-form Groovy |
| Ease | Easier to read | Harder to understand |
| Control | Limited to the blocks | Full |

---

## 6. Real DevOps Use Case

```text
Developer pushes code to GitHub
            |
            v
Jenkins triggers the pipeline
            |
            v
Build using Maven
            |
            v
Run tests
            |
            v
Build Docker image
```

- In class we practiced the checkout, Maven build, and Tomcat deploy stages (next sections).

---

## 7. Parts of a Pipeline Script

| Keyword | Meaning |
|---|---|
| `pipeline` | The outer block of the whole script |
| `agent any` | Run on any available node |
| `stages` | The list of all stages |
| `stage` | One part of the work, such as build or deploy |
| `steps` | The actions inside a stage |
| `echo` | Prints a message |
| `git` | Clones a repository |
| `sh` | Runs a shell command |
| `deploy` | Deploys a WAR file (Deploy to Container plugin) |

---

## 8. Prerequisites

| # | Requirement |
|---|---|
| 1 | Jenkins is running |
| 2 | Git and Maven are installed on the Jenkins server |
| 3 | Tomcat is running on port 8090 |
| 4 | Deploy to Container plugin is installed |
| 5 | A Jenkins credential with ID `tomcat` holds the Tomcat Manager login |

---

## 9. First Pipeline Script (mindcircuit18d Project)

```groovy
pipeline {
    agent any

    stages {
        stage('git checkout') {
            steps {
                echo 'Cloning the git project repo'
                git branch: 'main',
                    url: 'https://github.com/devopstraininghub/mindcircuit18d.git'
            }
        }

        stage('Build Artifact') {
            steps {
                echo 'Building the artifact using maven'
                sh 'mvn clean install'
            }
        }

        stage('deploy') {
            steps {
                echo 'Deploying to tomcat'
                deploy adapters: [tomcat9(alternativeDeploymentContext: '',
                        credentialsId: 'tomcat',
                        path: '',
                        url: 'http://<TOMCAT_SERVER_IP>:8090/')],
                    contextPath: 'b18app',
                    onFailure: false,
                    war: '**/*.war'
            }
        }
    }
}
```

- Replace `<TOMCAT_SERVER_IP>` with the address of your Tomcat server.

| Stage | What it does |
|---|---|
| `git checkout` | Clones the `main` branch of the project |
| `Build Artifact` | Runs `mvn clean install` and creates the WAR |
| `deploy` | Deploys the WAR to Tomcat |

| Deploy setting | Meaning |
|---|---|
| `credentialsId: 'tomcat'` | The Jenkins credential used to log in to Tomcat |
| `url` | The Tomcat server address |
| `contextPath: 'b18app'` | The URL path of the application |
| `onFailure: false` | Do not deploy when the build has failed |
| `war: '**/*.war'` | Pick the WAR file from any folder in the workspace |

---

## 10. Create and Run the Pipeline Job

1. Open the Jenkins Dashboard.
2. Click **New Item**.
3. Enter a job name.
4. Select **Pipeline**.
5. Click **OK**.
6. In the **Pipeline** section, choose **Pipeline script**.
7. Paste the script.
8. Click **Save**.
9. Click **Build Now**.

**Sample output (shortened):**

```text
[Pipeline] stage
[Pipeline] { (git checkout)
Cloning the git project repo
[Pipeline] stage
[Pipeline] { (Build Artifact)
Building the artifact using maven
+ mvn clean install
[INFO] BUILD SUCCESS
[Pipeline] stage
[Pipeline] { (deploy)
Deploying to tomcat
Finished: SUCCESS
```

- Paths, versions, and timings depend on your server and project.

**Check the application in a browser:**

```text
http://<TOMCAT_SERVER_IP>:8090/b18app
```

---

## 11. Keep the Script as a `Jenkinsfile`

- Save the script in a file named `Jenkinsfile`.
- Keep it in the root of the project repository.
- Configure the pipeline job to read it from Git.
- This automates the build and deployment.

| Field | Value |
|---|---|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | Your project repository |
| Branch | `*/main` |
| Script Path | `Jenkinsfile` |

```bash
git add Jenkinsfile
git commit -m "Add Jenkinsfile"
git push
```

**Sample output:**

```text
[main abc1234] Add Jenkinsfile
 1 file changed
 create mode 100644 Jenkinsfile
```

- Commit IDs are different for every commit.
- The job then builds and deploys using the script from the repository.

---

## 12. See the Stages: Pipeline Stage View

- The **Pipeline: Stage View** plugin shows each stage as a box.
- It shows which stage passed or failed.
- It shows how long each stage took.

1. Open **Manage Jenkins**.
2. Click **Plugins**.
3. Search for `Pipeline: Stage View`.
4. Install it.
5. Open the pipeline job page.

```text
 git checkout | Build Artifact | deploy
     3s       |       45s      |   8s
```

- The times above are only an example.

---

## 13. See the Stages: Blue Ocean

- **Blue Ocean** is a plugin that gives Jenkins a modern, visual screen for pipelines.
- It shows the pipeline as connected stages.
- It marks each stage as passed or failed.
- It shows the log of a stage when you click on it.

1. Open **Manage Jenkins**.
2. Click **Plugins**.
3. Select **Available plugins**.
4. Search for `Blue Ocean`.
5. Install it.
6. Click **Open Blue Ocean** in the left menu.
7. Open your pipeline and select a run.

```text
http://<JENKINS_SERVER_IP>:8080/blue
```

**Sample view:**

```text
(Start) --- git checkout --- Build Artifact --- deploy --- (End)
                 ✔                 ✔              ✔
```

- Replace `<JENKINS_SERVER_IP>` with the address of your Jenkins server.

| Plugin | What you get |
|---|---|
| Pipeline: Stage View | Stage boxes and times on the job page |
| Blue Ocean | A separate visual screen with a stage graph and stage logs |

---

## 14. Easy memory trick

- **Pipeline = a factory line.** The code moves from one station (stage) to the next.
- **`pipeline` > `stages` > `stage` > `steps`:** big box to small box.
- **Checkout, Build, Deploy:** get it, make it, ship it.
- **`Jenkinsfile` = the recipe kept inside the project.**
- **Declarative = a form with fixed boxes. Scripted = a blank page.**

---

## 15. Quick Recap Table

| Item | Key point |
|---|---|
| Pipeline | CI/CD process as code |
| Language | Groovy-based DSL |
| Why needed | Freestyle is manual, hard to track, and not reusable |
| Jenkinsfile | The file with pipeline code, kept in the repository |
| Typical stages | Checkout, Build, Test, Package, Deploy |
| Types | Declarative (`pipeline { }`) and Scripted (`node { }`) |
| Practiced stages | git checkout, Build Artifact, deploy |
| Build command | `mvn clean install` |
| Deploy | Deploy to Container plugin, Tomcat 9 |
| Context path | `b18app` |
| View | Pipeline: Stage View plugin, Blue Ocean |
