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

## 3. Generate a New Project Skeleton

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

## 4. Maven Repositories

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

## 5. Maven Dependencies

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

## 6. Maven Lifecycle

- A lifecycle is a fixed order of build phases.
- When you run a phase, Maven runs all the phases before it.

| # | Phase | What it does |
|---|---|---|
| 1 | `validate` | Checks the project is correct |
| 2 | `compile` | Compiles the source code |
| 3 | `test` | Runs the unit tests |
| 4 | `package` | Creates the JAR or WAR |
| 5 | `verify` | Runs checks on the package |
| 6 | `install` | Copies the package to the local repo |
| 7 | `deploy` | Copies the package to a remote repo |

- `clean` is a separate lifecycle. It deletes the `target/` folder.
- Reference: [Maven lifecycle article on LinkedIn](https://lnkd.in/p/dCphejyu)

### 6.1 Common Commands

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

## 7. Easy memory trick

- **Maven = a tool that manages the whole project, not only the build.**
- **Repos:** Local (your machine), Central (public), Remote (company).
- **Local first, then central.**
- **Lifecycle:** validate, compile, test, package, verify, install, deploy.
- **`install` = to my machine. `deploy` = to the remote repo.**

---

## 8. Quick Recap Table

| Item | Key point |
|---|---|
| Maven | Build tool and project management tool |
| Ant and Gradle | Only build tools |
| Project file | `pom.xml` |
| New skeleton | `mvn archetype:generate` |
| Source folder | `src/main/java` |
| Build output | `target/` |
| Local repo | `~/.m2` |
| Central repo | `https://repo.maven.apache.org/maven2/` |
| Remote repo | A company or private repository |
| Dependencies | Libraries listed in `pom.xml` |
| Lifecycle | validate, compile, test, package, verify, install, deploy |
| Commands | `mvn clean install`, `mvn clean package`, `mvn clean deploy` |
