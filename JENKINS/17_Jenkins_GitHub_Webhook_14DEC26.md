# GitHub Webhook with Jenkins

**Topic:** Triggering a Jenkins build automatically when code is pushed to GitHub

Friends, in the last class we learned how Maven manages a project, its repositories, and its lifecycle. Until now we clicked **Build Now** to start a job. Today GitHub will start the Jenkins build by itself, using a webhook.

---

## 1. What Is a Webhook?

- A webhook is a way for one application to send real-time data to another when an event happens.
- It works with HTTP requests, usually `POST`.

| Part | Example |
|---|---|
| Event | Code is pushed to GitHub |
| Action | GitHub sends data to Jenkins automatically |

---

## 2. Why Use a Webhook?

- To avoid polling (checking again and again).

| Without webhook | With webhook |
|---|---|
| Jenkins keeps asking GitHub, "Any changes?" | GitHub tells Jenkins, "Code pushed!" |

**Benefits:**

| # | Benefit |
|---|---|
| 1 | Real-time trigger |
| 2 | Faster builds |
| 3 | Less resource usage |

---

## 3. Flow: GitHub to Jenkins

```text
Developer pushes code to GitHub
            |
            v
GitHub triggers the webhook
            |
            v
GitHub sends an HTTP POST request
            |
            v
Jenkins receives the request
            |
            v
Jenkins triggers the job build
```

---

## 4. What Is `/github-webhook/`?

- `/github-webhook/` is a special endpoint (URL path).
- The Jenkins GitHub plugin provides it.
- It listens for GitHub events.

```text
http://<JENKINS_SERVER_IP>:8080/github-webhook/
```

**Sample result in GitHub (Recent Deliveries):**

```text
POST /github-webhook/    200 OK
```

**Why must we add it?**

- Jenkins understands GitHub webhook requests only on this endpoint.

**If it is not added:**

| # | Result |
|---|---|
| 1 | Jenkins does not recognize the request |
| 2 | The webhook fails |
| 3 | No build is triggered |

- A normal URL is for general access.
- `/github-webhook/` is the dedicated webhook receiver.
- Keep the `/` at the end.

---

## 5. What Happens Internally?

GitHub sends:

```text
POST /github-webhook/
```

**Jenkins then:**

1. Reads the JSON payload.
2. Identifies the repository.
3. Matches the Jenkins job.
4. Triggers the build.

---

## 6. Webhook Payload

- The payload is the data GitHub sends.
- The format is JSON.

| Data | Meaning |
|---|---|
| Repository name | Which project changed |
| Branch name | Which branch changed |
| Commit ID | Which commit was pushed |
| Author | Who pushed |

**Sample payload (shortened):**

```json
{
  "ref": "refs/heads/main",
  "after": "abc1234",
  "repository": { "name": "mindcircuit18d" },
  "pusher": { "name": "<github-user>" }
}
```

---

## 7. Configure the Webhook

### 7.1 In Jenkins

1. Open the job.
2. Click **Configure**.
3. In **Source Code Management**, give the Git repository URL.
4. In **Build Triggers**, tick **GitHub hook trigger for GITScm polling**.
5. Click **Save**.

### 7.2 In GitHub

1. Open the repository.
2. Click **Settings**.
3. Click **Webhooks**.
4. Click **Add webhook**.
5. Fill in the fields below.
6. Click **Add webhook** again to save.

| Field | Value |
|---|---|
| Payload URL | `http://<JENKINS_SERVER_IP>:8080/github-webhook/` |
| Content type | `application/json` |
| Event | Just the push event |

- GitHub must be able to reach your Jenkins server from the internet.
- Allow the Jenkins port in the server's security group.
- If the server's public IP changes, update the Payload URL.

---

## 8. Test It

```bash
git add .
git commit -m "Test webhook"
git push origin main
```

**Sample output:**

```text
[main abc1234] Test webhook
 1 file changed, 1 insertion(+)
To https://github.com/<github-user>/mindcircuit18d.git
   1a2b3c4..abc1234  main -> main
```

**Sample Jenkins console output:**

```text
Started by GitHub push by <github-user>
```

- Names and commit IDs depend on your repository.

---

## 9. Easy memory trick

- **Polling = Jenkins keeps knocking on the door.**
- **Webhook = GitHub rings the doorbell.**
- **`/github-webhook/` = the doorbell button.** Press the right one, with the `/` at the end.

---

## 10. Quick Recap Table

| Item | Key point |
|---|---|
| Webhook | Sends data when an event happens |
| Method | HTTP `POST` |
| Format | JSON |
| Endpoint | `/github-webhook/` |
| Jenkins setting | GitHub hook trigger for GITScm polling |
| GitHub setting | Settings, Webhooks, Add webhook |
| Content type | `application/json` |
| Event | Push |
| Benefit | Real-time, faster builds, less resource usage |
