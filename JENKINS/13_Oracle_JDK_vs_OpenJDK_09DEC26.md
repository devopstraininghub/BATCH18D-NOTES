# Oracle JDK vs OpenJDK

**Topic:** The difference between Oracle JDK and OpenJDK, the common OpenJDK distributions, and which one to pick for DevOps

Friends, in the last part we learned JDK, JRE, JVM, and `JAVA_HOME`. When you download a JDK, you face a choice: Oracle JDK or OpenJDK. Today we learn the difference and how to choose.

---

## 1. What Is Oracle JDK?

- Oracle JDK is Java software distributed and maintained by Oracle.
- Website: `https://www.oracle.com/java/`
- Examples: Oracle JDK 21, Oracle JDK 25.

**It is used for:**

| # | Use |
|---|---|
| 1 | Developing Java applications |
| 2 | Running Java applications |
| 3 | Enterprise application development |
| 4 | Production application environments |

---

## 2. What Is OpenJDK?

- OpenJDK stands for Open Java Development Kit.
- It is an open-source implementation of the Java Platform.
- It is developed through a community process with Oracle, other organizations, and contributors.
- Website: `https://openjdk.org/`
- Examples: OpenJDK 21, OpenJDK 25.

**It is used for:**

| # | Use |
|---|---|
| 1 | Developing Java applications |
| 2 | Running Java applications |
| 3 | Building enterprise applications |
| 4 | Running Java applications on Linux and Windows servers |

---

## 3. Main Difference

**Oracle JDK:**

- Distributed by Oracle.
- Has Oracle-specific licensing terms.
- Oracle provides commercial support options.
- Provides Oracle-specific builds and distribution features.

**OpenJDK:**

- Open-source Java implementation.
- Released under GPLv2 with Classpath Exception.
- Builds are available from different vendors.
- Support and updates depend on the vendor you select.

- Oracle JDK and OpenJDK are designed to be highly compatible.
- For the same Java release, their core functionality is generally very similar.
- They are not necessarily identical in every build or feature.

---

## 4. Comparison Table

| Feature | Oracle JDK | OpenJDK |
|---|---|---|
| Owner or distributor | Oracle | Multiple vendors |
| Source | OpenJDK-based | Open-source project |
| License | Depends on release and update | GPLv2 + Classpath Exception |
| Cost | Depends on license and usage | Often free to use under its license |
| Support | Oracle support options | Vendor or community support |
| Updates | Oracle schedule | Vendor schedule |
| Compatibility | Java standard | Java standard |
| Usage | Development and production | Development and production |

- Do not assume every Oracle JDK version is paid.
- Do not assume every Oracle JDK version is free.

**Licensing depends on:**

| # | Factor |
|---|---|
| 1 | Java version |
| 2 | Update release |
| 3 | Distribution |
| 4 | License terms |
| 5 | Type of usage |

---

## 5. Is Oracle Java Free or Paid?

Oracle Java licensing has changed over time.

| Java version | Licensing note |
|---|---|
| Java 8 | Some Oracle JDK updates are subject to Oracle licensing terms |
| Java 11 | Oracle JDK updates are subject to Oracle licensing terms |
| Java 17 | Earlier updates were under free-use terms. Later updates have different terms |
| Java 21 | Earlier updates were under free-use terms. Later updates have different terms |
| Java 25 | Available under Oracle No-Fee Terms and Conditions (NFTC), which permits free use for all users subject to its terms |
| OpenJDK | Oracle OpenJDK builds are released under GPLv2 with Classpath Exception |

- Always verify the license for the exact Java version and update before you use it in a company's production environment.
- Official licensing information: `https://www.oracle.com/java/technologies/javase/jdk-faqs.html`

---

## 6. Why Do Companies Use OpenJDK?

| # | Reason |
|---|---|
| 1 | Open-source licensing |
| 2 | No Oracle JDK subscription is needed under the applicable OpenJDK license |
| 3 | Multiple vendors provide Java distributions |
| 4 | Suitable for development and production |
| 5 | Works with Maven, Jenkins, Tomcat, and Spring Boot |
| 6 | Supports Windows and Linux environments |

**Examples of OpenJDK distributions:**

| Distribution | Provider |
|---|---|
| Eclipse Temurin | Eclipse Adoptium |
| Amazon Corretto | Amazon |
| Red Hat OpenJDK | Red Hat |
| Microsoft Build of OpenJDK | Microsoft |
| Azul Zulu | Azul |

- These are different distributions of OpenJDK.
- Their support periods, update schedules, and licensing details can vary.

---

## 7. What Is Eclipse Temurin?

- Eclipse Temurin is an OpenJDK distribution from the Eclipse Adoptium project.
- Website: `https://adoptium.net/`
- Example: Temurin JDK 21.

**It provides:**

| # | Item |
|---|---|
| 1 | Java Development Kit |
| 2 | Java runtime |
| 3 | Security updates |
| 4 | Windows and Linux builds |

**DevOps use case:** Install Temurin JDK on Jenkins agents to compile Java projects.

---

## 8. What Is Amazon Corretto?

- Amazon Corretto is a no-cost, multiplatform distribution of OpenJDK from Amazon.
- It is commonly used in AWS environments.
- Website: `https://aws.amazon.com/corretto/`
- Example: Amazon Corretto 21.

**It supports:**

| # | Platform |
|---|---|
| 1 | Windows |
| 2 | Linux |
| 3 | macOS |

**DevOps use case:** Install Corretto on AWS EC2 instances to run Java applications.

---

## 9. Check Whether Java Is Oracle or OpenJDK

```bash
java -version
```

**Sample output for Oracle JDK:**

```text
java version "21.0.x"
Java(TM) SE Runtime Environment
Java HotSpot(TM) 64-Bit Server VM
```

**Sample output for OpenJDK:**

```text
openjdk version "21.0.x"
OpenJDK Runtime Environment
OpenJDK 64-Bit Server VM
```

- Output depends on the version and the vendor.
- Do not rely only on `java -version` to find the exact distribution or licensing terms.

**Find the Java executable:**

| System | Command |
|---|---|
| Windows | `where java` |
| Linux | `which java` |

**Inspect the resolved Java executable on Linux:**

```bash
readlink -f "$(which java)"
```

**Sample output (depends on your server):**

```text
/usr/lib/jvm/java-21-amazon-corretto/bin/java
```

---

## 10. Install OpenJDK on a Windows Server

Example: install Eclipse Temurin JDK 21.

1. Open `https://adoptium.net/`.
2. Select these options:

| Option | Value |
|---|---|
| Version | 21 |
| Operating System | Windows |
| Architecture | x64 |
| Package | JDK |

3. Download the Windows installer.
4. Run the installer.
5. Configure `JAVA_HOME`:

```text
JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-21
```

6. Add this to `PATH`:

```text
%JAVA_HOME%\bin
```

7. Open a new CMD and verify:

```text
java -version
javac -version
echo %JAVA_HOME%
where java
```

**Sample output:**

```text
openjdk version "21.0.x" (Temurin)
javac 21.0.x
C:\Program Files\Eclipse Adoptium\jdk-21
C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
```

- Versions and paths depend on your server.

---

## 11. How It Is Used in DevOps

- A company has a Java application.
- A developer pushes code to GitHub.
- Jenkins starts the pipeline.
- Jenkins uses OpenJDK to compile the Java application.
- Maven downloads dependencies and builds the application.
- Maven generates a JAR or WAR file.
- Jenkins deploys the artifact to the application server.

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
 OpenJDK
    |
    v
 Maven
    |
    v
 JAR / WAR
    |
    v
 Tomcat / Application Server
    |
    v
 Application
```

---

## 12. Important DevOps Points

| # | Point |
|---|---|
| 1 | Java applications can generally run on compatible Oracle JDK and OpenJDK implementations |
| 2 | Maven works with both Oracle JDK and OpenJDK |
| 3 | Jenkins can run using supported Java distributions |
| 4 | Tomcat can run using compatible Java distributions |
| 5 | Always check Java version compatibility |
| 6 | Check licensing before you select a Java distribution for production |
| 7 | Standardize Java versions across development, testing, and production |
| 8 | Check the vendor's security update and support policy |

---

## 13. Easy memory trick

- **Oracle JDK = Oracle's Java distribution.**
- **OpenJDK = the open-source Java implementation.**
- **Temurin = the Eclipse Adoptium distribution.**
- **Corretto = the Amazon distribution.**
- **Maven = the Java build tool.**
- **Jenkins = the CI/CD automation tool.**
- **`JAVA_HOME` = the Java installation location.**

---

## 14. Quick Recap Table

| Item | Key point |
|---|---|
| Oracle JDK | Java distributed by Oracle, with Oracle licensing terms |
| OpenJDK | Open-source Java implementation under GPLv2 with Classpath Exception |
| Compatibility | Highly compatible for the same Java release |
| Oracle Java free or paid | Depends on the version, update, and license |
| Java 25 | Oracle JDK 25 is under the No-Fee Terms and Conditions |
| Temurin | OpenJDK distribution from Eclipse Adoptium |
| Corretto | OpenJDK distribution from Amazon, common on AWS EC2 |
| Other distributions | Red Hat OpenJDK, Microsoft Build of OpenJDK, Azul Zulu |
| Identify the distribution | `java -version`, `where java` or `which java` |
| Choose by | Application compatibility, vendor support, security updates, and licensing |
