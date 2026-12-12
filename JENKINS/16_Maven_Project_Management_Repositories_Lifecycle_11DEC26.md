# Maven as a Project Management Tool: Repositories and Lifecycle

**Topic:** Why Maven is also a project management tool, the project structure, archetypes, repositories, dependencies, and the build lifecycle

Friends, in the last class we installed a custom Java and built the game-of-life project. We called Maven a build tool and a project management tool. Today we see why it is also a project management tool.

---

## 1. Maven Is Also a Project Management Tool. How?

- Maven gives every project the same directory structure.
- Maven can generate a new project skeleton (template).
- Maven keeps project details in one file, `pom.xml`.
- Maven downloads the libraries (dependencies) the project needs.
- Maven stores the libraries in repositories.
- Maven follows a fixed build lifecycle.

| Tool | Build tool | Project management tool |
|---|---|---|
| Maven | Yes | Yes |
| Ant | Yes | No |
| Gradle | Yes | No |

- Ant and Gradle are only build tools.

---

## 2. Project Directory Structure

```text
myapp/
  |-- pom.xml
  |-- src/
  |    |-- main/
  |    |    |-- java/        (application source code)
  |    |    |-- resources/   (config files)
  |    |    |-- webapp/      (web files, for WAR projects)
  |    |-- test/
  |         |-- java/        (test code)
  |-- target/                (build output, created by Maven)
```

| Folder or file | Purpose |
|---|---|
| `pom.xml` | Project details, dependencies, and build settings |
| `src/main/java` | Application source code |
| `src/main/resources` | Config and property files |
| `src/main/webapp` | Web pages for a WAR project |
| `src/test/java` | Unit test code |
| `target/` | Build output, such as the JAR or WAR |

- Every Maven project follows the same layout.
- A new developer can open any Maven project and find things quickly.

---

## 3. What Is pom.xml?

- POM means Project Object Model.
- `pom.xml` is the main configuration file of a Maven project.
- It sits in the root folder of the project.
- Maven reads it before it does anything.
- Without `pom.xml`, Maven cannot build the project.

**A simple `pom.xml`:**

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.mindcircuit</groupId>
    <artifactId>myapp</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>

    <dependencies>
        <!-- libraries go here -->
    </dependencies>

    <build>
        <finalName>myapp</finalName>
    </build>
</project>
```

| Tag | Meaning |
|---|---|
| `modelVersion` | The POM format version |
| `groupId` | The company or group name |
| `artifactId` | The project name |
| `version` | The project version |
| `packaging` | The output type, such as `jar` or `war` |
| `properties` | Values such as the Java version |
| `dependencies` | The libraries the project needs |
| `build` | Build settings and plugins |
| `distributionManagement` | The remote repo used by `mvn deploy` |

- `SNAPSHOT` in a version means it is still under development.

**Check the file:**

```bash
mvn validate
```

**Sample output (shortened):**

```text
[INFO] Building myapp 1.0-SNAPSHOT
[INFO] BUILD SUCCESS
```

---

## 4. Who Creates and Edits pom.xml in Real Time?

| Person | What they do with `pom.xml` |
|---|---|
| Developer, tech lead, or architect | Creates it when the project starts |
| Developers | Edit it most of the time: libraries, versions, plugins |
| DevOps engineer | Reads it to build the project |
| DevOps engineer | Edits build and release settings, together with the developers |

- It is created once, with `mvn archetype:generate`, an IDE, or a tool such as Spring Initializr.
- It is stored in Git with the source code.
- A DevOps engineer usually does not change application libraries alone.

**When is it edited?**

| # | When | What changes |
|---|---|---|
| 1 | A new library is needed | Add a `dependency` |
| 2 | A library has a bug or security problem | Change its `version` |
| 3 | A new release is made | Change the project `version` |
| 4 | The Java version changes | Change the compiler properties |
| 5 | The output type changes | Change `packaging` |
| 6 | A new build step is needed | Add a plugin under `build` |
| 7 | Artifacts must go to a company repository | Add `distributionManagement` |

**How is a change made?**

1. Create a new Git branch.
2. Edit `pom.xml`.
3. Run `mvn clean package`.
4. Commit and push.
5. Raise a pull request for review.
6. Let Jenkins build it.

---

## 5. Generate a New Project Skeleton

```bash
mvn archetype:generate
```

- `archetype` means a project template.
- Maven asks you to choose a template and enter project details.
- It then creates the folder structure for you.

**Run it without questions:**

```bash
mvn archetype:generate -DgroupId=com.mindcircuit -DartifactId=myapp -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

| Option | Meaning |
|---|---|
| `-DgroupId` | The group or company name |
| `-DartifactId` | The project name |
| `-DarchetypeArtifactId` | The template to use |
| `-DinteractiveMode=false` | Do not ask questions |

**Sample output (shortened):**

```text
[INFO] Generating project in Batch mode
[INFO] Project created from Archetype in dir: /home/ec2-user/myapp
[INFO] BUILD SUCCESS
```

**Check the result:**

```bash
cd myapp/
ll
```

**Sample output:**

```text
pom.xml  src
```

- Paths, versions, and timings depend on your server.

---

## 6. Maven Repositories

A repository is a store of libraries and build artifacts.

| Repository | Where it is | Purpose |
|---|---|---|
| Local repo | Your machine, in the user home `.m2` folder | Stores downloaded libraries and your own builds |
| Central repo | `https://repo.maven.apache.org/maven2/` | The public Maven repository |
| Remote repo | `https://<your-repo-server>/` | A company or private repository |

**Local repo locations:**

| System | Path |
|---|---|
| Windows | `C:\Users\<user>\.m2` |
| Linux, `ec2-user` | `/home/ec2-user/.m2` |
| Linux, `root` | `/root/.m2` |

**Check the local repo:**

```bash
ls ~/.m2/repository
```

**Sample output:**

```text
junit  org  com  javax
```

- Folder names depend on the projects you built.

**How Maven finds a library:**

1. Maven checks the local repo first.
2. If it is missing, Maven downloads it from the central repo, or from a remote repo if one is set.
3. Maven saves it in the local repo for the next build.

---

## 7. Maven Dependencies

- A dependency is a Java library that your project needs.
- You list dependencies in `pom.xml`.
- Maven downloads them for you.

```xml
<dependencies>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

| Tag | Meaning |
|---|---|
| `groupId` | The group that owns the library |
| `artifactId` | The library name |
| `version` | The library version |
| `scope` | Where it is used, such as `test` |

**Sample output when Maven downloads it:**

```text
Downloading from central: https://repo.maven.apache.org/maven2/junit/junit/4.13.2/junit-4.13.2.jar
Downloaded from central: .../junit-4.13.2.jar (384 kB at 1.2 MB/s)
```

- Sizes and speed depend on your network.
- On the next build, Maven uses the copy in the local repo.

---

## 8. Dependency Issues: When Do They Come and What to Do?

**When do they come?**

- A new library is added to `pom.xml`.
- A library version is upgraded.
- The project is built for the first time on a new machine or Jenkins server.
- The server cannot reach the repository.
- The Java version changes.

| # | Issue | Common reason | What to do |
|---|---|---|---|
| 1 | `Could not resolve dependencies` | Wrong `groupId`, `artifactId`, or `version` | Check the values on Maven Central and fix `pom.xml` |
| 2 | `Could not transfer artifact` | No internet, firewall, or proxy | Check the network, set the proxy in `settings.xml` |
| 3 | A failed download stays failed | Maven remembered the failure in the local repo | Run `mvn clean install -U`, or delete that library folder in `.m2` |
| 4 | `401 Unauthorized` | Wrong login for the remote repo | Fix the server login in `settings.xml` |
| 5 | Library is not found anywhere | It is a company or private library | Add the company repo, or ask the team that owns it |
| 6 | `NoSuchMethodError` or `ClassNotFoundException` | Two libraries need different versions of the same library | Check the dependency tree, then fix the version |
| 7 | `package does not exist` | The dependency is missing or has the wrong `scope` | Add the dependency or correct the `scope` |

### 8.1 Steps to Troubleshoot

1. Read the first `[ERROR]` line.
2. Note the library name and version.
3. Check the dependency in `pom.xml`.
4. Check the network and the repository.
5. Update and build again.
6. If it is a version clash, tell the developers and fix it together.

**Force Maven to check the repository again:**

```bash
mvn clean install -U
```

**Sample output when it fails:**

```text
[ERROR] Failed to execute goal on project myapp: Could not resolve dependencies
[ERROR] Could not find artifact junit:junit:jar:4.99 in central
[INFO] BUILD FAILURE
```

**Delete one broken library from the local repo:**

```bash
rm -rf ~/.m2/repository/junit/junit
mvn clean install
```

**Sample output (shortened):**

```text
Downloading from central: https://repo.maven.apache.org/maven2/junit/junit/...
[INFO] BUILD SUCCESS
```

- Delete only the broken library folder, not the whole `.m2` folder.

### 8.2 Find Version Clashes

```bash
mvn dependency:tree
```

**Sample output (shortened):**

```text
[INFO] com.mindcircuit:myapp:war:1.0-SNAPSHOT
[INFO] \- junit:junit:jar:4.13.2:test
[INFO]    \- org.hamcrest:hamcrest-core:jar:1.3:test
```

- The tree shows which library brought in another library.
- Those indirect libraries are called transitive dependencies.

**Remove an unwanted transitive library:**

```xml
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.2</version>
    <exclusions>
        <exclusion>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

**Sample output of `mvn dependency:tree` after the change:**

```text
[INFO] com.mindcircuit:myapp:war:1.0-SNAPSHOT
[INFO] \- junit:junit:jar:4.13.2:test
```

- This only shows the syntax. Exclude a library only when you are sure it is not needed.

---

## 9. Maven Lifecycle

- A lifecycle is a fixed order of build phases.
- When you run a phase, Maven runs all the phases before it.

| # | Phase | What it does |
|---|---|---|
| 1 | `validate` | Checks the project is correct |
| 2 | `compile` | Compiles the source code |
| 3 | `test` | Runs the unit tests |
| 4 | `package` | Creates the JAR or WAR |
| 5 | `integration-test` | Runs tests that check the parts working together |
| 6 | `verify` | Runs checks on the package |
| 7 | `install` | Copies the package to the local repo |
| 8 | `deploy` | Copies the package to a remote repo |

- `clean` is a separate lifecycle. It deletes the `target/` folder.
- Reference: [Maven lifecycle post on LinkedIn](https://lnkd.in/p/dCphejyu)

### 9.1 Common Commands

| Command | What it does |
|---|---|
| `mvn clean install` | Cleans, then runs up to `install` (the local repo) |
| `mvn clean package` | Cleans, then runs up to `package` |
| `mvn clean deploy` | Cleans, then runs up to `deploy` (the remote repo) |

```bash
mvn clean package
```

**Sample output (shortened):**

```text
[INFO] --- maven-clean-plugin:clean ---
[INFO] --- maven-compiler-plugin:compile ---
[INFO] --- maven-surefire-plugin:test ---
[INFO] --- maven-jar-plugin:jar ---
[INFO] BUILD SUCCESS
```

- Plugin names depend on your project.
- `package` stops before `install`, so nothing is copied to `~/.m2`.
- `deploy` needs a remote repo, set in `pom.xml` and `settings.xml`.

---

## 10. Easy memory trick

- **Maven = a tool that manages the whole project, not only the build.**
- **Repos:** Local (your machine), Central (public), Remote (company).
- **Local first, then central.**
- **Lifecycle:** validate, compile, test, package, integration-test, verify, install, deploy.
- **`install` = to my machine. `deploy` = to the remote repo.**
- **`pom.xml` = the project's ID card and shopping list.**
- **Dependency error: read, check `pom.xml`, check the repo, update.**

---

## 11. Quick Recap Table

| Item | Key point |
|---|---|
| Maven | Build tool and project management tool |
| Ant and Gradle | Only build tools |
| Project file | `pom.xml` |
| Who creates `pom.xml` | Developer, tech lead, or architect |
| When it is edited | New library, new version, Java or packaging change, release |
| Dependency check | `mvn dependency:tree`, `mvn clean install -U` |
| New skeleton | `mvn archetype:generate` |
| Source folder | `src/main/java` |
| Build output | `target/` |
| Local repo | `~/.m2` |
| Central repo | `https://repo.maven.apache.org/maven2/` |
| Remote repo | A company or private repository |
| Dependencies | Libraries listed in `pom.xml` |
| Lifecycle | validate, compile, test, package, integration-test, verify, install, deploy |
| Commands | `mvn clean install`, `mvn clean package`, `mvn clean deploy` |
