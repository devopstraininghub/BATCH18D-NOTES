# Jenkins Pipeline Project

**Topic:** Writing the first pipeline script to check out, build, and deploy a Java web application

Friends, in the last few classes we built the CI/CD mini project with a Freestyle job. There we filled in every setting by clicking in the UI. Today we do the same work with a Jenkins pipeline, where the whole process is written as code.

---

## 1. What Is a Pipeline in Jenkins?

- A pipeline is your build, test, and deployment process written as code.
- A pipeline script uses a Groovy-based DSL (Domain Specific Language).
- It automates software delivery from source code management to deployment.

---

## 2. Benefits of a Pipeline Script

| # | Benefit |
|---|---|
| 1 | The process is saved as code |
| 2 | It can be stored in Git with the project |
| 3 | Every change to the process has a history |
| 4 | The team can review changes |
| 5 | The work is split into clear stages |
| 6 | You can see which stage failed |
| 7 | The same script can be reused for other projects |

| Point | Freestyle job | Pipeline |
|---|---|---|
| Setup | Clicks in the UI | Code |
| Stored in Git | No | Yes, as a `Jenkinsfile` |
| Stages | No built-in stages | Clear stages |

---

## 3. Parts of a Pipeline Script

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

## 4. Prerequisites

| # | Requirement |
|---|---|
| 1 | Jenkins is running |
| 2 | Git and Maven are installed on the Jenkins server |
| 3 | Tomcat is running on port 8090 |
| 4 | Deploy to Container plugin is installed |
| 5 | A Jenkins credential with ID `tomcat` holds the Tomcat Manager login |

---

## 5. First Pipeline Script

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

## 6. Create and Run the Pipeline Job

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

## 7. Keep the Script as a `Jenkinsfile`

- Save the script in a file named `Jenkinsfile`.
- Keep it in the root of the project repository.
- Configure the pipeline job to read it from Git.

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

## 8. See the Stages: Pipeline Stage View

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

## 9. See the Stages: Blue Ocean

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

## 10. Easy memory trick

- **Pipeline = a factory line.** The code moves from one station (stage) to the next.
- **`pipeline` > `stages` > `stage` > `steps`:** big box to small box.
- **Checkout, Build, Deploy:** get it, make it, ship it.
- **`Jenkinsfile` = the recipe kept inside the project.**

---

## 11. Quick Recap Table

| Item | Key point |
|---|---|
| Pipeline | CI/CD process as code |
| Language | Groovy-based DSL |
| Stages | git checkout, Build Artifact, deploy |
| Build command | `mvn clean install` |
| Deploy | Deploy to Container plugin, Tomcat 9 |
| Context path | `b18app` |
| File | `Jenkinsfile` in the repository root |
| View | Pipeline: Stage View plugin, Blue Ocean |
