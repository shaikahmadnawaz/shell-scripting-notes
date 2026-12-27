# Redirection and pipes

## Recall

Every program starts with three streams. A pipe connects the output of one to the input of the next, and errors skip the pipe:

```mermaid
flowchart LR
    K["Keyboard or file"] -- "stdin (0)" --> A[command 1]
    A -- "stdout (1)" --> B[command 2]
    A -- "stderr (2)" --> S[Screen]
    B -- "stdout (1)" --> S
```

| Syntax | Does |
|---|---|
| `> file` | Output to a file, replacing it |
| `>> file` | Output added to the end |
| `2> file` | Errors to a file |
| `> file 2>&1` or `&> file` | Both to a file |
| `> /dev/null` | Throw the output away |
| `>&2` | Print to stderr |
| `< file` | Input from a file |
| `<<< "text"` | Input from a string |
| `<<EOF` | Input from the lines that follow, until `EOF`. Variables are replaced |
| `<<'EOF'` | The same, but the text stays exactly as written |
| `a \| b` | Output of `a` into `b` |
| `a \|& b` | Output and errors of `a` into `b` |
| `<(command)` | The command's output, used like a file |

`2>&1` means "send errors where output goes at this moment", so the order matters.

A pipe's exit code is that of its last command, unless `set -o pipefail` is on.

## Commands

```bash
./deploy.sh > deploy.log 2>&1             # everything into one file
./deploy.sh 2>&1 | tee deploy.log         # see it and save it
echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf      # append as root
diff <(sort a.txt) <(sort b.txt)          # compare without temporary files
{ date; df -h; free -h; } > report.txt    # several commands into one file

cat > app.conf <<EOF                      # write a file, with variables filled in
port=$PORT
host=$(hostname)
EOF

exec >> /var/log/myjob.log 2>&1           # from here on, the script logs to this file
```

## Gotchas

- `command 2>&1 > file` still shows errors on the screen. Put the file first: `command > file 2>&1`.
- `sort file > file` leaves it empty, because Bash clears the file before `sort` starts. Write to another file and `mv` it, or use `sort -o file file`.
- `sudo echo text > /etc/file` is denied, because your own shell opens the file, not `sudo`. Use `sudo tee`.
- `>` replaces a file without asking. `set -o noclobber` prevents that.
- `false | true` counts as success. Use `set -o pipefail`, or look at `"${PIPESTATUS[@]}"`.
- The closing `EOF` must be alone on its line, with no spaces before it. `<<-EOF` allows tabs, but not spaces.
- Without quotes on `EOF`, `$1` and `$(...)` are replaced while you write the file. Use `<<'EOF'` when you create a script this way.

## Lab

```bash
mkdir -p /tmp/streams && cd /tmp/streams
ls /etc/hosts /nope > out.txt 2> err.txt
cat out.txt ; echo "---" ; cat err.txt

ls /nope 2>&1 > both.txt                  # wrong order: the error is on the screen
ls /nope > both.txt 2>&1                  # right order
cat both.txt

printf '%s\n' c a b > list
sort list > list ; wc -c list             # 0, the content is gone
printf '%s\n' c a b > list
sort -o list list ; cat list

false | true ; echo "exit code $?"        # 0
false | true ; echo "each: ${PIPESTATUS[*]}"
set -o pipefail
false | true ; echo "exit code $?"        # 1
set +o pipefail

who=Asha
cat <<EOF
Hello $who
EOF
cat <<'EOF'
Hello $who
EOF

diff <(printf '%s\n' a b c) <(printf '%s\n' a c d)
echo "saved and shown" | tee note.txt ; cat note.txt
```

## Quiz

<details><summary>1. What does 2>&1 mean?</summary>

Send stream 2 (errors) to wherever stream 1 (output) goes now. After `> file` that is the file.
</details>

<details><summary>2. What is the difference between > and >>?</summary>

`>` replaces the file's content, `>>` adds to the end. Both create the file if it does not exist.
</details>

<details><summary>3. How do you show output on the screen and save it too?</summary>

`command 2>&1 | tee file`. Use `tee -a` to add to the file instead of replacing it.
</details>

<details><summary>4. A backup script runs mysqldump db | gzip > db.gz and reports success, but the backup is empty. Why?</summary>

`mysqldump` failed, but the pipe's exit code came from `gzip`, which worked. Add `set -o pipefail`.
</details>

### What does it print?

```bash
ls /nope 2>&1 >/dev/null | wc -l
ls /nope >/dev/null 2>&1 | wc -l
```

<details><summary>Answer</summary>

```text
1
0
```

In the first line, errors go into the pipe before output is thrown away. In the second, both are thrown away.
</details>

---

[Previous: Functions](06-functions.md) · [Home](README.md) · [Next: Text processing](08-text-processing.md)
