# Tomcat ROOT Deployment

**Topic:** Running your application at the root URL of Apache Tomcat

Friends, earlier we deployed a WAR file to Tomcat and opened it with a context path in the URL. Today we run the application directly at `/`, by deploying it as the ROOT application.

---

## 1. What Is the ROOT Application?

- `ROOT` is the default application in Tomcat.
- Its location is `webapps/ROOT/`.
- It opens at the root URL.

```text
http://localhost:8080/
```

**Sample view:**

```text
Apache Tomcat welcome page
```

- Use your own Tomcat port if you changed it from 8080.

---

## 2. Normal WAR Deployment

- If you place `app.war` in `webapps/`, it runs under its own name.

| WAR file | URL |
|---|---|
| `app.war` | `http://localhost:8080/app` |
| `ROOT.war` | `http://localhost:8080/` |

---

## 3. Deploy an Application as ROOT

1. Rename the WAR file to `ROOT.war`.
2. Copy it into `tomcat/webapps/`.

```bash
mv app.war ROOT.war
cp ROOT.war /opt/apache-tomcat-9.0.124/webapps/
ls /opt/apache-tomcat-9.0.124/webapps/
```

**Sample output:**

```text
ROOT  ROOT.war  docs  examples  host-manager  manager
```

- The folder name depends on your Tomcat version and install location.
- The name `ROOT` must be in capital letters.

---

## 4. What Happens Internally?

**With `autoDeploy="true"`, Tomcat:**

| # | Action |
|---|---|
| 1 | Detects `ROOT.war` |
| 2 | Stops the existing ROOT application |
| 3 | Deletes the old `ROOT/` folder |
| 4 | Extracts `ROOT.war` |
| 5 | Creates a new `ROOT/` |
| 6 | Deploys your application at `/` |

- You do not need to delete `ROOT` by hand.
- Tomcat handles the replacement automatically.

---

## 5. Real-Time Practice (Production)

### 5.1 Common method

1. Copy `ROOT.war` into `webapps/`.
2. Tomcat deploys it automatically.

```bash
cp ROOT.war /opt/apache-tomcat-9.0.124/webapps/
tail -n 3 /opt/apache-tomcat-9.0.124/logs/catalina.out
```

**Sample output (shortened):**

```text
Deploying web application archive [.../webapps/ROOT.war]
Deployment of web application archive [.../webapps/ROOT.war] has finished
```

### 5.2 Clean deployment

1. Stop Tomcat.
2. Delete the old `webapps/ROOT/` and `webapps/ROOT.war`.
3. Copy the new `ROOT.war`.
4. Start Tomcat.

```bash
cd /opt/apache-tomcat-9.0.124
./bin/shutdown.sh
rm -rf webapps/ROOT webapps/ROOT.war
cp /tmp/ROOT.war webapps/
./bin/startup.sh
```

**Sample output (shortened):**

```text
Using CATALINA_BASE:   /opt/apache-tomcat-9.0.124
Tomcat started.
```

- Check the path carefully before you run `rm -rf`.

---

## 6. Configuration in `server.xml`

```xml
<Host name="localhost" appBase="webapps"
      unpackWARs="true" autoDeploy="true">
```

**Sample log line when auto deploy picks up a WAR:**

```text
Deploying web application archive [.../webapps/ROOT.war]
```

| Setting | Meaning |
|---|---|
| `autoDeploy` | Enables hot deployment, with no restart |
| `unpackWARs` | Extracts the WAR into a folder |

---

## 7. Easy memory trick

- **ROOT = the front door of Tomcat.**
- **`app.war` opens at `/app`. `ROOT.war` opens at `/`.**
- **Rename, copy, done.**

---

## 8. Quick Recap Table

| Item | Key point |
|---|---|
| ROOT | Default application in Tomcat |
| Location | `webapps/ROOT/` |
| URL | `http://localhost:8080/` |
| Deploy as ROOT | Rename to `ROOT.war`, copy to `webapps/` |
| Manual delete | Not needed in most cases |
| Clean deployment | Stop, delete old files, copy, start |
| `autoDeploy` | Hot deployment |
| `unpackWARs` | Extracts the WAR |
