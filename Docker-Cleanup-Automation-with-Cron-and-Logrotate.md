This wiki page describes a complete setup for automatically cleaning Docker resources, logging the process, and managing log rotation on the staging server.

---

## 1. Overview

The system performs the following tasks:

1. Cleans up unused Docker resources (images, containers, volumes, builder cache) older than 7 days.
2. Cleans the system package cache (`apt-get clean`).
3. Logs all actions with timestamps to `/var/log/docker-cleanup.log`.
4. Rotates and compresses logs weekly using logrotate, keeping the last 4 weeks.

---

## 2. Cleanup Script

**Location:** `/usr/local/bin/docker-cleanup.sh`  
**Purpose:** Executes all Docker cleanup commands and logs output.

```bash
#!/bin/bash

{
  echo "==== Docker cleanup run: $(date '+%Y-%m-%d %H:%M:%S') ===="
  echo "Running docker system prune..."
  docker system prune -af --filter "until=168h"
  echo "Running docker volume prune..."
  docker volume prune -f
  echo "Running docker builder prune..."
  docker builder prune -af
  echo "Running apt-get clean..."
  apt-get clean
  echo "==== Cleanup finished: $(date '+%Y-%m-%d %H:%M:%S') ===="
  echo ""
} >> /var/log/docker-cleanup.log 2>&1
```

Make the script executable:

```sudo chmod +x /usr/local/bin/docker-cleanup.sh```

## 3. Cron Job

Edit root’s crontab:

```sudo crontab -e```


The following line (runs every Sunday at 03:00 AM):

```0 3 * * 0 /usr/local/bin/docker-cleanup.sh```


Notes:
* Logs are appended to `/var/log/docker-cleanup.log`.

## 4. Logrotate Configuration
**File:** `/etc/logrotate.d/docker-cleanup`

```
/var/log/docker-cleanup.log {
    weekly
    rotate 4
    compress
    missingok
    notifempty
    copytruncate
    su root root
}
```

Explanation of options:
* `weekly` → rotate logs weekly.
* `rotate 4` → keep 4 rotated l* ogs.
* `compress` → gzip older logs.
* `missingok` → do not error if log is missing.
* `notifempty` → skip rotation if log is empty.
* `copytruncate` → copy current log to rotated file and truncate it in place.
* `su root root` → run rotation as root.

## 5. Manual Logrotate Usage

* Rotate all logs immediately:
```logrotate /etc/logrotate.d/docker-cleanup```
* Force rotation regardless of last run:
```logrotate -f /etc/logrotate.d/docker-cleanup```
* Debug mode (simulate rotation without changing files):
```logrotate -d /etc/logrotate.d/docker-cleanup```
**Note:** After rotation, `/var/log/docker-cleanup.log` will be truncated, and previous logs are saved as .gz files.

## 6. Viewing Rotated Logs
```zcat /var/log/docker-cleanup.log.1.gz```