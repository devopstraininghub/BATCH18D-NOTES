# Linux Cron Jobs

**Topic:** Scheduling tasks on Linux with cron and crontab

Friends, in the Freestyle topic earlier today we used Build Periodically and Poll SCM with schedule strings like `H/5 * * * *`. Those strings come from cron. Today we learn cron itself on the Linux server: the format, the symbols, and how to set up a job.

---

## 1. What Is a Cron Job?

- Cron is a Linux utility that schedules tasks at fixed times or intervals.
- A scheduled task is called a **cron job**.

| # | Why we use cron jobs |
|---|---|
| 1 | Take backups automatically |
| 2 | Schedule application scripts |
| 3 | Clean temporary files |
| 4 | Monitor server health |
| 5 | Rotate or remove old logs |
| 6 | Run database backup scripts |
| 7 | Schedule reports |

**Real-world DevOps example:**

- Every day at 2 AM, take a database backup.
- Do not run the backup by hand.
- Configure a cron job to run the backup script.

---

## 2. Cron Job Format

```text
* * * * * COMMAND
| | | | |
| | | | +------ DAY OF WEEK
| | | +-------- MONTH
| | +---------- DAY OF MONTH
| +------------ HOUR
+-------------- MINUTE
```

- A standard Linux user crontab has 5 time fields.
- The command comes after the 5 fields.

---

## 3. The Five Fields

| Field | Allowed values |
|---|---|
| Minute | 0 - 59 |
| Hour | 0 - 23 |
| Day of month | 1 - 31 |
| Month | 1 - 12 |
| Day of week | 0 - 7 |

| Day of week | Number |
|---|---|
| Sunday | 0 |
| Monday | 1 |
| Tuesday | 2 |
| Wednesday | 3 |
| Thursday | 4 |
| Friday | 5 |
| Saturday | 6 |
| Sunday (again) | 7 |

- Some cron versions also accept names like `MON`, `TUE`, `JAN`, `FEB`.

---

## 4. What Does Star (`*`) Mean?

- Star means every allowed value.

```text
* * * * *
```

| Field | Meaning |
|---|---|
| Minute `*` | Every minute |
| Hour `*` | Every hour |
| Day of month `*` | Every day of the month |
| Month `*` | Every month |
| Day of week `*` | Every day of the week |

- This schedule runs once every minute.
- A complete cron entry also needs a command.

---

## 5. Simple Cron Job Examples

### Example 1: Every minute

```text
* * * * * /home/ubuntu/script.sh
```

- Runs `script.sh` every minute.

### Example 2: Every 5 minutes

```text
*/5 * * * * /home/ubuntu/script.sh
```

- Runs the script every 5 minutes.

```text
12:00
12:05
12:10
12:15
12:20
```

### Example 3: Every 10 minutes

```text
*/10 * * * * /home/ubuntu/script.sh
```

- Runs the script every 10 minutes.

### Example 4: Every hour

```text
0 * * * * /home/ubuntu/script.sh
```

- Runs the script at minute 0 of every hour.

```text
01:00
02:00
03:00
04:00
```

### Example 5: Every day at 2 AM

```text
0 2 * * * /home/ubuntu/backup.sh
```

- Runs `backup.sh` every day at 2:00 AM.
- Real-world use: daily database backup.

### Example 6: Every day at 6:30 AM

```text
30 6 * * * /home/ubuntu/report.sh
```

- Runs `report.sh` every day at 6:30 AM.

### Example 7: Every Sunday at 5 AM

```text
0 5 * * 0 /home/ubuntu/backup.sh
```

- Runs `backup.sh` every Sunday at 5:00 AM.

### Example 8: Every Monday at 9 AM

```text
0 9 * * 1 /home/ubuntu/script.sh
```

- Runs `script.sh` every Monday at 9:00 AM.

### Example 9: First day of every month at midnight

```text
0 0 1 * * /home/ubuntu/monthly-report.sh
```

- Runs the script on the first day of every month at 12:00 AM.

### Example 10: Every weekday at 8 AM

```text
0 8 * * 1-5 /home/ubuntu/script.sh
```

- Runs Monday to Friday at 8:00 AM.

### Example 11: Every 15 minutes

```text
*/15 * * * * /home/ubuntu/monitor.sh
```

- Runs `monitor.sh` every 15 minutes.

### Example 12: Every 30 minutes

```text
*/30 * * * * /home/ubuntu/check.sh
```

- Runs `check.sh` every 30 minutes.

---

## 6. Special Cron Symbols

| Symbol | Meaning | Example |
|---|---|---|
| `*` | Every value | `* * * * *` |
| `,` | Multiple values | `0 9,18 * * *` |
| `-` | Range | `0 9 * * 1-5` |
| `/` | Step interval | `*/5 * * * *` |

| Example | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `0 9,18 * * *` | At 9 AM and 6 PM every day |
| `0 9 * * 1-5` | At 9 AM, Monday to Friday |
| `*/5 * * * *` | Every 5 minutes |

---

## 7. How to Configure a Cron Job in Linux

**Step 1.** Open the terminal.

**Step 2.** Open your cron file.

```bash
crontab -e
```

**Sample output:**

```text
(an editor opens, such as vi or nano; the first time the file may be empty)
```

- The editor depends on your system settings.
- `crontab -e` opens the current user's cron file.

**Step 3.** Add a cron entry.

```text
*/5 * * * * echo "Hello DevOps" >> /tmp/cron.log
```

- Every 5 minutes, it appends `Hello DevOps` to `/tmp/cron.log`.

**Step 4.** Save and exit the editor.

**Sample output:**

```text
crontab: installing new crontab
```

- This message appears on some systems.

**Step 5.** Check the configured cron jobs.

```bash
crontab -l
```

**Sample output:**

```text
*/5 * * * * echo "Hello DevOps" >> /tmp/cron.log
```

**Step 6.** Check the cron service.

Amazon Linux / RHEL:

```bash
sudo systemctl status crond
```

**Sample output:**

```text
● crond.service - Command Scheduler
     Loaded: loaded (/usr/lib/systemd/system/crond.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-11-25 09:00:01 UTC; 2h ago
```

Ubuntu:

```bash
sudo systemctl status cron
```

**Sample output:**

```text
● cron.service - Regular background program processing daemon
     Loaded: loaded (/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-11-25 09:00:01 UTC; 2h ago
```

- Dates and uptime depend on your server.

**Check the result after 5 minutes:**

```bash
cat /tmp/cron.log
```

**Sample output:**

```text
Hello DevOps
Hello DevOps
```

- You get one line for every 5-minute run that has already happened.

---

## 8. Practical DevOps Examples

### 8.1 Daily backup

```text
0 2 * * * /home/ubuntu/backup.sh
```

- Takes a daily backup at 2 AM.

### 8.2 Log cleanup

```text
0 1 * * 0 /home/ubuntu/cleanup-logs.sh
```

- Runs log cleanup every Sunday at 1 AM.

### 8.3 Server monitoring

```text
*/5 * * * * /home/ubuntu/server-health.sh
```

- Checks server health every 5 minutes.

### 8.4 Daily report

```text
30 8 * * * /home/ubuntu/daily-report.sh
```

- Generates a report every day at 8:30 AM.

### 8.5 Weekly database backup

```text
0 3 * * 0 /home/ubuntu/db-backup.sh
```

- Runs the database backup every Sunday at 3 AM.

### Script permission

- Scripts must have execute permission.

```bash
chmod +x /home/ubuntu/backup.sh
ls -l /home/ubuntu/backup.sh
```

**Sample output:**

```text
-rwxr-xr-x 1 ubuntu ubuntu 120 Nov 25 10:00 /home/ubuntu/backup.sh
```

- Size and date depend on your file.

---

## 9. Important Cron Commands

| Command | Purpose |
|---|---|
| `crontab -e` | Edit cron jobs |
| `crontab -l` | List the current user's cron jobs |
| `crontab -r` | Remove all cron jobs of the current user |
| `sudo systemctl status crond` | Check cron service on RHEL / Amazon Linux |
| `sudo systemctl status cron` | Check cron service on Ubuntu |
| `sudo systemctl start crond` | Start cron service on RHEL / Amazon Linux |
| `sudo systemctl start cron` | Start cron service on Ubuntu |

- `crontab -r` deletes the user's entire crontab.
- Use `crontab -r` with care.

---

## 10. Important Points to Remember

1. A Linux user crontab uses 5 time fields.
2. Cron uses the 24-hour time format.
3. Star (`*`) means every allowed value.
4. Slash (`/`) means a step interval.
5. Cron runs commands with the permissions of the configured user.
6. Use absolute paths for scripts and commands.
7. Cron may have a limited `PATH`. Set `PATH` explicitly when needed.
8. Cron uses the system's configured timezone.
9. Redirect output to a log file when troubleshooting.

```text
*/5 * * * * /home/ubuntu/script.sh >> /tmp/script.log 2>&1
```

- `>>` appends normal output to the log file.
- `2>&1` sends error messages to the same file.

---

## 11. Easy memory trick

**Order of fields: M H D M W** (Minute, Hour, Day of month, Month, Weekday).

```text
30 6 * * *
```

| Value | Field |
|---|---|
| `30` | Minute |
| `6` | Hour |
| `*` | Every day of month |
| `*` | Every month |
| `*` | Every weekday |

- **Final meaning:** every day at 6:30 AM.
- **Small unit first, big unit last** (minute, then hour, then day, then month, then weekday).
- **`*/5` = "every 5th".** Think of a bus that stops at every 5th minute.

---

## 12. Quick Recap Table

| Item | Key point | Example |
|---|---|---|
| Cron | Linux scheduler service | Runs `backup.sh` at 2 AM |
| Crontab | File that lists the schedules | `crontab -e` |
| Format | `M H D M W command` | `30 6 * * * /home/ubuntu/report.sh` |
| `*` | Every value | `* * * * *` |
| `,` | Many values | `0 9,18 * * *` |
| `-` | Range | `0 9 * * 1-5` |
| `/` | Step | `*/5 * * * *` |
| List jobs | `crontab -l` | Shows your entries |
| Remove all | `crontab -r` | Deletes the whole crontab |
| Service check | `crond` (RHEL) or `cron` (Ubuntu) | `sudo systemctl status crond` |
| Troubleshooting | Redirect output to a log | `>> /tmp/script.log 2>&1` |
