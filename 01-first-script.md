# Your first script

## Recall

- A script is a text file of commands. Bash runs them from top to bottom.
- The first line, the shebang, says which program runs the file. `#!/usr/bin/env bash` finds Bash through your `PATH`. `#!/bin/bash` always uses that exact path.
- Every command ends with an exit code from 0 to 255. 0 means success, anything else means failure. `$?` holds the code of the last command.
- A script's own exit code is the one you give to `exit`, or else that of its last command.

| How you run it | Runs in | Notes |
|---|---|---|
| `./script.sh` | A new process | Needs execute permission, uses the shebang |
| `bash script.sh` | A new process | No execute permission needed, ignores the shebang |
| `source script.sh` or `. script.sh` | Your current shell | Variables and `cd` stay after it ends |

```mermaid
flowchart LR
    T[Your shell] -- "./script.sh" --> N["New process<br>its variables and cd end with it"]
    T -- "source script.sh" --> T
```

| Exit code | Usual meaning |
|---|---|
| 0 | Success |
| 1 | General failure |
| 2 | Wrong usage, for many commands |
| 126 | Found, but could not be run (often no execute permission) |
| 127 | Command not found |
| 128 + n | Killed by signal n: 130 is Ctrl+C, 137 is SIGKILL (often out of memory), 143 is SIGTERM |

`sh` is not always Bash. On Debian and Ubuntu it is dash, and on Alpine it is BusyBox. Neither has everything Bash has, such as arrays.

## Commands

```bash
#!/usr/bin/env bash
# Say who is running this and where.

echo "User:   $(whoami)"
echo "Folder: $PWD"
exit 0
```

```bash
chmod +x hello.sh                 # allow it to be run
./hello.sh
echo $?                           # exit code of the last command
bash -n hello.sh                  # check the syntax without running it
type cd ls                        # is this a builtin, an alias or a file?
echo "$BASH_VERSION"
```

macOS still ships Bash 3.2 from 2007. Install a newer one with `brew install bash` if you want associative arrays, `mapfile` or `${var^^}`.

## Gotchas

- `script.sh` alone gives "command not found", because the current folder is not in `PATH`. Use `./script.sh`.
- A script saved with Windows line endings fails with `'bash\r': No such file or directory`. Fix it with `sed -i 's/\r$//' script.sh`.
- `cd` in a script does not move your terminal, unless you `source` the script.
- `exit` in a sourced script closes your own shell. Use `return` there.
- `$?` changes after every command, even `echo`. Save it first if you need it later: `code=$?`.
- Do not name a script `test`. Bash has a builtin with that name and runs it instead.
- The `.sh` ending is only for people. The shebang decides what runs the file.

## Lab

```bash
cd /tmp
cat > hello.sh <<'EOF'
#!/usr/bin/env bash
echo "Hello from process $$"
cd /etc
place="set in the script"
exit 3
EOF
./hello.sh ; echo "exit code $?"          # 126: no execute permission
chmod +x hello.sh
./hello.sh ; echo "exit code $?"          # 3
pwd ; echo "place: $place"                # still /tmp, and empty

sed -i '/^exit/d' hello.sh                # so that source does not close your shell
source hello.sh
pwd ; echo "place: $place"                # now /etc, and the variable is here

cd /tmp
sed 's/$/\r/' hello.sh > windows.sh && chmod +x windows.sh
./windows.sh                              # fails because of \r
sed -i 's/\r$//' windows.sh && ./windows.sh
no-such-command ; echo "exit code $?"     # 127
ls -l /bin/sh                             # dash, not bash
```

## Quiz

<details><summary>1. What does the shebang do?</summary>

It tells the kernel which program should run the file when you start it as `./script.sh`. With `bash script.sh` it is only a comment.
</details>

<details><summary>2. What is the difference between ./script.sh and source script.sh?</summary>

`./script.sh` runs in a new process, so its variables and `cd` disappear when it ends. `source` runs the lines in your current shell, so they stay. That is why you `source ~/.bashrc` after editing it.
</details>

<details><summary>3. A script works on your laptop but fails in an Alpine container with "not found". Why?</summary>

Alpine does not include Bash, so the program in the shebang is missing. Install it with `apk add bash`, or write the script for plain `sh`.
</details>

<details><summary>4. A container exits with code 137. What happened?</summary>

137 is 128 + 9, so it was killed with SIGKILL. Running out of memory is a common reason.
</details>

### What does it print?

```bash
false
echo "first: $?"
echo "second: $?"
```

<details><summary>Answer</summary>

```text
first: 1
second: 0
```

The second `$?` is the exit code of the first `echo`.
</details>

---

[Home](README.md) · [Next: Variables and quoting](02-variables-and-quoting.md)
