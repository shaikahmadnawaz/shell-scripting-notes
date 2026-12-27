# Practice

Ten tasks that come up at work and in interviews. Write your own version first, run it, check it with `shellcheck`, and then open the solution. Yours can be different and still be right.

## Warm-up

### 1. FizzBuzz

Print 1 to 15. For multiples of 3 print `Fizz`, for multiples of 5 `Buzz`, for both `FizzBuzz`.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
for ((i = 1; i <= 15; i++)); do
  out=""
  if (( i % 3 == 0 )); then out+=Fizz; fi
  if (( i % 5 == 0 )); then out+=Buzz; fi
  echo "${out:-$i}"
done
```
</details>

### 2. Find the bugs

This should say which number is bigger and then count to 5. There are five mistakes.

```text
#!/bin/bash
a = 4
b=10
if [ $a > $b ]
    echo "a is bigger"
else
    echo "b is bigger"
fi
for i in {1.5}; do echo $1; done
```

<details><summary>Solution</summary>

1. `a = 4` has spaces around `=`.
2. `>` inside `[ ]` redirects to a file. It should be `-gt` or `(( ))`.
3. `then` is missing.
4. `{1.5}` needs two dots.
5. `$1` is the first argument. The loop variable is `$i`.

```bash
#!/usr/bin/env bash
a=4
b=10
if (( a > b )); then
  echo "a is bigger"
else
  echo "b is bigger"
fi
for i in {1..5}; do echo "$i"; done
```
</details>

### 3. Rename files

Change every `.txt` file in a folder to `.md`. Names can contain spaces, and there may be no `.txt` files at all.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
shopt -s nullglob
for f in "${1:-.}"/*.txt; do
  mv -n -- "$f" "${f%.txt}.md"
done
```

`-n` never replaces a file that already exists, and `--` protects against names that start with a dash.
</details>

## At work

### 4. Disk alert

Print a warning for every filesystem that is fuller than a limit (80% by default). Exit with 1 if there is at least one.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
limit=${1:-80}
status=0
while read -r used mount; do
  if (( ${used%\%} > limit )); then
    echo "WARNING: $mount is at $used" >&2
    status=1
  fi
done < <(df --output=pcent,target -x tmpfs -x devtmpfs | tail -n +2)
exit "$status"
```

The exit code lets a monitoring tool or a pipeline react to it.
</details>

### 5. Backup that keeps the last few

Pack a folder into a dated `.tar.gz` and keep only the newest 3 (or the number given).

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
[[ $# -ge 2 ]] || { echo "usage: $0 folder backup-folder [keep]" >&2; exit 2; }
src=${1%/} dest=$2 keep=${3:-3}
[[ -d $src ]] || { echo "no such folder: $src" >&2; exit 1; }
name=$(basename "$src")
mkdir -p "$dest"

file=$dest/$name-$(date +%Y%m%d-%H%M%S).tar.gz
tar -czf "$file.part" -C "$(dirname "$src")" "$name"
mv "$file.part" "$file"

backups=("$dest/$name"-[0-9]*.tar.gz)       # the date sorts them, oldest first
extra=$(( ${#backups[@]} - keep ))
for ((i = 0; i < extra; i++)); do rm -- "${backups[i]}"; done
echo "saved $file"
```

Writing to `.part` first means a backup that was cut short never looks like a good one.
</details>

### 6. Log summary

From a log with lines like `10.0.0.5 GET /login 500`, print the number of requests, the share of 5xx errors and the three busiest IPs.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
log=${1:?usage: $0 logfile}
awk '{ n++; if ($4 >= 500) bad++ }
     END { if (n) printf "requests: %d\nerrors: %.1f%%\n", n, 100 * bad / n }' "$log"
echo "busiest:"
awk '{ hits[$1]++ } END { for (ip in hits) print hits[ip], ip }' "$log" | sort -rn | head -3
```
</details>

### 7. Website check

Read addresses from a file, one per line. Try each up to 3 times, print `OK` or `DOWN`, and exit with 1 if any is down. Skip empty lines and lines starting with `#`.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
list=${1:?usage: $0 file}
status=0
while IFS= read -r url; do
  [[ -z $url || $url == \#* ]] && continue
  if curl -fsS -o /dev/null --max-time 5 --retry 2 --retry-connrefused "$url" 2>/dev/null; then
    echo "OK    $url"
  else
    echo "DOWN  $url"
    status=1
  fi
done < "$list"
exit "$status"
```

`--retry 2` means two more tries after the first.
</details>

### 8. Users from a CSV

Create users from a file with lines like `asha,developers`. Create the group if needed, and make it safe to run again.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
[[ $EUID -eq 0 ]] || { echo "run this as root" >&2; exit 1; }
while IFS=, read -r user group; do
  [[ -n $user && -n $group ]] || continue
  getent group "$group" >/dev/null || groupadd "$group"
  if id "$user" &>/dev/null; then
    echo "$user exists, skipped"
  else
    useradd -m -s /bin/bash -G "$group" "$user"
    echo "$user created"
  fi
done < "${1:?usage: $0 file.csv}"
```
</details>

### 9. List GitHub repos

Print the names of all public repos of a GitHub user. The API returns at most 100 per page, so ask for more until a page is empty.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
user=${1:?usage: $0 user}
auth=()
if [[ -n ${GITHUB_TOKEN:-} ]]; then auth=(-H "Authorization: Bearer $GITHUB_TOKEN"); fi
for ((page = 1; ; page++)); do
  names=$(curl -fsS "${auth[@]}" \
    "https://api.github.com/users/$user/repos?per_page=100&page=$page" | jq -r '.[].name')
  if [[ -z $names ]]; then break; fi
  echo "$names"
done
```

It works without a token, but GitHub then allows only 60 requests an hour. The token comes from the environment, so it is not in the script.
</details>

### 10. Deploy with rollback

Each version is in its own folder under `releases`, and `current` is a link to the live one. Switch to a new version, run a check, and go back if the check fails.

<details><summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
[[ $# -ge 3 ]] || { echo "usage: $0 app-folder version check-command..." >&2; exit 2; }
app=$1 version=$2
shift 2
[[ -d $app/releases/$version ]] || { echo "no such version: $version" >&2; exit 1; }

old=$(readlink "$app/current" || true)
ln -sfn "releases/$version" "$app/current"

if "$@"; then
  echo "$version is live"
else
  if [[ -n $old ]]; then ln -sfn "$old" "$app/current"; fi
  echo "check failed, back to ${old:-nothing}" >&2
  exit 1
fi
```

If this is the first version, there is nothing to go back to, so the link stays on the new one.
</details>

---

[Previous: Automation](10-automation.md) · [Home](README.md) · [Cheatsheet](cheatsheet.md)
