# Shell scripting cheatsheet

Each heading links to the full notes.

### [Start of a script](09-errors-and-debugging.md)

```bash
#!/usr/bin/env bash
set -euo pipefail
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT
```

`bash -n` checks syntax · `bash -x` shows each command · `shellcheck` finds mistakes

### [Exit codes](01-first-script.md)

0 worked · 1 failed · 2 wrong usage · 126 cannot run it · 127 not found · 130 Ctrl+C · 137 killed

### [Variables](02-variables-and-quoting.md)

```bash
name="Asha"              # no spaces around =
echo "${name}_old"
port=${PORT:-8080}       # default
: "${TOKEN:?is not set}" # required
n=$((n + 1))
today=$(date +%F)
```

`${f##*/}` file name · `${f%/*}` folder · `${f%.*}` without the ending · `${#v}` length · `${v//a/b}` replace all · `${v^^}` upper case

### [Arguments](03-arguments-and-input.md)

`$1` first · `$#` how many · `"$@"` all · `$0` script name · `$?` last exit code · `$!` last background job

### [Conditions](04-conditions.md)

```bash
if [[ -f $file && $name == a* ]]; then ...; fi
if (( n > 10 )); then ...; fi
if grep -q word file; then ...; fi
case $1 in start) ... ;; *) ... ;; esac
```

`-f` file · `-d` folder · `-e` exists · `-s` not empty · `-z` empty text · `-n` some text · `-eq -ne -gt -ge -lt -le` numbers

### [Loops and arrays](05-loops-and-arrays.md)

```bash
for f in *.log; do ...; done
for ((i = 0; i < n; i++)); do ...; done
while IFS= read -r line; do ...; done < file
list=(a b); list+=(c); for x in "${list[@]}"; do ...; done
```

### [Functions](06-functions.md)

```bash
add() { local sum=$(($1 + $2)); echo "$sum"; }
total=$(add 2 3)
```

`return` is only an exit code from 0 to 255

### [Redirection](07-redirection-and-pipes.md)

`> f 2>&1` both to a file · `>> f` append · `2>/dev/null` hide errors · `>&2` print to stderr · `| tee f` show and save · `<(cmd)` output as a file

### [Text](08-text-processing.md)

```bash
awk '{ print $1 }' log | sort | uniq -c | sort -rn | head
awk -F: '$3 >= 1000 { print $1 }' /etc/passwd
sed -i.bak 's/^port=.*/port=8080/' app.conf
grep -rn "text" folder
jq -r '.[].name' data.json
```

### [Cron](10-automation.md)

minute, hour, day of month, month, day of week

`*/5 * * * *` every 5 minutes · `30 2 * * *` daily at 02:30 · `0 9 * * 1-5` weekdays at 09:00

```bash
*/10 * * * * flock -n /tmp/job.lock /opt/job.sh >> /var/log/job.log 2>&1
```

### Mistakes to look for first

1. A variable without quotes
2. Spaces around `=`, or no spaces inside `[[ ]]`
3. `>` used to compare numbers in `[ ]`
4. A variable changed in a `| while read` loop
5. Windows line endings (`\r`)
6. A short `PATH` in cron

---

[Home](README.md)
