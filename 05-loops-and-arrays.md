# Loops and arrays

## Recall

| Loop | Use it for |
|---|---|
| `for x in a b c` | A list of words, files or array items |
| `for ((i = 0; i < 5; i++))` | Counting, when the limit is in a variable |
| `while command` | Repeat as long as the command succeeds |
| `while read -r line` | Go through a file or output line by line |
| `until command` | Repeat until the command succeeds |

`break` leaves the loop. `continue` skips to the next round.

| Array | |
|---|---|
| `list=(a b "c d")` | Create |
| `list+=(e)` | Add an item |
| `"${list[@]}"` | All items, each kept separate |
| `"${list[0]}"`, `"${list[-1]}"` | First, last |
| `${#list[@]}` | How many |
| `"${!list[@]}"` | The indexes |
| `declare -A port=([web]=80 [db]=5432)` | Associative array, with names as keys |
| `"${port[web]}"`, `"${!port[@]}"` | One value, all keys |

## Commands

```bash
for host in web1 web2 web3; do echo "checking $host"; done
for i in {1..5}; do echo "$i"; done
for f in /var/log/*.log; do echo "$f: $(wc -l < "$f") lines"; done

while IFS= read -r line; do       # IFS= keeps spaces at the start of a line
  echo "> $line"
done < /etc/hosts

while IFS=: read -r user _ uid _; do
  if (( uid >= 1000 )); then echo "$user"; fi
done < /etc/passwd

until curl -sf http://localhost:8080 >/dev/null; do sleep 2; done     # wait for a server

mapfile -t users < users.txt      # read a file into an array, one line per item
files=(*.txt) ; echo "${#files[@]} text files"
```

## Gotchas

- `{1..$n}` does not work, because Bash expands the braces before the variable. Use `for ((i = 1; i <= n; i++))` or `seq "$n"`.
- `{1.10}` with a single dot is plain text. It needs two dots.
- Do not loop over `$(ls)` or `$(cat file)`. Names and lines with spaces fall apart. Use `for f in *` and `while read`.
- If nothing matches `*.log`, the loop runs once with the text `*.log`. Use `shopt -s nullglob`, or check with `[[ -e $f ]] || continue`.
- `command | while read` runs the loop in a subshell, so variables set in it are gone afterwards. Use `while read ...; done < <(command)`.
- `while read` skips the last line if the file does not end with a newline. Use `while IFS= read -r line || [[ -n $line ]]; do`.
- `ssh` inside `while read` reads the rest of your list, so the loop stops after one server. Use `ssh -n`.
- `$list` is only the first item. Use `"${list[@]}"`.

## Lab

```bash
mkdir -p /tmp/loops && cd /tmp/loops
touch "a report.txt" b.txt
for f in $(ls); do echo "[$f]"; done      # three pieces for two files
for f in *.txt; do echo "[$f]"; done      # correct

for f in *.log; do echo "[$f]"; done      # no such files, but it runs once
shopt -s nullglob
for f in *.log; do echo "[$f]"; done      # nothing
shopt -u nullglob

total=0
printf '%s\n' 5 10 15 | while read -r n; do total=$((total + n)); done
echo "pipe: $total"                       # 0, set in a subshell
while read -r n; do total=$((total + n)); done < <(printf '%s\n' 5 10 15)
echo "no pipe: $total"                    # 30

servers=(web1 web2 "db 1")
servers+=(cache)
for s in "${servers[@]}"; do echo "- $s"; done
echo "${#servers[@]} servers, last is ${servers[-1]}"

declare -A count
for word in red blue red green red; do count[$word]=$(( ${count[$word]:-0} + 1 )); done
for w in "${!count[@]}"; do echo "$w ${count[$w]}"; done | sort

tries=0
until (( tries == 3 )); do tries=$((tries + 1)); echo "try $tries"; done
```

## Quiz

<details><summary>1. How do you read a file line by line?</summary>

`while IFS= read -r line; do ...; done < file`. `IFS=` keeps spaces at the start and end, and `-r` keeps backslashes.
</details>

<details><summary>2. Why is for f in $(ls) a bad idea?</summary>

The output is split at every space, so `a report.txt` becomes two items. `for f in *` gives whole names.
</details>

<details><summary>3. A counter changed inside a loop is 0 after it. Why?</summary>

The loop is probably at the end of a pipe, so it ran in a subshell with its own copy of the variable. Feed it with `< <(command)` instead.
</details>

<details><summary>4. How do you wait until a service is up, but not forever?</summary>

Count the tries: `for ((i = 0; i < 30; i++)); do curl -sf "$url" && break; sleep 2; done`. After the loop, check whether it worked or only ran out of tries.
</details>

### What does it print?

```bash
n=3
for i in {1..$n}; do echo "$i"; done
for ((i = 1; i <= n; i++)); do echo "$i"; done
```

<details><summary>Answer</summary>

```text
{1..3}
1
2
3
```
</details>

```bash
list=(a "b c" d)
echo "$list"
echo "${#list[@]}"
for x in ${list[@]}; do echo "-$x"; done
```

<details><summary>Answer</summary>

```text
a
3
-a
-b
-c
-d
```

Without quotes the second item is split in two.
</details>

---

[Previous: Conditions](04-conditions.md) · [Home](README.md) · [Next: Functions](06-functions.md)
