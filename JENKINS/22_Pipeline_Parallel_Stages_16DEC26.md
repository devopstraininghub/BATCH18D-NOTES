# Parallel Stages in a Jenkins Pipeline

**Topic:** Running independent stages at the same time with the `parallel` directive

Friends, earlier we wrote a pipeline where the stages run one after another. Today we run independent stages together, so that the pipeline finishes faster.

---

## 1. What Are Parallel Stages?

- You can run several stages at the same time inside one pipeline.
- Use the `parallel` block inside a stage.
- It speeds up the pipeline.

**Use it for:**

| # | Example |
|---|---|
| 1 | Running tests on multiple platforms |
| 2 | Running independent tasks at the same time |
| 3 | Deploying to multiple environments |

---

## 2. Sequential vs Parallel

```text
Sequential:  checkout -> build -> LAB -> UAT -> SBOX

Parallel:    checkout -> build -> LAB
                                  UAT
                                  SBOX
```

---

## 3. Pipeline: Deploy to Three Environments in Parallel

```groovy
pipeline {
    agent any

    stages {

        stage('checkout') {
            steps {
                echo 'git checkout stage'
                git branch: 'main', url: 'https://github.com/devopstraininghub/mindcircuit17d.git'
            }
        }

        stage('build') {
            steps {
                echo 'Building with maven'
                sh 'mvn clean install'
            }
        }

        stage('Deploy to Multiple Environments') {
            parallel {

                stage('Deploy to LAB') {
                    steps {
                        echo 'Deploying to tomcat'
                        deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat', path: '', url: 'http://<TOMCAT_SERVER_IP>:8081/')], contextPath: 'LAB-MC-APP', war: '**/*.war'
                    }
                }

                stage('Deploy to UAT') {
                    steps {
                        echo 'Deploying to tomcat'
                        deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat', path: '', url: 'http://<TOMCAT_SERVER_IP>:8081/')], contextPath: 'UAT-MC-APP', war: '**/*.war'
                    }
                }

                stage('Deploy to SBOX') {
                    steps {
                        echo 'Deploying to tomcat'
                        deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat', path: '', url: 'http://<TOMCAT_SERVER_IP>:8081/')], contextPath: 'SBOX-MC-APP', war: '**/*.war'
                    }
                }
            }
        }
    }
}
```

- Replace `<TOMCAT_SERVER_IP>` with the address of your Tomcat server.
- In class, one Tomcat server is used with a different context path for each environment.
- In real projects, each environment usually has its own server.

| Stage | Context path | Meaning |
|---|---|---|
| Deploy to LAB | `LAB-MC-APP` | Lab environment |
| Deploy to UAT | `UAT-MC-APP` | User acceptance testing |
| Deploy to SBOX | `SBOX-MC-APP` | Sandbox |

**Sample output (shortened):**

```text
[Pipeline] parallel
[Pipeline] { (Branch: Deploy to LAB)
[Pipeline] { (Branch: Deploy to UAT)
[Pipeline] { (Branch: Deploy to SBOX)
Deploying to tomcat
Deploying to tomcat
Deploying to tomcat
Finished: SUCCESS
```

**Check the applications:**

```text
http://<TOMCAT_SERVER_IP>:8081/LAB-MC-APP
http://<TOMCAT_SERVER_IP>:8081/UAT-MC-APP
http://<TOMCAT_SERVER_IP>:8081/SBOX-MC-APP
```

---

## 4. Rules to Remember

| # | Rule |
|---|---|
| 1 | Run in parallel only the tasks that do not depend on each other |
| 2 | Build first, then deploy in parallel |
| 3 | A stage with `parallel` has no `steps` of its own |

---

## 5. Easy memory trick

- **Sequential = one cook, one dish at a time. Parallel = three cooks, three dishes together.**
- **`stage` holds `parallel`, and `parallel` holds `stage`s.**

---

## 6. Quick Recap Table

| Item | Key point |
|---|---|
| Keyword | `parallel` |
| Placed in | A stage |
| Contains | Other stages |
| Benefit | Faster pipeline |
| Class example | Deploy to LAB, UAT, and SBOX |
