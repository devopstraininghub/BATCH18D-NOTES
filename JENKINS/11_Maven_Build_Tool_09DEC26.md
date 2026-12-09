# Maven Build Tool

**Topic:** What Maven is, how to install it, and how to build a Java project into a WAR file

Friends, last time we wrote our first Jenkins pipeline, and one of its stages ran `mvn clean install`. Today we learn what Maven is, install it, and build the mindcircuit18d project by hand.

---

## 1. What Is Maven?

- Maven is a build tool for Java projects.
- Maven is also a project management tool.
- Maven needs a `pom.xml` file in the project.
- Maven was introduced by Apache.
- Maven is open source.
- Maven automates the build process.

**What Maven does:**

| # | Task |
|---|---|
| 1 | Compiles Java code |
| 2 | Downloads project dependencies |
| 3 | Runs unit tests |
| 4 | Packages the application |
| 5 | Generates a JAR or WAR file |
| 6 | Manages project builds |

**Java, JDK, and Maven:**

| Item | Role |
|---|---|
| Java | The programming language |
| JDK | Compiles the Java code |
| Maven | Automates the build process |

- Maven needs a JDK to compile Java projects.
- Maven uses the Java version available in its execution environment.
- The project can also state the Java version it needs.

---

## 2. Where Maven Fits in DevOps

```text
Developer writes Java code
          |
          v
        GitHub
          |
          v
        Jenkins
          |
          v
        Maven
          |
          v
    Java Compiler
          |
          v
    JAR / WAR file
          |
          v
   Deploy to Server
```

---

## 3. Install Maven on Amazon Linux

Install Java first, then Maven.

```bash
sudo yum install java-21-amazon-corretto -y
sudo yum install maven -y
```

**Sample output (shortened):**

```text
Installed:
  java-21-amazon-corretto-1:21.0.x-1.amzn2023.x86_64
  maven-1:3.x.x-x.amzn2023.noarch

Complete!
```

- Package versions depend on your server and repository.

**Verify:**

```bash
java -version
mvn -version
```

**Sample output:**

```text
openjdk version "21.0.x"
OpenJDK Runtime Environment Corretto-21.0.x
OpenJDK 64-Bit Server VM Corretto-21.0.x

Apache Maven 3.x.x
Maven home: /usr/share/maven
Java version: 21.0.x, vendor: Amazon.com Inc.
```

- Versions and paths depend on your server.

---

## 4. Install Maven on Windows

- Install Java manually first.
- Then install Maven.
- Set the environment variables for both.

### 4.1 Java variables

| Variable | Value |
|---|---|
| `JAVA_HOME` | `C:\Program Files\Java\jdk1.8.0_513` |
| `PATH` (add) | `C:\Program Files\Java\jdk1.8.0_513\bin` |


### 4.2 Maven variables

| Variable | Value |
|---|---|
| `M2_HOME` | `C:\Users\Madhukiran\Desktop\BATCH18-D\apache-maven-3.10.2-bin\apache-maven-3.10.2` |
| `PATH` (add) | `C:\Users\Madhukiran\Desktop\BATCH18-D\apache-maven-3.10.2-bin\apache-maven-3.10.2\bin` |

- Open a new Command Prompt after saving the variables.

**Verify:**

```text
java -version
mvn -version
```

**Sample output:**

```text
java version "1.8.0_513"
Apache Maven 3.10.2
Maven home: C:\Users\Madhukiran\Desktop\BATCH18-D\apache-maven-3.10.2-bin\apache-maven-3.10.2
```

- Versions and paths depend on your machine.

---

## 5. Practice: Build a Project with Maven

We clone the mindcircuit18d project and build it into a WAR file.

### 5.1 Create a folder and clone the repo

```bash
mkdir mvn_practice_b18d
cd mvn_practice_b18d/
git clone https://github.com/devopstraininghub/mindcircuit18d.git
```

**Sample output:**

```text
Cloning into 'mindcircuit18d'...
remote: Enumerating objects: 45, done.
Receiving objects: 100% (45/45), done.
```

- Object counts depend on the repository.

### 5.2 Look inside the project

```bash
cd mindcircuit18d/
ll
ll src/
cat pom.xml
```

**Sample output (shortened):**

```text
total 8
-rw-r--r--. 1 ec2-user ec2-user 1500 Dec  9 10:00 pom.xml
drwxr-xr-x. 3 ec2-user ec2-user   18 Dec  9 10:00 src
```

- `src/` holds the source code.
- `pom.xml` tells Maven how to build the project.

### 5.3 Check Java and Maven

```bash
java -version
mvn -version
```

### 5.4 Build the project

```bash
mvn clean install
```

**Sample output (shortened):**

```text
[INFO] Building mindcircuit18d 24.2.0
[INFO] --- maven-compiler-plugin:compile ---
[INFO] --- maven-surefire-plugin:test ---
[INFO] --- maven-war-plugin:war ---
[INFO] Building war: /home/ec2-user/mvn_practice_b18d/mindcircuit18d/target/devops-24.2.0.war
[INFO] BUILD SUCCESS
```

- Plugin names, paths, and timings depend on your project and server.

### 5.5 Check the output

```bash
cd target/
ll
```

**Sample output:**

```text
devops-24.2.0.war
```

- `devops-24.2.0.war` is the build artifact.
- The next step is to deploy this WAR to Tomcat.

---

## 6. Maven Commands

| Command | What it does |
|---|---|
| `mvn clean` | Deletes the previous build output (normally the `target` folder) |
| `mvn compile` | Compiles the Java source code |
| `mvn test` | Runs the unit tests |
| `mvn package` | Creates the JAR or WAR package |
| `mvn install` | Installs the artifact into the local Maven repository |
| `mvn clean package` | Cleans, then creates the package |
| `mvn clean install` | Cleans, builds, tests, packages, and installs |

**Example:**

```bash
mvn clean package
```

**Sample output (shortened):**

```text
[INFO] --- maven-clean-plugin:clean ---
[INFO] --- maven-war-plugin:war ---
[INFO] BUILD SUCCESS
```

---

## 7. Other Build Tools

| Tool | Build file |
|---|---|
| Maven | `pom.xml` |
| Apache Ant | `build.xml` |
| Gradle | `build.gradle` |

---

## 8. Easy memory trick

- **Maven = the factory manager for Java.** It orders the parts, builds, tests, and boxes the product.
- **`pom.xml` = the instruction sheet** Maven reads first.
- **clean, compile, test, package, install:** the build goes in this order.
- **WAR = the box** you ship to Tomcat.

---

## 9. Quick Recap Table

| Item | Key point |
|---|---|
| Maven | Build and project management tool for Java |
| Introduced by | Apache |
| License | Open source |
| Needs | `pom.xml` and a JDK |
| Install on Amazon Linux | `yum install java-21-amazon-corretto -y`, `yum install maven -y` |
| Install on Windows | Install Java, then Maven, then set `JAVA_HOME`, `M2_HOME`, and `PATH` |
| Build command | `mvn clean install` |
| Output folder | `target/` |
| Output file | `devops-24.2.0.war` |
| Next step | Deploy the WAR to Tomcat |
