# Automation

## Recall

Cron runs commands on a schedule. A line has five time fields and then the command:

```text
┌ minute (0-59)
│ ┌ hour (0-23)
│ │ ┌ day of the month (1-31)
│ │ │ ┌ month (1-12)
│ │ │ │ ┌ day of the week (0-6, 0 is Sunday)
5 2 * * 1  /opt/scripts/backup.sh      (Mondays at 02:05)
```

| Schedule | Runs |
|---|---|
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour |
| `30 2 * * *` | Every day at 02:30 |
| `0 9 * * 1-5` | Monday to Friday at 09:00 |
| `0 0 1 * *` | The first day of each month |
| `@reboot` | When the machine starts |

A script that runs without you should:

- use full paths, because cron starts in your home folder with a short `PATH`
- write its output to a log
- not start again while the last run is still going (`flock`)
- give up on a step that hangs (`timeout`)
- do no harm when it runs twice. This is called idempotent: `mkdir -p` instead of `mkdir`, for example

systemd timers are the other common choice. They keep logs in the journal and can catch up on runs missed while the machine was off.

## Commands

```bash
crontab -e                        # edit your jobs
crontab -l                        # list them
grep CRON /var/log/syslog         # did it run? (Debian and Ubuntu, with rsyslog)
systemctl list-timers             # systemd timers and their next run
logger -t backup "finished"       # write a line to the system log
```

```bash
# in a crontab: skip if still running, stop after an hour, keep a log
*/10 * * * * flock -n /tmp/sync.lock timeout 1h /opt/scripts/sync.sh >> /var/log/sync.log 2>&1
```

Run something on other machines:

```bash
ssh web1 'df -h /'                                # one command
ssh web1 'bash -s' < check.sh                     # a local script, nothing to copy
ssh web1 'bash -s' -- /var 80 < check.sh          # the same, with arguments
for h in web1 web2; do ssh -o ConnectTimeout=5 "$h" uptime || echo "$h failed" >&2; done
```

Call an API:

```bash
curl -fsS --retry 3 --max-time 10 "$url"          # -f makes HTTP errors fail the command
curl -fsS -H "Authorization: Bearer $TOKEN" "$url" | jq -r '.status'
```

Run jobs side by side and check each one:

```bash
pids=()
for h in web1 web2 web3; do ./check.sh "$h" & pids+=($!); done
for p in "${pids[@]}"; do wait "$p" || failed=1; done
```

## Gotchas

- A job that works in your terminal but not in cron is usually a `PATH` problem. Use full paths, or set `PATH=` at the top of the crontab.
- `%` means a new line in a crontab. Write `date +\%F`.
- If you set both the day of the month and the day of the week, the job runs when either one matches.
- **`crontab -r` deletes all your jobs without asking**, and `r` is next to `e` on the keyboard.
- Cron uses the machine's time zone, and many servers are set to UTC. Where the clock changes twice a year, some versions of cron skip a job in that hour or run it twice.
- Files in `/etc/cron.d` have an extra field for the user, before the command.
- `curl` without `-f` succeeds on a 404 or 500, so your script carries on with an error page.
- In `ssh web1 "echo $HOME"` your own shell fills in the variable first. Use single quotes to get the remote one.

## Lab

The cron part waits for a full minute to start, so it takes a while.

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y cron python3 curl
cat > /tmp/job.sh <<'EOF'
#!/usr/bin/env bash
echo "ran in $PWD with PATH=$PATH"
EOF
chmod +x /tmp/job.sh
echo '* * * * * /tmp/job.sh >> /tmp/job.log 2>&1' | crontab -
crontab -l
cron                                              # start the cron service
until [[ -s /tmp/job.log ]]; do sleep 2; done     # up to a minute
cat /tmp/job.log
echo "your PATH: $PATH"                           # compare the two

# flock: the second one gives up
flock -n /tmp/demo.lock sleep 3 &
sleep 1
flock -n /tmp/demo.lock echo "got the lock" || echo "already running"
wait
flock -n /tmp/demo.lock echo "got the lock"

# curl with and without -f
python3 -m http.server 8000 -d /tmp >/dev/null 2>&1 &
WEB=$!
sleep 1
curl -s -o /dev/null localhost:8000/nope ; echo "without -f: $?"      # 0
curl -fsS -o /dev/null localhost:8000/nope ; echo "with -f: $?"       # 22
kill $WEB

# side by side: 3 jobs of 2 seconds each
SECONDS=0
for i in 1 2 3; do sleep 2 & done
wait
echo "took $SECONDS seconds"
```

## Quiz

<details><summary>1. What does 15 3 * * 0 mean?</summary>

Every Sunday at 03:15.
</details>

<details><summary>2. A script works by hand but not in cron. What do you check?</summary>

The output first (send it to a log file), then `PATH`, relative paths, missing environment variables, execute permission and which user the job runs as.
</details>

<details><summary>3. How do you stop two copies of a job from running at once?</summary>

`flock -n /path/to/lock command`. The lock goes away when the command ends, even after a crash, so there is no stale lock file to clean up.
</details>

<details><summary>4. What does idempotent mean for a script?</summary>

Running it again gives the same result and does no harm. `mkdir -p`, `ln -sfn` and "add this line only if it is not there yet" are examples.
</details>

<details><summary>5. When would you stop using Bash for a task?</summary>

When it needs real data structures, a lot of JSON or API work, tests, or grows past a few hundred lines. Python is the usual next step.
</details>

---

[Previous: Errors and debugging](09-errors-and-debugging.md) · [Home](README.md) · [Next: Practice](11-practice.md)
