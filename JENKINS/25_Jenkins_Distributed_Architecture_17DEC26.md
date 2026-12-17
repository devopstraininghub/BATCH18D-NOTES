# Jenkins Distributed Architecture (Master-Agent)

**Topic:** Running Jenkins jobs on multiple machines with a controller and agents

Friends, in the last class we learned pipeline features such as parallel stages and environment variables. Until now, every build ran on the same server where Jenkins is installed. Today we learn how Jenkins shares the work across many machines.

---

## 1. What Is Distributed Architecture?

- Jenkins distributed architecture lets multiple machines work together.
- Jenkins does not run all jobs on one server.
- Jenkins sends work to multiple nodes.

**It improves:**

| # | Area |
|---|---|
| 1 | Performance |
| 2 | Scalability |
| 3 | Flexibility |
| 4 | Security |

---

## 2. Master-Agent Architecture

| Part | Other names | What it does |
|---|---|---|
| Master | Controller | Manages Jenkins |
| Agent | Slave, Node | Executes the jobs |

**Master (Controller):**

- Manages Jenkins.
- Shows the UI (Dashboard).
- Schedules jobs.
- Stores the configuration.

**Agent (Slave or Node):**

- Executes jobs.
- Runs builds.
- Can be multiple machines.

```text
                 Jenkins Master
        (UI, scheduling, configuration)
           /          |          \
          v           v           v
      Agent 1      Agent 2      Agent 3
```

---

## 3. Why Do We Need a Distributed Setup?

- Building on the built-in node can be a security issue.
- You should set up distributed builds.

**Problems with a single server:**

| # | Problem |
|---|---|
| 1 | Heavy load |
| 2 | Slow builds |
| 3 | Resource limits |
| 4 | Security concerns |

**Solution:** distribute jobs across multiple agents.

**Benefits:**

| # | Benefit |
|---|---|
| 1 | Faster builds |
| 2 | Parallel execution |
| 3 | Better resource use |

---

## 4. How It Works (Flow)

```text
Developer pushes code
        |
        v
Jenkins Master receives the trigger
        |
        v
Master schedules the job
        |
        v
Job is sent to an Agent
        |
        v
Agent executes build, test, or deploy
        |
        v
Result is sent back to the Master
```

---

## 5. Agent Types

| Type | Features | Used in |
|---|---|---|
| Static agent | Created by hand, always available | On-premise or fixed servers |
| Dynamic agent | Created on demand | Cloud (AWS, Kubernetes) |

---

## 6. How the Master Talks to Agents

| Method | Meaning |
|---|---|
| SSH | The master connects to the agent over SSH |
| JNLP (Java Web Start) | The agent connects to the master |
| Kubernetes plugin | Agents run as pods in Kubernetes |

- The connection between master and agent must be secure.

---

## 7. Set Up an Agent (High-Level Steps)

**Before you start:**

- The agent machine needs Java installed.
- With SSH, the master must be able to log in to the agent machine.
- The agent machine needs the tools your jobs use, such as Git and Maven.

**Steps:**

1. Go to **Manage Jenkins**, then **Nodes**.
2. Click **New Node**.
3. Enter the node name and choose **Permanent Agent**.
4. Configure these fields:

| Field | Example |
|---|---|
| Node name | `agent1` |
| Remote root directory | `/home/ec2-user/jenkins` |
| Labels | `maven` |
| Launch method | SSH or JNLP |

5. For SSH, give the agent host address and the credentials.
6. Click **Save**.
7. Connect the agent machine.

**Sample view on the Nodes page:**

```text
Name          Architecture     Status
Built-In Node Linux (amd64)    In sync
agent1        Linux (amd64)    In sync
```

- Names and statuses depend on your setup.

**Stop heavy jobs on the master:**

1. Open **Manage Jenkins**, then **Nodes**.
2. Open the **Built-In Node** and click **Configure**.
3. Set **Number of executors** to `0`.
4. Click **Save**.

- With zero executors, builds run only on the agents.

---

## 8. Labels

- Labels assign jobs to specific agents.

```groovy
agent {
    label "docker"
}
```

- This means: run the job only on an agent with the label `docker`.

**Pipeline with a label:**

```groovy
pipeline {
    agent {
        label 'maven'
    }

    stages {
        stage('Build') {
            steps {
                echo "Running on ${env.NODE_NAME}"
                sh 'mvn -version'
            }
        }
    }
}
```

**Sample output:**

```text
Running on agent1 in /home/ec2-user/jenkins/workspace/label-demo
Running on agent1
Apache Maven 3.x.x
```

- Node names and paths depend on your setup.
- You can use many labels, such as `maven`, `docker`, and `testing`.

---

## 9. Real-Time DevOps Use Case

**Needs:**

| # | Need |
|---|---|
| 1 | Java builds need Maven |
| 2 | Docker builds need Docker |
| 3 | Testing needs a separate environment |

**Setup:**

| Agent | Tools |
|---|---|
| Agent 1 | Java + Maven |
| Agent 2 | Docker |
| Agent 3 | Testing tools |

- Jenkins routes each job to the right agent, based on its label.

---

## 10. Advanced Setup (Cloud)

- Jenkins can create agents dynamically.
- Plugins for this: AWS EC2 plugin and Kubernetes plugin.

```text
Job triggered
     |
     v
New agent created
     |
     v
Job executed
     |
     v
Agent terminated
```

**Benefit:** cost optimization, because you pay only while the agent runs.

---

## 11. Advantages and Disadvantages

| Advantages | Disadvantages |
|---|---|
| Parallel builds | Setup complexity |
| Faster execution | Network dependency |
| Scalable | Agent management is needed |
| Supports multiple environments | |
| Efficient resource use | |

---

## 12. Important Notes

| # | Note |
|---|---|
| 1 | The master should NOT run heavy jobs |
| 2 | Always use agents for execution |
| 3 | Use secure communication (SSH keys) |
| 4 | Use labels for control |

---

## 13. Easy memory trick

- **Master = the manager. Agent = the worker.**
- **Label = the skill tag on a worker.** The manager gives Docker work to the worker tagged `docker`.
- **One master, many agents.**

---

## 14. Quick Recap Table

| Item | Key point |
|---|---|
| Master (Controller) | Controls everything: UI, scheduling, configuration |
| Agent (Node) | Executes the jobs |
| Distributed Jenkins | One master, multiple agents |
| Static agent | Created by hand, always available |
| Dynamic agent | Created on demand in the cloud |
| Connection | SSH, JNLP, Kubernetes plugin |
| Setup path | Manage Jenkins, Nodes, New Node |
| Label | Chooses the agent for a job |
| Pipeline syntax | `agent { label "docker" }` |
| Cloud plugins | AWS EC2, Kubernetes |
| Purpose | Faster, scalable CI/CD execution |
