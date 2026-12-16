# Jenkins Views

**Topic:** What Jenkins views are and why teams use them

Friends, we have created many jobs while learning. As the number of jobs grows, the Jenkins dashboard becomes crowded. Today we learn views, which arrange jobs in groups.

---

## 1. What Are Jenkins Views?

- A view is a tab on the Jenkins dashboard.
- It shows a selected group of jobs.
- The default view is **All**, which shows every job.
- A view does not copy or move jobs. It only filters what you see.

---

## 2. Why Use Views in Real Time?

| # | Reason |
|---|---|
| 1 | A real Jenkins server can have hundreds of jobs |
| 2 | Each team can see only its own jobs |
| 3 | Jobs can be grouped by environment, such as DEV, UAT, and PROD |
| 4 | Jobs can be grouped by project or application |
| 5 | Failed jobs are easier to find |

**Example:**

| View | Jobs in it |
|---|---|
| `DEV` | `dev-build`, `dev-deploy` |
| `UAT` | `uat-build`, `uat-deploy` |
| `Payments-Team` | All payment application jobs |

---

## 3. Types of Views

| View type | What it does |
|---|---|
| List View | Shows the jobs you pick, as a list |
| My View | Shows the jobs you have permission to see |

- Plugins can add more view types.

---

## 4. Create a View

1. Open the Jenkins Dashboard.
2. Click the **+** tab next to **All**.
3. Enter a view name, for example `DEV`.
4. Select **List View**.
5. Click **Create**.
6. Under **Job Filters**, tick the jobs you want.
7. Or use a regular expression, for example `dev-.*`.
8. Click **OK**.

**Sample view:**

```text
[ All ] [ DEV ] [ + ]

S    W    Name         Last Success    Last Failure
ok   ok   dev-build    10 min          N/A
ok   ok   dev-deploy   8 min           N/A
```

- Job names and times are only examples.
- Deleting a view does not delete its jobs.

---

## 5. Easy memory trick

- **View = a playlist for jobs.** The songs stay in the library; the playlist only shows some of them.
- **`dev-.*`** means every job name that starts with `dev-`.

---

## 6. Quick Recap Table

| Item | Key point |
|---|---|
| View | A filtered tab of jobs |
| Default view | All |
| Common type | List View |
| Why | Organize jobs by team, project, or environment |
| Create | **+** tab, name, List View, pick jobs |
| Delete | Removes the view, not the jobs |
