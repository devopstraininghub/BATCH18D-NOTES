# Jenkins and CI/CD Interview Questions and Answers

**Topic:** The complete set of Jenkins and CI/CD interview questions we prepared in class, with answers, code, and sample outputs

Friends, in the last class we learned the distributed architecture and how to restart Jenkins. Today we prepare for interviews. This file has all the questions in one place, grouped by topic in five parts. The questions are numbered from 1 to 65 in the order of this file.

---

## Part 1: Pipeline Basics and Syntax

### Q1. What Are the Different Types of Pipelines in Jenkins?

- There are two main types: Declarative Pipeline and Scripted Pipeline.

---

### Q2. What Is the Difference Between Declarative and Scripted Pipeline?

- Declarative Pipeline is user-friendly and structured.
- Scripted Pipeline gives more flexibility and control over the pipeline logic.

| Point | Declarative | Scripted |
|---|---|---|
| Starts with | `pipeline { }` | `node { }` |
| Style | Structured, predefined blocks | Free-form Groovy |
| Ease | Easier to read and write | Harder to understand |
| Control | Limited to the blocks | Full programming control |

**Declarative Pipeline:**

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'build steps'
            }
        }
        stage('Test') {
            steps {
                echo 'test steps'
            }
        }
        stage('Deploy') {
            steps {
                echo 'deploy steps'
            }
        }
    }
}
```

**Scripted Pipeline:**

```groovy
node {
    stage('Build') {
        echo 'build steps'
    }
    stage('Test') {
        echo 'test steps'
    }
    stage('Deploy') {
        echo 'deploy steps'
    }
}
```

**Sample output (both):**

```text
build steps
test steps
deploy steps
Finished: SUCCESS
```

---

### Q3. What Is a Jenkinsfile?

- A Jenkinsfile is a text file that holds the definition of a Jenkins pipeline.
- It implements "pipeline as code".
- It defines the build process in a Groovy script.
- It can be checked into source control.

---

### Q4. What Is Pipeline as Code?

- It is the practice of defining and managing Jenkins pipelines using code.
- The code is typically kept in a Jenkinsfile.

---

### Q5. What Is the Difference Between Freestyle and Pipeline Jobs?

- Freestyle jobs are the traditional type. You define steps and post-build actions in the UI.
- Pipeline jobs are defined in code (Jenkinsfile). They give more flexibility and control.

| Aspect | Freestyle job | Pipeline job |
|---|---|---|
| Definition | Graphical user interface | Code (Jenkinsfile) |
| Flexibility | Limited flexibility in build steps | More flexible, allows complex build processes |
| Version control | Not easily versioned | Easily versioned, stored in source control |
| Parallel execution | Not natively supported, needs plugins | Natively supports parallel stages |
| Error handling | Limited | Better error handling and recovery |
| Reusability | Limited reuse of build steps | Reusable code and shared libraries |
| Visualization | Basic | A visual view of stages and their status |
| Peer review | Not easily peer-reviewed | Easily peer-reviewed as code |

---

### Q6. What Is a Multibranch Pipeline?

- A Multibranch Pipeline discovers and manages the branches of a repository automatically.
- It creates a separate pipeline for each branch.
- It triggers builds for each branch when changes are detected.
- It is useful for feature branches, release branches, and pull requests.
- Different branches can use different Jenkinsfiles, for a customized build per branch.

**How to create it:**

1. Click **New Item**.
2. Select **Multibranch Pipeline**.
3. Under **Branch Sources**, add the Git repository.
4. Keep the script path as `Jenkinsfile`.
5. Click **Save**.

**Sample output (Scan Repository Log):**

```text
Checking branch main
      'Jenkinsfile' found
Met criteria
Checking branch feature-login
      'Jenkinsfile' found
Met criteria
Finished: SUCCESS
```

- Branch names depend on your repository.

---

### Q7. What Is Blue Ocean in Jenkins?

- Blue Ocean is a modern user interface for Jenkins.
- It gives a more intuitive and visual way to view and manage pipelines.
- It has a visual pipeline editor.
- It shows the pipeline stages and their status in a clearer way.

---

### Q8. How Do You Force Jenkins to Run a Job on a Specific Node?

- Use the `label` parameter in the `agent` directive.
- Example: to run on a node labeled `linux`:

```groovy
pipeline {
    agent { label 'linux' }
    stages {
        stage('Build') {
            steps {
                echo "Running on ${env.NODE_NAME}"
            }
        }
    }
}
```

**Sample output:**

```text
Running on agent1
Finished: SUCCESS
```

- The node name depends on your setup.

---

### Q9. How Do You Run Specific Stages in a Pipeline?

- Use the `when` directive to run a stage only on a condition.
- Example: run `Test` only when the branch is `main`.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'build steps'
            }
        }
        stage('Test') {
            when {
                branch 'main'
            }
            steps {
                echo 'test steps'
            }
        }
    }
}
```

**Sample output (branch `main`):**

```text
build steps
test steps
```

**Sample output (any other branch):**

```text
build steps
Stage "Test" skipped due to when conditional
```

- `branch` works in a Multibranch Pipeline, where Jenkins knows the branch name.

---

### Q10. How Do You Run Different Stages Based on Environment (dev, qa, prod)?

- Use a `choice` parameter together with the `when` directive.

```groovy
pipeline {
    agent any
    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'qa', 'prod'], description: 'Select the environment to deploy to')
    }
    stages {
        stage('Deploy to Dev') {
            when {
                expression { return params.ENVIRONMENT == 'dev' }
            }
            steps {
                echo 'deploying to dev'
            }
        }
        stage('Deploy to QA') {
            when {
                expression { return params.ENVIRONMENT == 'qa' }
            }
            steps {
                echo 'deploying to qa'
            }
        }
        stage('Deploy to Prod') {
            when {
                expression { return params.ENVIRONMENT == 'prod' }
            }
            steps {
                echo 'deploying to prod'
            }
        }
    }
}
```

**Sample output (ENVIRONMENT = qa):**

```text
Stage "Deploy to Dev" skipped due to when conditional
deploying to qa
Stage "Deploy to Prod" skipped due to when conditional
```

- On the first run, Jenkins creates the parameter. Use **Build with Parameters** after that.

---

### Q11. How Do You Pass Parameters to a Jenkins Job?

**In a Freestyle job:**

1. Open the job and click **Configure**.
2. Tick **This project is parameterized**.
3. Add a parameter, for example a string parameter named `ENVIRONMENT`.
4. When you trigger the job, give a value for it.
5. The job uses the value in its build steps.

**Parameter types:**

| Type | Use |
|---|---|
| String | Free text, such as a branch name |
| Boolean | True or false |
| Choice | Pick one from a list |
| File | Upload a file |

**In a pipeline:**

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'ENVIRONMENT', defaultValue: 'dev', description: 'Environment to deploy to')
    }
    stages {
        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT} environment"
            }
        }
    }
}
```

**Sample output:**

```text
Deploying to dev environment
```

---

### Q12. How Do You Run Stages in Parallel in Jenkins?

- Use the `parallel` directive.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'build steps'
            }
        }
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        echo 'unit test steps'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        echo 'integration test steps'
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                echo 'deploy steps'
            }
        }
    }
}
```

**Sample output:**

```text
build steps
unit test steps
integration test steps
deploy steps
Finished: SUCCESS
```

- The two test stages run at the same time. Their log lines can appear in any order.

---

### Q13. How Do You Deploy to Multiple Servers Using Jenkins?

- Use the `parallel` directive to run the deployment steps for each server at the same time.

```groovy
pipeline {
    agent any
    stages {
        stage('Deploy to Multiple Servers') {
            parallel {
                stage('Deploy to Server 1') {
                    steps {
                        echo 'deploying to server 1'
                    }
                }
                stage('Deploy to Server 2') {
                    steps {
                        echo 'deploying to server 2'
                    }
                }
                stage('Deploy to Server 3') {
                    steps {
                        echo 'deploying to server 3'
                    }
                }
            }
        }
    }
}
```

**Sample output:**

```text
deploying to server 1
deploying to server 2
deploying to server 3
Finished: SUCCESS
```

- Replace each `echo` with the real deploy step, such as the `deploy` step for Tomcat.

---

## Part 2: Pipeline Control and Reuse

### Q14. How Do You Run a Stage Even If the Previous Stage Fails?

**Method 1: the `post` directive with `always`**

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'build steps'
            }
        }
        stage('Test') {
            steps {
                echo 'test steps'
            }
        }
    }
    post {
        always {
            echo "This will run regardless of the previous stage's outcome."
        }
    }
}
```

**Sample output:**

```text
build steps
test steps
This will run regardless of the previous stage's outcome.
Finished: SUCCESS
```

**Method 2: `try` and `catch` in a scripted pipeline**

```groovy
node {
    stage('Build') {
        try {
            echo 'build steps'
        } catch (Exception e) {
            echo "Build failed: ${e.message}"
        }
    }
    stage('Test') {
        try {
            echo 'test steps'
        } catch (Exception e) {
            echo "Test failed: ${e.message}"
        }
    }
    stage('Post Actions') {
        echo "This will run regardless of the previous stages' outcomes."
    }
}
```

**Sample output:**

```text
build steps
test steps
This will run regardless of the previous stages' outcomes.
```

- `post` runs after all the stages. It is not a stage in the middle.
- `try` and `catch` keep the pipeline going to the next stage.

---

### Q15. How Do You Ensure Steps Run Even If the Build Fails?

- Use the `post` directive with the `always` condition.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'exit 1'
            }
        }
    }
    post {
        always {
            echo "This will run regardless of the build's outcome."
        }
    }
}
```

**Sample output:**

```text
+ exit 1
ERROR: script returned exit code 1
This will run regardless of the build's outcome.
Finished: FAILURE
```

**Other `post` conditions:**

| Condition | Runs when |
|---|---|
| `always` | Every time |
| `success` | The build succeeded |
| `failure` | The build failed |
| `unstable` | The build is unstable |
| `changed` | The result differs from the last build |

---

### Q16. How Do You Create a Stage Dependency Inside a Pipeline?

- By default, stages run in order. If a stage fails, the next stages are skipped.
- Use the `when` directive to set an extra condition for a stage.
- Example: run `Test` only if everything before it has succeeded.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'build steps'
            }
        }
        stage('Test') {
            when {
                expression { return currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                echo 'test steps'
            }
        }
    }
}
```

**Sample output:**

```text
build steps
test steps
Finished: SUCCESS
```

- `currentBuild.currentResult` shows the result so far, while the build is running.

---

### Q17. What Is `stash` and `unstash` in Jenkins?

- `stash` and `unstash` store and retrieve files between stages.
- `stash` saves files or directories in one stage.
- `unstash` brings those files back in a later stage.
- They are useful when stages run on different agents.
- They are useful to preserve files for later in the pipeline.
- Example: stash the build artifact, then unstash it in the deploy stage.

```groovy
pipeline {
    agent none
    stages {
        stage('Build') {
            agent { label 'maven' }
            steps {
                sh 'mvn clean package'
                stash name: 'app-war', includes: 'target/*.war'
            }
        }
        stage('Deploy') {
            agent { label 'deploy' }
            steps {
                unstash 'app-war'
                sh 'ls target/'
            }
        }
    }
}
```

**Sample output:**

```text
Running on agent1
[INFO] BUILD SUCCESS
Stashed 1 file(s)
Running on agent2
Unstashing app-war
devops-24.2.0.war
```

- Agent names and file names depend on your setup.

---

### Q18. What Is `archiveArtifacts` in Jenkins?

- `archiveArtifacts` is a build step that saves files made during the build.
- It keeps compiled binaries, test reports, and other output after the build ends.
- You can download the archived files from the Jenkins UI.
- Later stages can use them for deployment or more processing.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
    post {
        success {
            archiveArtifacts artifacts: '**/target/*.war', fingerprint: true
        }
    }
}
```

**Sample output:**

```text
Archiving artifacts
Finished: SUCCESS
```

- The WAR file now appears on the build page under **Build Artifacts**.

| Point | `stash` | `archiveArtifacts` |
|---|---|---|
| Purpose | Share files between stages of one run | Keep files after the run |
| Stored | Temporarily | With the build record |
| Download from UI | No | Yes |

---

### Q19. What Is `retry` in a Jenkins Pipeline?

- `retry` runs a stage or block again when it fails.
- It helps with temporary errors and flaky tests.
- You set how many times to try.
- Example: retry the tests up to 3 times.

```groovy
pipeline {
    agent any
    stages {
        stage('Test') {
            steps {
                retry(3) {
                    echo 'test steps that might fail intermittently'
                }
            }
        }
    }
}
```

**Sample output (when the first attempt fails):**

```text
Retrying
test steps that might fail intermittently
Finished: SUCCESS
```

- `retry(3)` means three attempts in total.

---

### Q20. What Is `timeout` in a Jenkins Pipeline?

- `timeout` sets a time limit for a stage or a block.
- If it takes longer, Jenkins aborts it and marks it as a failure.
- It stops builds from hanging for ever, for example due to loops, long processes, or services that do not answer.
- Example: a 30-minute limit.

```groovy
pipeline {
    agent any
    stages {
        stage('Long Running Task') {
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    echo 'long-running task steps'
                }
            }
        }
    }
}
```

**Sample output (when the limit is crossed):**

```text
Timeout set to expire in 30 min
Cancelling nested steps due to timeout
Finished: ABORTED
```

---

### Q21. Jenkins Pipeline Failed Due to Timeout. What Will You Do?

- Use `retry` and `timeout` together.
- The block is retried when it fails because of a timeout.

```groovy
pipeline {
    agent any
    stages {
        stage('Long Running Task') {
            steps {
                retry(3) {
                    timeout(time: 30, unit: 'MINUTES') {
                        echo 'long-running task steps'
                    }
                }
            }
        }
    }
}
```

- Each attempt gets its own 30-minute limit.
- Also find out why the task is slow, for example a slow network or a stuck service.

---

### Q22. How Do You Implement Approval Before Production Deployment?

- Use the `input` step.
- It pauses the pipeline and waits for a person to approve.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'build steps'
            }
        }
        stage('Test') {
            steps {
                echo 'test steps'
            }
        }
        stage('Approval') {
            steps {
                input message: 'Do you approve the deployment to production?', ok: 'Approve'
            }
        }
        stage('Deploy to Prod') {
            steps {
                echo 'deploying to production'
            }
        }
    }
}
```

**Sample output:**

```text
build steps
test steps
Do you approve the deployment to production?
Proceed or Abort
```

- The build waits at this point.
- After someone clicks **Approve**, it prints `deploying to production`.

---

### Q23. How Do You Reuse Pipeline Code Across Multiple Projects?

- Use shared libraries.
- A shared library holds reusable code and functions.
- Keep the library in a separate repository or directory in version control.
- Import it in a pipeline and use the functions.

**Benefits:**

| # | Benefit |
|---|---|
| 1 | Code reuse |
| 2 | Less duplication |
| 3 | Easier to maintain and update common logic |

```groovy
@Library('my-shared-library') _
pipeline {
    agent any
    stages {
        stage('Example') {
            steps {
                mySharedFunction()
            }
        }
    }
}
```

**Library file `vars/mySharedFunction.groovy`:**

```groovy
def call() {
    echo 'Hello from the shared library'
}
```

**Sample output:**

```text
Hello from the shared library
Finished: SUCCESS
```

- The library name must be set in **Manage Jenkins**, then **System**, under **Global Trusted Pipeline Libraries**.

---

### Q24. How Do You Handle Multiple Repositories in a Pipeline?

- Use the `checkout` step for each repository.
- Give each repository its own URL and credentials.
- Put each one in its own folder, using `dir`.

```groovy
pipeline {
    agent any
    stages {
        stage('Checkout Repositories') {
            steps {
                dir('repo1') {
                    checkout([$class: 'GitSCM', branches: [[name: '*/main']], userRemoteConfigs: [[url: 'https://github.com/<github-user>/repo1.git']]])
                }
                dir('repo2') {
                    checkout([$class: 'GitSCM', branches: [[name: '*/main']], userRemoteConfigs: [[url: 'https://github.com/<github-user>/repo2.git']]])
                }
            }
        }
    }
}
```

**Sample output (shortened):**

```text
Cloning the remote Git repository
Checking out Revision abc1234 (refs/remotes/origin/main)
Cloning the remote Git repository
Checking out Revision def5678 (refs/remotes/origin/main)
Finished: SUCCESS
```

- Replace `<github-user>` with the real owner of the repositories.
- Revisions depend on your repositories.

---

### Q25. How Do You Trigger a Job After Another Job Completes Successfully?

**Method 1: upstream and downstream trigger**

1. Open the upstream job and click **Configure**.
2. Under **Post-build Actions**, select **Build other projects**.
3. Enter the downstream job name.
4. Choose **Trigger only if build is stable**.
5. Click **Save**.

- When the upstream job succeeds, the downstream job starts by itself.

**Method 2: the `build` step in a pipeline**

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'build steps'
            }
        }
        stage('Trigger Downstream Job') {
            steps {
                build job: 'job2-downstream', wait: false
            }
        }
    }
}
```

**Sample output:**

```text
build steps
Scheduling project: job2-downstream
Finished: SUCCESS
```

- `wait: false` means this pipeline does not wait for the downstream job to finish.

---

## Part 3: Triggers, Scheduling, and Notifications

### Q26. What Are the Different Types of Build Triggers in Jenkins?

| # | Trigger | How it works |
|---|---|---|
| 1 | SCM polling | Jenkins checks the repository on a schedule and builds when it finds changes |
| 2 | Webhooks | The version control system calls Jenkins when an event happens, such as a commit or pull request |
| 3 | Scheduled builds | Jenkins builds at fixed times, using cron-like syntax |
| 4 | Manual trigger | A user clicks **Build Now** in the Jenkins UI |
| 5 | Upstream/downstream trigger | One job starts after another job completes successfully, using **Build other projects** |
| 6 | Remote trigger | Jenkins is triggered from outside, using the Jenkins API or command-line interface |

---

### Q27. How Do You Trigger Jenkins Using a Webhook?

**In GitHub:**

1. Open the repository, then **Settings**, then **Webhooks**.
2. Click **Add webhook**.
3. Set the Payload URL to the Jenkins address with `/github-webhook/`.
4. Choose the content type `application/json`.
5. Choose the push event.

```text
http://<JENKINS_SERVER_IP>:8080/github-webhook/
```

**In Jenkins:**

1. Create a job and connect it to the repository.
2. Under **Build Triggers**, tick **GitHub hook trigger for GITScm polling**.
3. Click **Save**.

- When the event happens, GitHub sends a POST request. Jenkins starts the job.
- If Jenkins needs a login, set up the authentication on both sides.
- The full steps are in the webhook notes (`17_Jenkins_GitHub_Webhook_14DEC26.md`).

---

### Q28. How Do You Trigger a Jenkins Job Remotely?

- Use the remote trigger option of the job.
- It starts the job with a URL and a token.

**Steps:**

1. Open the job and click **Configure**.
2. Under **Build Triggers**, tick **Trigger builds remotely (e.g., from scripts)**.
3. Enter an **Authentication Token**.
4. Click **Save**.

**Trigger the job from a terminal:**

```bash
curl "http://<JENKINS_SERVER_IP>:8080/job/<JOB_NAME>/build?token=<TOKEN>"
```

**Trigger with a Jenkins user and API token:**

```bash
curl -X POST -u <USER>:<API_TOKEN> "http://<JENKINS_SERVER_IP>:8080/job/<JOB_NAME>/build"
```

**Sample output:**

```text
(no output; the job starts)
HTTP/1.1 201 Created
```

- Create the API token in your Jenkins user profile, under **Security**.
- Keep the token and the password secret. Do not put them in public files.
- For a job with parameters, use `buildWithParameters` instead of `build`.

---

### Q29. How Do You Schedule a Jenkins Job?

- Use the **Build periodically** option in the job configuration.
- You write the schedule in cron-like syntax.
- Example: every day at midnight.

```text
H 0 * * *
```

| Field | Meaning |
|---|---|
| 1st | Minute |
| 2nd | Hour |
| 3rd | Day of the month |
| 4th | Month |
| 5th | Day of the week |
| `H` | A hash value, so that Jenkins spreads the start times of many jobs |

- `H 0 * * *` runs once a day, at some minute within the midnight hour.

**Sample output (job log):**

```text
Started by timer
Finished: SUCCESS
```

---

### Q30. How Do You Run Jobs Only at Night?

- Use **Build periodically** with an hour in the night.
- Example: every night at 2 AM.

```text
H 2 * * *
```

- `H 2 * * *` runs at a minute within the 2 AM hour.
- Use `0 2 * * *` if you need exactly 2:00 AM.

---

### Q31. What Is Poll SCM in Jenkins?

- Poll SCM (Source Code Management) checks the repository for changes on a schedule.
- If it finds changes, Jenkins triggers a build.
- Example: check every 5 minutes.

```text
H/5 * * * *
```

**Sample output (Git Polling Log):**

```text
Started on Dec 18, 2026, 10:00:00 AM
Using strategy: Default
Found 1 remote heads
Done. Took 0.5 sec
Changes found
```

- Polling uses resources, even when nothing changes. A webhook is the better option.

| Point | Poll SCM | Webhook |
|---|---|---|
| Who starts it | Jenkins asks the repository | The repository tells Jenkins |
| Speed | Waits for the next check | Real time |
| Resource use | Higher | Lower |

---

### Q32. How Do You Create Dependencies Between Jenkins Jobs?

- Use the **Build other projects** option in the job configuration.
- It starts one job after another job completes successfully.
- Example: a build job, then a test job.
- Use the **Parameterized Trigger** plugin to pass parameters from one job to another.

**Steps:**

1. Open the build job and click **Configure**.
2. Under **Post-build Actions**, select **Build other projects**.
3. Enter the test job name.
4. Click **Save**.

**Sample output (build job log):**

```text
Finished: SUCCESS
Triggering a new build of test-job #1
```

---

### Q33. How Do You Stop Duplicate Builds Running at the Same Time?

**Method 1: the Throttle Concurrent Builds plugin**

- It limits the number of concurrent builds for a job, or for the whole Jenkins.
- Set it to allow one build at a time for the job.

**Method 2: the Lockable Resources plugin**

- It creates locks around resources used by the build, such as files or directories.
- Only one build can use the resource at a time.

```groovy
pipeline {
    agent any
    options {
        disableConcurrentBuilds()
    }
    stages {
        stage('Build') {
            steps {
                echo 'only one build runs at a time'
            }
        }
    }
}
```

**Sample output (second build started while the first is running):**

```text
Build #6 is waiting for build #5 to finish
```

---

### Q34. What Is Throttling in Jenkins?

- Throttling limits the number of concurrent builds or jobs.
- The limit can be on one agent, or across the whole Jenkins environment.
- It prevents resource contention.
- It keeps Jenkins stable and responsive.
- The **Throttle Concurrent Builds** plugin provides it.

---

### Q35. How Do You Configure Notifications When a Build Fails?

**In a Freestyle job:**

1. Open the job configuration page.
2. Scroll down to **Post-build Actions**.
3. Select the notification method, such as email or Slack.
4. Configure the settings.
5. Click **Save**.

- For email, select **E-mail Notification** and enter the recipients.
- For more advanced email, use the **Email Extension Plugin**.
- For Slack, use the **Slack Notification Plugin** and set the channel and message.

**In a pipeline:**

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'exit 1'
            }
        }
    }
    post {
        failure {
            mail to: '<team-email>',
                 subject: "Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Check the build here: ${env.BUILD_URL}"
        }
    }
}
```

**Sample output:**

```text
ERROR: script returned exit code 1
Sending email to: <team-email>
Finished: FAILURE
```

- Replace `<team-email>` with your team's address.
- Email needs the SMTP settings in **Manage Jenkins**, then **System**.

---

### Q36. How Do You Handle Versioning in Jenkins Builds?

- Use environment variables or parameters to hold the version number.
- Example: set a `VERSION` variable.
- Build it from a Git tag, the build number, or your own scheme.
- Use the variable in build steps, artifact names, and deployments.

```groovy
pipeline {
    agent any
    environment {
        VERSION = "1.0.${env.BUILD_NUMBER}"
    }
    stages {
        stage('Build') {
            steps {
                echo "Building version ${VERSION}"
            }
        }
    }
}
```

**Sample output:**

```text
Building version 1.0.12
```

- The build number changes on every build, so each version is unique.

---

### Q37. What Is a Build Artifact?

- A build artifact is any file that a build process produces and stores for later use.
- Examples: compiled code, libraries, documentation, and WAR files.

**Example in our project:**

```text
target/devops-24.2.0.war
```

---

## Part 4: Architecture, Plugins, Security, and Administration

### Q38. What CI/CD Tools Have You Worked On?

**Sample answer:**

> I have worked on Jenkins and GitHub Actions. I have experience in setting up and managing Jenkins pipelines for various projects. I have integrated Jenkins with version control systems like Git. I have used it to automate build, test, and deployment processes.

- Change this answer to match the tools you have really used.

---

### Q39. What Is Jenkins Architecture?

- Jenkins follows a master-agent (earlier called master-slave) architecture.
- The master (controller) manages the Jenkins environment.
- It schedules builds.
- It dispatches builds to the agents.
- It monitors the agents.
- The agents execute the build tasks that the master gives them.
- This allows distributed builds and scalability.
- You can add more agents to handle more build tasks at the same time.

```text
              Jenkins Master
      (schedules, dispatches, monitors)
         /         |         \
        v          v          v
    Agent 1     Agent 2     Agent 3
```

- The full notes are in `25_Jenkins_Distributed_Architecture_17DEC26.md`.

---

### Q40. What Is a Workspace in Jenkins?

- A workspace is a directory on the Jenkins agent.
- The source code is checked out there.
- The build process runs there.

```text
/var/lib/jenkins/workspace/<JOB_NAME>
```

- `WORKSPACE` is the environment variable that holds this path.

---

### Q41. What Is an Executor in Jenkins?

- An executor is a computing slot that runs builds.
- Each agent can have one or more executors.
- Each executor runs one build at a time.
- Executors run the build steps defined in the job or pipeline.
- You set the number of executors based on the resources and the workload.

| Agent setting | Meaning |
|---|---|
| 1 executor | One build at a time |
| 4 executors | Four builds at the same time |
| 0 executors | No builds run on that node |

---

### Q42. How Do You Use Dynamic Agents in Jenkins?

- Use the `agent` directive to run the pipeline on a dynamically created agent.
- Cloud agents: AWS EC2, Google Cloud, Azure.
- Container agents: Docker, Kubernetes.
- The agent is created for the job, and removed after the job.

```groovy
pipeline {
    agent {
        docker { image 'maven:3.9-eclipse-temurin-21' }
    }
    stages {
        stage('Build') {
            steps {
                sh 'mvn -version'
            }
        }
    }
}
```

**Sample output:**

```text
Apache Maven 3.9.x
Java version: 21.0.x
```

- This example needs Docker on the agent and the **Docker Pipeline** plugin.
- Versions depend on the image.

---

### Q43. How Do You Integrate Jenkins with Docker?

1. Install Docker on the Jenkins agent.
2. Add the `jenkins` user to the `docker` group.
3. Install the Docker Pipeline plugin.
4. Use `docker` commands in the pipeline, or use a Docker agent.

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

**Pipeline step:**

```groovy
stage('Docker Build') {
    steps {
        sh 'docker build -t myapp:${BUILD_NUMBER} .'
    }
}
```

**Sample output:**

```text
+ docker build -t myapp:5 .
Successfully tagged myapp:5
```

- Build numbers and image names depend on your project.

---

### Q44. How Do You Integrate Jenkins with Kubernetes?

1. Install the Kubernetes plugin in Jenkins.
2. Add the cluster as a cloud in **Manage Jenkins**, then **Clouds**.
3. Give the cluster address and credentials.
4. Define a pod template for the agents.
5. Use the pod template in the pipeline.

**Sample output (a build starts):**

```text
Created Pod: kubernetes jenkins/agent-abc12
Running on agent-abc12
```

- Each build runs in a new pod. Kubernetes removes the pod after the build.
- Names depend on your cluster.

---

### Q45. What Plugins Have You Used in Jenkins?

| # | Plugin | Used for |
|---|---|---|
| 1 | Git | Integrating with Git repositories |
| 2 | Docker | Containerizing applications |
| 3 | Kubernetes | Orchestrating containers |
| 4 | Pipeline | Defining and managing pipelines |
| 5 | Email Extension | Sending email notifications |
| 6 | Credentials | Managing secrets and credentials |
| 7 | Slack | Sending notifications to Slack channels |
| 8 | SonarQube | Code quality analysis |
| 9 | JUnit | Publishing test results |
| 10 | Artifactory | Managing build artifacts |
| 11 | Maven | Building Java projects |
| 12 | Ansible | Automating configuration management and deployment |
| 13 | SSH | Running commands on remote servers |
| 14 | Blue Ocean | A modern interface and visualization of pipelines |
| 15 | Build Timeout | Setting time limits on builds |
| 16 | Parameterized Trigger | Triggering builds with parameters |
| 17 | Backup | Backing up Jenkins configuration and data |
| 18 | Deploy to Container | Deploying applications to application servers |
| 19 | Stage View | Visualizing pipeline stages and their status |
| 20 | GitHub | Integrating with GitHub and managing webhooks |
| 21 | Role-based Authorization Strategy | Managing user permissions and access control |

---

### Q46. What Are Jenkins Dependencies?

- Jenkins dependencies are the components and plugins that Jenkins needs to work.
- Java is the main one. Jenkins is built on Java, so it needs a compatible Java version.
- Many plugins depend on other plugins. Jenkins installs those along with them.

**Check the Java version:**

```bash
java -version
```

**Sample output:**

```text
openjdk version "21.0.x"
```

- The version depends on your server.

---

### Q47. How Do You Achieve High Availability in Jenkins?

- Set up a master-agent architecture, with more than one master and many agents.
- Use tools such as Jenkins Operations Center (a CloudBees product).
- Or set up multiple Jenkins instances by hand, with shared storage and load balancing.
- Load balancers share the traffic between the masters.
- Shared storage lets all the instances see the same artifacts and configuration.

| Part | Role |
|---|---|
| Load balancer | Shares traffic between the Jenkins masters |
| Shared storage | Keeps artifacts and configuration in one place |
| Multiple agents | Run the builds, so that one agent failing does not stop all builds |
| Backups | Restore Jenkins after a failure |

- Open-source Jenkins runs one active controller. In practice a standby server, shared storage, and regular backups give you a fast recovery.

---

### Q48. Which Folder Should Be Backed Up in Jenkins?

- Back up the Jenkins home directory.
- It holds the configuration, the plugins, the build history, and other important data.
- With this backup, you can restore Jenkins after problems or a disaster.

| System | Default location |
|---|---|
| Linux | `/var/lib/jenkins` |
| Windows | `C:\Program Files (x86)\Jenkins` |

- The location can be different, based on your installation.

**Take a backup on Linux:**

```bash
sudo systemctl stop jenkins
sudo tar -czvf /backup/jenkins_home_18dec2026.tar.gz /var/lib/jenkins
sudo systemctl start jenkins
```

**Sample output (shortened):**

```text
/var/lib/jenkins/
/var/lib/jenkins/config.xml
/var/lib/jenkins/jobs/
...
```

- File lists depend on your Jenkins.

---

### Q49. Can You Restore a Single Job in Jenkins?

- Yes.
- Copy the job's folder from the backup into the `jobs` folder of the Jenkins home directory.
- The job configuration files are in the `jobs` subdirectory.
- You can also use the Backup plugin.

**Example: restore a job named `MyJob`:**

```bash
sudo cp -rp /backup/jenkins_home/jobs/MyJob /var/lib/jenkins/jobs/
sudo chown -R jenkins:jenkins /var/lib/jenkins/jobs/MyJob
```

- Then reload the configuration from disk (next question) or restart Jenkins.

**Sample output:**

```text
(no output on success)
```

---

### Q50. What Is Config Reload in Jenkins?

- Config reload loads the Jenkins configuration again, without restarting the server.
- Use it after you change configuration files on disk.
- Use it after you restore a job.
- It avoids downtime.

**From the browser:**

1. Open **Manage Jenkins**.
2. Click **Reload Configuration from Disk**.
3. Click **Yes** to confirm.

**Sample output:**

```text
Please wait while Jenkins is re-loading its configuration
```

---

### Q51. How Do You Secure Jenkins?

| # | Practice |
|---|---|
| 1 | Enable authentication and authorization to control access |
| 2 | Use role-based access control for different users and groups |
| 3 | Keep Jenkins and its plugins up to date for the latest security patches |
| 4 | Use secure protocols such as HTTPS to protect data in transit |
| 5 | Store credentials and secrets with Jenkins credentials management |
| 6 | Audit the Jenkins logs and configuration for suspicious activity |
| 7 | Limit the number of administrators and review user access regularly |

---

### Q52. What Is Credentials Management in Jenkins?

- It is the secure storage and management of usernames, passwords, API keys, and tokens.
- Jenkins jobs and plugins use these values.
- Jenkins has a built-in credentials system.
- Credential types: username with password, secret text, SSH keys.
- You use credentials in pipelines and jobs without showing them in code or logs.
- This keeps secrets protected and reduces unauthorized access.

---

### Q53. How Do You Store Secrets Securely in Jenkins?

- Use the Jenkins Credentials plugin.
- Create the credential in **Manage Jenkins**, then **Credentials**.
- Give it an ID.
- Refer to it by the ID in your pipelines and jobs. The secret is not in the code.

```groovy
pipeline {
    agent any
    stages {
        stage('Use Secret') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'tomcat', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo "Logging in as $USER"'
                }
            }
        }
    }
}
```

**Sample output:**

```text
Logging in as tomcat
```

- Jenkins hides secret values in the log and prints `****` in their place.

---

### Q54. How Do You Manage Access for Multiple Users in Jenkins?

1. **Enable authentication:** go to **Manage Jenkins**, then **Security**, and enable authentication.
2. **Choose a method:** the Jenkins own user database, LDAP, or Active Directory.
3. **Create user accounts:** with the Jenkins own database, create an account for each person. Give roles and permissions based on their duties.
4. **Use role-based access control:** install the Role-Based Authorization Strategy plugin. Create roles and give permissions to the roles. Group the users by job function, such as developers, testers, and administrators.

| Role | Example permission |
|---|---|
| Admin | Everything |
| Developer | Build and configure own jobs |
| Tester | View and build only |

---

## Part 5: Troubleshooting and Scenario Questions

### Q55. What Challenges Have You Faced in Jenkins?

| # | Challenge |
|---|---|
| 1 | Build failures from configuration issues or code errors |
| 2 | Slow builds and long build times |
| 3 | Managing and maintaining plugins and dependencies |
| 4 | Security and access control for users |
| 5 | High availability and disaster recovery |
| 6 | Integrating Jenkins with other tools in the CI/CD pipeline |
| 7 | Troubleshooting and debugging pipelines and jobs |
| 8 | Managing and scaling the infrastructure for a growing workload |

- In an interview, pick one or two that you have really faced, and tell how you solved them.

---

### Q56. Your Jenkins Build Is Failing Randomly. How Do You Troubleshoot?

1. Read the build logs for error messages or stack traces.
2. Review the job or pipeline configuration for wrong steps or settings.
3. Check recent changes in the code or in the Jenkins configuration.
4. Check that the dependencies and plugins are up to date and compatible.
5. Check the agent for CPU, memory, or disk limits.
6. Check external services the build uses, such as a database or an API.
7. Add more logging or debug steps to get more information.
8. Run the build on a different agent, to see if one agent is the cause.
9. If tests are flaky, isolate and fix those tests.

**Check the agent resources:**

```bash
free -h
df -h /var/lib/jenkins
```

**Sample output:**

```text
              total        used        free
Mem:          3.8Gi       3.5Gi       120Mi
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1      8.0G  7.9G  100M  99% /
```

- Values depend on your server. Low free memory or a full disk can cause random failures.

---

### Q57. Your Jenkins Job Is Very Slow. How Do You Improve Performance?

1. Remove unnecessary or repeated tasks from the build steps.
2. Use parallel execution for tasks that do not depend on each other.
3. Use caching to avoid doing the same work again.
4. Upgrade the hardware (CPU, memory, storage) if needed.
5. Tune the Jenkins configuration and plugin use.
6. Move builds to agents, so that the master is free.

---

### Q58. Disk Space in the Jenkins Server Is Full. What Will You Do?

1. Find and remove files that are not needed, such as old build artifacts, logs, and temporary files.
2. Configure Jenkins to clean up old builds and artifacts automatically.
3. Find large files or folders. Move them to another location, or delete them if they are not needed.

**Find what uses the space:**

```bash
df -h
sudo du -sh /var/lib/jenkins/* | sort -h | tail -5
```

**Sample output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1      8.0G  7.9G  100M  99% /

120M    /var/lib/jenkins/plugins
900M    /var/lib/jenkins/workspace
3.1G    /var/lib/jenkins/jobs
```

- Sizes depend on your server.

**Clean old builds automatically:**

1. Open the job and click **Configure**.
2. Tick **Discard old builds**.
3. Set **Max # of builds to keep**, for example 10.
4. Click **Save**.

- In a pipeline, use `options { buildDiscarder(logRotator(numToKeepStr: '10')) }`.

---

### Q59. Jenkins Is Not Triggering Automatically on Code Commit. What Will You Check?

1. Check that the job is set to trigger on commits (SCM polling or webhook).
2. Check that the job has the correct repository and branch.
3. For SCM polling, read the polling log to see if Jenkins finds changes.
4. For webhooks, check the webhook settings in GitHub or GitLab. It must send POST requests to the Jenkins server.

**In GitHub, check recent deliveries:**

1. Open the repository, then **Settings**, then **Webhooks**.
2. Open the webhook and click **Recent Deliveries**.
3. Check the response code.

**Sample output:**

```text
POST /github-webhook/    200 OK
```

- A timeout means the port is blocked. Check the security group.
- A 403 or 404 means the URL or the login is wrong.
- Also check that the Payload URL ends with `/github-webhook/`.

---

### Q60. How Do You Achieve Zero-Downtime Deployment Using Jenkins?

- Use a blue-green deployment strategy.
- Keep two identical production environments: blue and green.
- Switch the traffic between them during a deployment.

**Steps:**

1. Blue is live. Green is idle.
2. Jenkins deploys the new version to green.
3. Test green.
4. Switch the traffic from blue to green, using the load balancer.
5. Green is now live. Keep blue for a quick rollback.

```text
Users --> Load balancer --> Blue (old version, live)
                            Green (new version, testing)

After the switch:
Users --> Load balancer --> Green (new version, live)
                            Blue (old version, standby)
```

- If the new version has a problem, switch the traffic back to blue.

---

### Q61. The Jenkins Master Crashed. How Do You Recover?

1. Find the cause. Read the Jenkins logs for errors or stack traces.
2. If a plugin caused it, disable or remove that plugin.
3. If a configuration problem caused it, restore the configuration from a backup, or reset it to the default.
4. If a resource problem caused it (disk or memory), free up space or add resources.

**Read the logs:**

```bash
sudo journalctl -u jenkins -n 50
sudo systemctl status jenkins
```

**Sample output:**

```text
jenkins.service - Jenkins Continuous Integration Server
   Active: failed
```

- The Jenkins home directory is `/var/lib/jenkins` by default. It can be different on your installation.
- Restore from the backup of this folder. See Q48 and Q49.

---

### Q62. A Build Works Locally but Fails in Jenkins. Why?

| # | Reason | Detail |
|---|---|---|
| 1 | Environment differences | Different configurations, dependencies, or tool versions |
| 2 | Missing dependencies | Jenkins does not have everything installed or configured |
| 3 | Resource limits | Less CPU or memory on the Jenkins server |
| 4 | Permission problems | The Jenkins user cannot access some files or folders |
| 5 | Build configuration differences | Different parameters, environment variables, or steps |

**Compare the two environments:**

```bash
java -version
mvn -version
whoami
```

**Sample output on the Jenkins server:**

```text
openjdk version "21.0.x"
Apache Maven 3.x.x
jenkins
```

- Run the same commands on your own machine and compare.
- Example from class: the game-of-life project needed Java 1.8 and failed on Java 17 and 21.

---

### Q63. You Deployed the Wrong Version to Production. What Will You Do?

1. **Identify the issue.** Find which version is deployed, and which should be.
2. **Roll back.** Deploy the previous working version, using your deployment tool or by reverting the changes.
3. **Communicate.** Tell the team and other stakeholders about the issue and the fix steps.

**Roll back with a parameterized job:**

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'VERSION', defaultValue: '1.0.11', description: 'Version to deploy')
    }
    stages {
        stage('Deploy') {
            steps {
                echo "Deploying version ${params.VERSION}"
            }
        }
    }
}
```

**Sample output:**

```text
Deploying version 1.0.11
```

- Archived artifacts of old builds make a rollback fast.

---

### Q64. How Do You Run Tests Faster in Jenkins?

1. **Parallelize tests.** Run them at the same time across agents or executors.
2. **Use test sharding.** Divide the test suite into smaller parts. Run the parts in parallel across agents.
3. **Optimize test cases.** Remove unnecessary steps and checks.
4. **Use test impact analysis.** Run only the tests that the recent code changes affect.
5. **Use faster test frameworks.** Choose frameworks and tools that are optimized for performance.

---

### Q65. What Will You Do If a Jenkins Plugin Breaks the System?

1. Disable the plugin: **Manage Jenkins**, then **Plugins**.
2. Restart Jenkins so that the change takes effect.
3. Read the Jenkins logs for errors about the plugin.
4. Update the plugin to the latest version, or reinstall it.
5. If you cannot fix it, ask the Jenkins community or the plugin maintainers.

**If Jenkins does not start, disable the plugin from the command line:**

```bash
sudo touch /var/lib/jenkins/plugins/<plugin-name>.jpi.disabled
sudo systemctl restart jenkins
```

**Sample output:**

```text
(no output on success; the plugin is disabled at the next start)
```

- Replace `<plugin-name>` with the plugin file name in the `plugins` folder.

---

## Easy memory trick

- **Declarative = a form with fixed boxes. Scripted = a blank page.**
- **`post` = the cleaning crew. It comes after the show, every time.**
- **`retry` = try again. `timeout` = stop the clock.**
- **Triggers: Poll, Hook, Time, Click, Chain, Remote.**
- **Master = manager. Agent = worker. Executor = a worker's hand.**
- **Never put a secret in code. Put it in Credentials, and use its ID.**
- **Back up `/var/lib/jenkins`.**
- **Troubleshooting order: read the log, check the change, check the resources.**

---

## Quick Recap Table

| Q | Topic | One-line answer |
|---|---|---|
| 1 | Pipeline types | Declarative and Scripted |
| 2 | Declarative vs Scripted | Structured against flexible |
| 3 | Jenkinsfile | Text file with the pipeline definition |
| 4 | Pipeline as code | Pipelines defined in code, kept in a Jenkinsfile |
| 5 | Freestyle vs Pipeline | UI against code |
| 6 | Multibranch Pipeline | One pipeline for each branch, found automatically |
| 7 | Blue Ocean | Visual interface for pipelines |
| 8 | Run on a node | `agent { label 'linux' }` |
| 9 | Run specific stages | `when` directive |
| 10 | Stages by environment | `choice` parameter with `when` |
| 11 | Parameters | `parameters` directive, `params.NAME` |
| 12 | Parallel stages | `parallel` directive |
| 13 | Many servers | `parallel` with one stage per server |
| 14 | Run a stage after a failure | `post { always }` or `try` and `catch` |
| 15 | Steps that run even on failure | `post { always }` |
| 16 | Stage dependency | Order of stages, plus `when` |
| 17 | `stash` and `unstash` | Share files between stages and agents |
| 18 | `archiveArtifacts` | Keep build output after the run |
| 19 | `retry` | Run again on failure |
| 20 | `timeout` | Abort after a time limit |
| 21 | Failed on timeout | `retry` with `timeout` |
| 22 | Approval before production | `input` step |
| 23 | Reuse code | Shared libraries, `@Library` |
| 24 | Many repositories | `checkout` with `dir` for each |
| 25 | Job after a job | Build other projects, or the `build` step |
| 26 | Trigger types | Polling, webhook, schedule, manual, upstream/downstream, remote |
| 27 | Webhook trigger | `/github-webhook/` and GitHub hook trigger option |
| 28 | Remote trigger | Authentication token and a `curl` call |
| 29 | Schedule a job | Build periodically, `H 0 * * *` |
| 30 | Run at night | `H 2 * * *` |
| 31 | Poll SCM | Check the repository on a schedule |
| 32 | Job dependencies | Build other projects |
| 33 | Duplicate builds | Throttle Concurrent Builds, Lockable Resources |
| 34 | Throttling | Limit concurrent builds |
| 35 | Failure notification | Post-build actions, `post { failure }` |
| 36 | Versioning | Environment variable with the build number |
| 37 | Build artifact | A file produced and stored by a build |
| 38 | CI/CD tools | Jenkins and GitHub Actions (your own experience) |
| 39 | Architecture | Master schedules, agents execute |
| 40 | Workspace | Directory on the agent where the build runs |
| 41 | Executor | A slot that runs one build at a time |
| 42 | Dynamic agents | Cloud or container agents, created on demand |
| 43 | Docker | Docker on the agent, `jenkins` user in the `docker` group |
| 44 | Kubernetes | Kubernetes plugin, pod templates |
| 45 | Plugins | Git, Pipeline, Credentials, Blue Ocean, and more |
| 46 | Dependencies | Java and plugins |
| 47 | High availability | Load balancer, shared storage, agents, backups |
| 48 | Backup folder | `/var/lib/jenkins` |
| 49 | Restore one job | Copy the job folder, then reload |
| 50 | Config reload | Reload Configuration from Disk |
| 51 | Secure Jenkins | Authentication, RBAC, updates, HTTPS, credentials |
| 52 | Credentials management | Secure storage of secrets |
| 53 | Store secrets | Credentials plugin and `credentialsId` |
| 54 | Many users | Authentication and role-based access |
| 55 | Challenges faced | Build failures, slow builds, plugins, security, availability |
| 56 | Random build failures | Logs, config, changes, plugins, agent resources, other agent |
| 57 | Slow job | Remove extra steps, parallel, caching, better hardware |
| 58 | Disk full | Remove old files, discard old builds, find large folders |
| 59 | No trigger on commit | Check trigger, repository, branch, polling log, webhook deliveries |
| 60 | Zero downtime | Blue-green deployment |
| 61 | Master crashed | Read logs, disable plugin, restore backup, free resources |
| 62 | Works locally, fails in Jenkins | Environment, dependencies, resources, permissions, configuration |
| 63 | Wrong version in production | Identify, roll back, communicate |
| 64 | Faster tests | Parallel, sharding, optimize, impact analysis, faster tools |
| 65 | Plugin breaks Jenkins | Disable, restart, read logs, update or reinstall, ask for help |
