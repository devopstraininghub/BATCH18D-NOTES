# Exception Handling in a Pipeline: try and catch

**Topic:** Continuing the build even when a stage fails

Friends, by default a pipeline stops at the first failed stage. Today we learn how to let it continue, using `try` and `catch` blocks.

---

## 1. What Is Exception Handling?

- An exception is an error that happens while the pipeline runs.
- Exception handling means catching the error and deciding what to do.
- Without it, one failed stage stops the pipeline.
- With it, the pipeline continues to the next stage.

| Block | What it does |
|---|---|
| `try` | Holds the commands that may fail |
| `catch` | Runs only when something in `try` fails |
| `script` | Lets you write Groovy code inside a Declarative pipeline |

---

## 2. Example 1: A Failed Clone Does Not Stop the Build

The repository name `mindcircuit177d` is wrong on purpose, to create a failure.

```groovy
pipeline {
    agent any

    stages {
        stage('CLONE GITHUB CODE') {
            steps {
                script {
                    try {
                        echo 'In this stage code will be cloned'
                        git branch: 'master', url: 'https://github.com/devopstraininghub/mindcircuit177d.git'
                    }
                    catch (Exception e) {
                        echo "Stage 1 failed: ${e.message}"
                    }
                }
            }
        }

        stage('Build Artifact') {
            steps {
                echo 'This stage builds the code using maven'
                // sh 'mvn clean install'
            }
        }
    }
}
```

- `//` marks a comment, so the Maven command does not run here.

**Sample output (shortened):**

```text
In this stage code will be cloned
ERROR: Error cloning remote repo 'origin'
Stage 1 failed: <error message>
This stage builds the code using maven
Finished: SUCCESS
```

---

## 3. Example 2: Clean Workspace, Clone, Build, Deploy

Two commands fail on purpose:

- The class repository has a `main` branch, so cloning `master` fails.
- `mvn clean installlll` is a wrong Maven command.

```groovy
pipeline {
    agent any

    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('CLONE GITHUB CODE') {
            steps {
                script {
                    try {
                        echo 'In this stage code will be cloned'
                        git branch: 'master', url: 'https://github.com/devopstraininghub/mindcircuit17d.git'
                    }
                    catch (Exception e) {
                        echo "Stage 1 failed: ${e.message}"
                    }
                }
            }
        }

        stage('BUILDING THE CODE') {
            steps {
                script {
                    try {
                        echo 'In this stage code will be built and mvn artifact will be generated'
                        sh 'mvn clean installlll'
                    } catch (Exception e) {
                        echo "Stage 2 failed: ${e.message}"
                    }
                }
            }
        }

        stage('DEPLOY') {
            steps {
                echo 'deployed artifact to tomcat'
            }
        }
    }
}
```

- `cleanWs()` deletes the old files in the workspace. It needs the **Workspace Cleanup** plugin.
- The `DEPLOY` stage here only prints a message.

**Sample output (shortened):**

```text
In this stage code will be cloned
Stage 1 failed: <error message>
In this stage code will be built and mvn artifact will be generated
[ERROR] Unknown lifecycle phase "installlll".
Stage 2 failed: script returned exit code 1
deployed artifact to tomcat
Finished: SUCCESS
```

---

## 4. Be Careful with the Result

- When `catch` handles the error, the build shows **SUCCESS**.
- To show that something went wrong, mark the build as unstable.

```groovy
catch (Exception e) {
    echo "Stage failed: ${e.message}"
    currentBuild.result = 'UNSTABLE'
}
```

**Sample output:**

```text
Stage failed: script returned exit code 1
Finished: UNSTABLE
```

- Do not continue to deploy when the build step has failed in a real project.

---

## 5. Easy memory trick

- **`try` = attempt it. `catch` = handle the fall.**
- **A safety net:** the acrobat falls, the show continues.
- **Caught errors stay green, unless you mark them.**

---

## 6. Quick Recap Table

| Item | Key point |
|---|---|
| Default behaviour | The pipeline stops at the first failure |
| `try` | Commands that may fail |
| `catch` | Runs on failure |
| `script` | Needed for `try` and `catch` in a Declarative pipeline |
| `${e.message}` | The error message |
| `cleanWs()` | Cleans the workspace |
| Caught failure | Build shows SUCCESS unless you set `currentBuild.result` |
