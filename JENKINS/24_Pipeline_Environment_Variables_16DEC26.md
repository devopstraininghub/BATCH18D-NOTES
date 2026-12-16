# Pipeline with Environment Variables

**Topic:** Variables, environment variables, built-in variables, and custom variables in Jenkins

Friends, we have written the same URLs and commands many times inside our pipelines. Today we store such values in variables and use them wherever we need.

---

## 1. What Is a Variable?

- A variable is a name that holds a value.
- You write the value once and use the name many times.

```bash
NAME="DevOps"
echo "Hello $NAME"
```

**Sample output:**

```text
Hello DevOps
```

---

## 2. What Is an Environment Variable?

- Environment variables are key-value pairs.
- Processes, scripts, and applications use them.

```bash
export JAVA_HOME=/usr/lib/jvm/java-11
export PATH=$JAVA_HOME/bin:$PATH
echo $JAVA_HOME
```

**Sample output:**

```text
/usr/lib/jvm/java-11
```

- `export` makes the variable available to programs started from this shell.

---

## 3. Environment Variables in Jenkins

- You can define them globally, per job, or inside a pipeline.
- They pass information between stages, steps, and scripts.

| Type | Who creates it | Example |
|---|---|---|
| Built-in | Jenkins | `BUILD_NUMBER` |
| Custom | You | `TOMCAT_URL` |

**Common built-in variables:**

| Variable | Meaning |
|---|---|
| `JOB_NAME` | Name of the job |
| `BUILD_NUMBER` | Current build number, increases automatically |
| `WORKSPACE` | Path of the job's workspace, where the code is checked out |
| `BUILD_ID` | ID of this build |
| `NODE_NAME` | Name of the Jenkins node (agent) |
| `EXECUTOR_NUMBER` | Executor slot that runs this job |
| `GIT_BRANCH` | Git branch, available when the job is connected to Git |

---

## 4. Show the Built-in Variables

```groovy
pipeline {
    agent any

    stages {
        stage('Show Built-in Env Variables') {
            steps {
                echo "Job Name: ${env.JOB_NAME}"                // name of the Jenkins job
                echo "Build Number: ${env.BUILD_NUMBER}"        // auto-incremented build number
                echo "Workspace: ${env.WORKSPACE}"              // directory where code is checked out
                echo "Build ID: ${env.BUILD_ID}"                // unique ID for this build
                echo "Node Name: ${env.NODE_NAME}"              // Jenkins agent name
                echo "Executor Number: ${env.EXECUTOR_NUMBER}"  // executor slot running this job
                // echo "Git Branch: ${env.GIT_BRANCH}"         // available if job is connected to Git
            }
        }

        stage('Run Script with Env Vars') {
            steps {
                sh '''
                    echo "We are running job: $JOB_NAME"
                    echo "This is build number: $BUILD_NUMBER"
                    echo "Workspace is: $WORKSPACE"
                '''
            }
        }
    }
}
```

**Sample output:**

```text
Job Name: env-demo
Build Number: 1
Workspace: /var/lib/jenkins/workspace/env-demo
Build ID: 1
Node Name: built-in
Executor Number: 0
We are running job: env-demo
This is build number: 1
Workspace is: /var/lib/jenkins/workspace/env-demo
```

- Names, numbers, and paths depend on your job and server.

---

## 5. Custom Variables with the `environment` Block

```groovy
pipeline {
    agent any

    environment {
        GIT_URL = 'https://github.com/devopstraininghub/mindcircuit17d.git'
        GIT_BRANCH = 'main'
        MAVEN_CMD = 'mvn clean install'
        TOMCAT_URL = 'http://<TOMCAT_SERVER_IP>:8081/'
    }

    stages {

        stage('checkout') {
            steps {
                echo 'git checkout stage'
                git branch: "${GIT_BRANCH}", url: "${GIT_URL}"
            }
        }

        stage('build') {
            steps {
                echo "Build number: ${env.BUILD_NUMBER}"
                echo 'Building with maven'
                sh "${MAVEN_CMD}"
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to tomcat'
                deploy adapters: [
                    tomcat9(
                        alternativeDeploymentContext: '',
                        credentialsId: 'tomcat',
                        path: '',
                        url: "${TOMCAT_URL}"
                    )
                ],
                contextPath: 'insta',
                war: '**/*.war'
            }
        }
    }
}
```

- Replace `<TOMCAT_SERVER_IP>` with the address of your Tomcat server.
- To change the branch or the server, edit only the `environment` block.

**Sample output (shortened):**

```text
git checkout stage
Build number: 2
Building with maven
+ mvn clean install
[INFO] BUILD SUCCESS
Deploying to tomcat
Finished: SUCCESS
```

---

## 6. When to Use `${env.VAR}` and `${VAR}`

| Form | Where to use it | Example |
|---|---|---|
| `${env.VAR}` | Groovy strings in double quotes, when you want to show it is an environment variable | `echo "Build: ${env.BUILD_NUMBER}"` |
| `${VAR}` | Groovy strings in double quotes, shorter form | `sh "${MAVEN_CMD}"` |
| `$VAR` | Shell code inside `sh '...'` or `sh '''...'''` | `echo $JOB_NAME` |

- Both `${env.VAR}` and `${VAR}` work for environment variables in double quotes.
- `env.VAR` is clearer and avoids mixing it up with a Groovy variable.
- Groovy does not replace `${...}` inside single quotes. The shell reads the variable instead.

```groovy
echo "Double quotes: ${env.JOB_NAME}"
echo 'Single quotes: ${env.JOB_NAME}'
```

**Sample output:**

```text
Double quotes: env-demo
Single quotes: ${env.JOB_NAME}
```

---

## 7. Easy memory trick

- **Variable = a labeled box. Change what is inside once, and every use changes.**
- **Built-in = Jenkins gives it. Custom = you create it.**
- **Double quotes: Groovy fills it in. Single quotes: the shell does.**

---

## 8. Quick Recap Table

| Item | Key point |
|---|---|
| Variable | A name that holds a value |
| Environment variable | Key-value pair used by processes and scripts |
| Built-in examples | `JOB_NAME`, `BUILD_NUMBER`, `WORKSPACE` |
| Custom variables | Defined in the `environment` block |
| `${env.VAR}` | Explicit environment variable |
| `${VAR}` | Short form in double quotes |
| `$VAR` | Inside shell scripts |
