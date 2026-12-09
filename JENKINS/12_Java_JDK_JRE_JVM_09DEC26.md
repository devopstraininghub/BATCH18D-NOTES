# Java, JDK, JRE, JVM, and JAVA_HOME

**Topic:** What Java is, how it works, the difference between JDK, JRE, and JVM, and how to set up Java for DevOps tools

Friends, earlier today we installed Maven and built a WAR file. Maven needs Java to do that work. So now we learn Java basics from a DevOps point of view: how Java runs, what JDK, JRE, and JVM mean, and how to configure `JAVA_HOME` and `PATH`.

---

## 1. What Is Java?

- Java is a high-level, object-oriented programming language.
- Java was created at Sun Microsystems.
- Java is open source and is now maintained with Oracle.
- Java is platform-independent.
- A Java application can run on Windows, Linux, and macOS, if a compatible Java runtime exists.
- The famous concept is "Write Once, Run Anywhere" (WORA).

**Java is used to develop:**

| # | Type of software |
|---|---|
| 1 | Web applications |
| 2 | Enterprise applications |
| 3 | Banking applications |
| 4 | Microservices |
| 5 | Android applications |
| 6 | Backend services |

**WORA example:**

- A developer writes Java code on Windows.
- The code is compiled into bytecode.
- The same bytecode runs on a Linux server with a compatible JVM.

---

## 2. Evolution of Java

| Year | Event |
|---|---|
| 1991 | Java project started at Sun Microsystems |
| 1995 | Java officially introduced |
| 1996 | JDK 1.0 released |
| 1998 | Java 2 introduced |
| 2004 | Java 5 brought major language improvements |
| 2006 | Java 6 released |
| 2011 | Java 7 released |
| 2014 | Java 8 released (very popular LTS-era release) |
| 2017 | Java 9 introduced the module system |
| 2018 | Java 11 released (LTS) |
| 2021 | Java 17 released (LTS) |
| 2023 | Java 21 released (LTS) |
| 2025 | Java 25 released (LTS) |

- Java follows a regular feature-release cycle.
- Some releases are Long-Term Support (LTS) releases.
- LTS releases get extended support and updates under the vendor's support policy.
- Important LTS versions are Java 8, 11, 17, 21, and 25.
- Always check which Java version the application needs before you install Java on Jenkins, Tomcat, or an application server.

---

## 3. How Java Works

```text
Developer writes Java code
          |
          v
      Hello.java
          |
          v
 Java Compiler (javac)
          |
          v
      Hello.class
       (Bytecode)
          |
          v
         JVM
          |
          v
   Operating System
          |
          v
       Output
```

**Example: `Hello.java`**

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello DevOps");
    }
}
```

**Compile:**

```bash
javac Hello.java
```

**Run:**

```bash
java Hello
```

**Sample output:**

```text
Hello DevOps
```

| Item | Meaning |
|---|---|
| `.java` | Java source code |
| `javac` | Java compiler |
| `.class` | Compiled bytecode |
| `java` | Command that launches Java applications |
| JVM | Executes the Java bytecode |

---

## 4. What Is JVM?

- JVM stands for Java Virtual Machine.
- It executes Java bytecode.

**Main jobs of the JVM:**

| # | Job |
|---|---|
| 1 | Loads Java classes |
| 2 | Executes bytecode |
| 3 | Manages memory |
| 4 | Performs garbage collection |
| 5 | Provides runtime support |

- Bytecode does not depend on Windows or Linux.
- A compatible JVM on each operating system executes that bytecode.
- The same `Hello.class` can run on a Windows JVM, a Linux JVM, and a macOS JVM.

---

## 5. What Is JRE?

- JRE stands for Java Runtime Environment.
- It provides the runtime components needed to run Java applications.

**Traditionally it includes:**

| # | Component |
|---|---|
| 1 | JVM |
| 2 | Java libraries |
| 3 | Runtime supporting components |

- If you only need to run an existing Java application, you need a compatible Java runtime.

---

## 6. What Is JDK?

- JDK stands for Java Development Kit.
- It is used to develop, compile, debug, and run Java applications.

**It includes:**

| # | Component |
|---|---|
| 1 | Java compiler (`javac`) |
| 2 | Java launcher (`java`) |
| 3 | Development tools |
| 4 | Java libraries |
| 5 | Runtime components |

- A Java developer needs the JDK to compile Java code.

---

## 7. JDK vs JRE vs JVM

```text
JDK
 |-- Development tools
 |-- Compiler (javac)
 |-- Runtime components
       |-- JVM
       |-- Java libraries
```

| Component | Purpose |
|---|---|
| JDK | Develop, compile, and run Java applications |
| JRE | Traditional runtime environment for Java applications |
| JVM | Executes Java bytecode |

- JDK = Development.
- JRE = Runtime environment.
- JVM = Execution engine.
- Code flow: Java code, compile, classes, run.
- JDK = `javac` + JRE.

**Modern Java note:**

- With Java 11 and later, do not assume a separate JRE installer exists.
- The JDK contains the tools and runtime needed for normal development and execution.
- Custom runtime images can be created with tools such as `jlink`.

---

## 8. What Is JAVA_HOME?

- `JAVA_HOME` is an environment variable.
- It points to the main directory where the JDK is installed.

**Example:**

```text
C:\Program Files\Java\jdk1.8.0_513
```

**Inside that directory:**

```text
jdk1.8.0_513
  |-- bin
  |    |-- java.exe
  |    |-- javac.exe
  |-- lib
  |-- conf
```

**Why we configure JAVA_HOME:**

| # | Reason |
|---|---|
| 1 | Helps applications identify the Java installation |
| 2 | Used by Maven |
| 3 | Used by Jenkins |
| 4 | Used by Tomcat and other Java-based tools |
| 5 | Helps scripts locate Java |

`JAVA_HOME` must point to the JDK root directory, not the `bin` directory.

| | Value |
|---|---|
| Correct | `JAVA_HOME=C:\Program Files\Java\jdk1.8.0_513` |
| Incorrect | `JAVA_HOME=C:\Program Files\Java\jdk1.8.0_513\bin` |

---

## 9. What Is PATH?

- `PATH` is another environment variable.
- It holds the directories where Windows searches for executable commands.
- For Java, add this entry to `PATH`:

```text
%JAVA_HOME%\bin
```

- When you run `java -version`, Windows searches the `PATH` directories to find `java.exe`.
- If the Java `bin` directory is not in `PATH`, you see this error:

```text
'java' is not recognized as an internal or external command.
```

| Variable | Meaning |
|---|---|
| `JAVA_HOME` | Where Java is installed |
| `PATH` | Where the system searches for commands |

---

## 10. Install Java on a Windows Server

### 10.1 Step 1: Download the JDK

1. Open the official Java download page: `https://www.oracle.com/java/technologies/downloads/`
2. Choose the JDK version you need, for example JDK 21 or JDK 25.
3. Select **Windows x64 Installer (.exe)**.

- Choose the Java version supported by your application, Jenkins, Maven, and other tools.

### 10.2 Step 2: Install the JDK

1. Log in to the Windows Server.
2. Run the downloaded `.exe` installer.
3. Follow the installation wizard.
4. Complete the installation.

- Example install location: `C:\Program Files\Java\jdk1.8.0_513`
- Your directory can differ with the installer and version.

### 10.3 Step 3: Configure JAVA_HOME

1. Open the Start Menu.
2. Search for **Environment Variables**.
3. Select **Edit the system environment variables**.
4. Click **Environment Variables**.
5. Under **System variables**, click **New**.

| Field | Value |
|---|---|
| Variable name | `JAVA_HOME` |
| Variable value | `C:\Program Files\Java\jdk1.8.0_513` |

6. Click **OK**.

### 10.4 Step 4: Configure PATH

1. Under **System variables**, select **Path**.
2. Click **Edit**.
3. Click **New**.
4. Add `%JAVA_HOME%\bin`.
5. Click **OK** on all windows.

### 10.5 Step 5: Verify

Open a new Command Prompt (CMD) and run:

```text
java -version
javac -version
echo %JAVA_HOME%
where java
where javac
```

**Sample output:**

```text
java version "1.8.0_513"
javac 1.8.0_513
C:\Program Files\Java\jdk1.8.0_513
C:\Program Files\Java\jdk1.8.0_513\bin\java.exe
C:\Program Files\Java\jdk1.8.0_513\bin\javac.exe
```

- Versions and paths depend on your server.
- If the version and the location are correct, Java is configured.

---

## 11. Install Java with the Windows Command Line

- You can use Windows Package Manager (`winget`) if it is available and permitted on your server.

```text
winget search EclipseAdoptium.Temurin.21.JDK
winget install EclipseAdoptium.Temurin.21.JDK
```

**Sample output (shortened):**

```text
Found Eclipse Temurin JDK with Hotspot 21 [EclipseAdoptium.Temurin.21.JDK]
Successfully installed
```

- Package IDs and availability can change.
- Use the search result and your organization's approved software source.
- Verify after installing:

```text
java -version
javac -version
```

- On production servers, follow your organization's approved installation and patching process.

---

## 12. Check the Java Version

| Command | Purpose |
|---|---|
| `java -version` | Checks the Java runtime version that the command line selects |
| `javac -version` | Checks the Java compiler version |
| `echo %JAVA_HOME%` | Shows `JAVA_HOME` in Windows CMD |
| `where java` | Shows which `java.exe` Windows finds through `PATH` |
| `where javac` | Shows which `javac.exe` Windows finds through `PATH` |

---

## 13. Java in DevOps: Real-Time Scenario

- A company has a Java-based web application.
- A developer pushes code to GitHub.
- The Jenkins pipeline starts.
- Jenkins uses Maven to build the application.
- Maven uses the JDK to compile the Java code.
- After a successful build, Maven generates a WAR file.
- Jenkins deploys the WAR file to Tomcat.

```text
Developer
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
  JDK
    |
    v
 WAR Artifact
    |
    v
 Tomcat
    |
    v
Application available to users
```

**What a DevOps engineer configures:**

| # | Task |
|---|---|
| 1 | Install the correct JDK |
| 2 | Configure `JAVA_HOME` |
| 3 | Configure `PATH` |
| 4 | Install Maven |
| 5 | Configure Maven to use the correct Java version |
| 6 | Configure Jenkins tools and environment |
| 7 | Build the application |
| 8 | Deploy the generated artifact |

---

## 14. Common Java Issues in DevOps

| # | Issue | Reason | Solution |
|---|---|---|---|
| 1 | `'java' is not recognized` | The Java `bin` directory is missing from `PATH`, or `PATH` is wrong | Set `JAVA_HOME=C:\Program Files\Java\jdk1.8.0_513` and add `%JAVA_HOME%\bin` to `PATH` |
| 2 | `JAVA_HOME` is not defined correctly | `JAVA_HOME` points to the wrong directory | Set `JAVA_HOME` to the JDK root directory |
| 3 | Maven build fails with a Java version error | The project needs a different Java version from the one Maven uses | Run `java -version` and `mvn -version`, then configure the required JDK for Maven |
| 4 | A Jenkins build works on one machine but fails on another | Different Java versions, Maven versions, environment variables, dependencies, or OS configuration | Keep tool versions and build environments consistent |
| 5 | `Unsupported class file major version` | The Java runtime is older than the Java version used to compile the application | Use a compatible runtime, or compile for the required target Java version |

**Check for issue 3:**

```text
java -version
mvn -version
```

**Sample output:**

```text
openjdk version "21.0.x"
Apache Maven 3.x.x
Java version: 21.0.x
```

- Compare the Java version in both outputs.
- Versions depend on your machine.

---

## 15. Important Java Terms

| Term | Meaning |
|---|---|
| JDK | Java Development Kit |
| JRE | Java Runtime Environment |
| JVM | Java Virtual Machine, executes Java bytecode |
| JAR | Java Archive |
| WAR | Web Application Archive |
| `javac` | Java compiler |
| `java` | Java application launcher |
| `JAVA_HOME` | Java installation directory |
| `PATH` | Command search locations |
| Maven | Java build automation tool |
| Bytecode | Compiled Java code |
| JIT | Just-In-Time compiler |
| GC | Garbage Collection |

---

## 16. Easy memory trick

- **JDK = DEVELOP Java.**
- **JRE = RUN Java** (the traditional runtime package).
- **JVM = EXECUTE bytecode.**
- **`JAVA_HOME` = where Java lives.**
- **`PATH` = where the system looks for commands.**
- **Maven = BUILD the Java application.**
- **JAR and WAR = the packaged application.**
- **Jenkins = AUTOMATE build and deployment.**

---

## 17. Quick Recap Table

| Item | Key point |
|---|---|
| Java | High-level, object-oriented, platform-independent language |
| WORA | Write Once, Run Anywhere |
| LTS versions | 8, 11, 17, 21, 25 |
| Flow | `.java`, `javac`, `.class`, JVM |
| JVM | Executes bytecode |
| JRE | Runtime environment |
| JDK | `javac` + JRE + development tools |
| `JAVA_HOME` | JDK root directory, not `bin` |
| `PATH` entry | `%JAVA_HOME%\bin` |
| Verify | `java -version`, `javac -version`, `where java` |
| JAR vs WAR | JAR is a library or application. WAR is a web application. |
