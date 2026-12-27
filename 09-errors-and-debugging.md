# Errors and debugging

## Recall

By default Bash carries on after a command fails, and treats an unknown variable as empty. Most scripts turn that off in the first lines:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

| Option | Does |
|---|---|
| `set -e` | Stops when a command fails |
| `set -u` | Stops when a variable is not set |
| `set -o pipefail` | A pipe fails if any command in it fails |
| `set -x` | Prints each command before running it |

`set -e` ignores failures in some places on purpose: in the condition of `if`, `while` and `until`, before `&&` or `||`, and after `!`.

`trap 'commands' EXIT` runs something when the script ends, whether it finished, failed or was stopped with Ctrl+C. Use it to delete temporary files.

ShellCheck reads a script and reports common mistakes, such as missing quotes. Run it on everything you write.

## Commands

A starting point for new scripts:

```bash
#!/usr/bin/env bash
set -euo pipefail

die() { echo "error: $*" >&2; exit 1; }

tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT

[[ $# -eq 1 ]] || die "usage: $0 file"
[[ -r $1 ]] || die "cannot read $1"

sort "$1" > "$tmp/sorted"
uniq -c "$tmp/sorted"
```

```bash
shellcheck script.sh              # find common mistakes
bash -n script.sh                 # check the syntax only
bash -x script.sh                 # show every command as it runs
PS4='+ line $LINENO: ' bash -x script.sh            # with line numbers
set -x ; risky_part ; set +x      # trace only a part

trap 'echo "failed at line $LINENO" >&2' ERR
grep -q word file || true         # this one is allowed to fail
timeout 30 ./slow.sh              # stop after 30 seconds, exit code 124
```

Try something several times, waiting longer after each failure:

```bash
retry() {
  local tries=$1 wait=1 i
  shift
  for ((i = 1; i <= tries; i++)); do
    "$@" && return 0
    if (( i < tries )); then sleep "$wait"; wait=$((wait * 2)); fi
  done
  return 1
}
retry 5 curl -fsS https://example.com/health
```

## Gotchas

- `set -o` without a name only prints the list of options. You need `set -o pipefail`.
- When you call a function in an `if` or before `||`, `set -e` is off inside the whole function.
- `((i++))` returns 1 when `i` was 0, so it ends a script that uses `set -e`. Write `i=$((i + 1))`.
- `diff` and `grep` use exit code 1 for normal answers ("different", "not found"). Handle that when you use `set -e`.
- With `pipefail`, `long_command | head -1` can fail with 141, because `head` closes the pipe early.
- Use single quotes in `trap 'rm -rf "$tmp"' EXIT`. In double quotes the value is filled in when the trap is set.
- `trap ... EXIT` cannot run after `kill -9`.
- `set -x` prints passwords and tokens too. Be careful in CI logs.

## Lab

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y shellcheck
mkdir -p /tmp/err && cd /tmp/err

cat > loose.sh <<'EOF'
#!/usr/bin/env bash
cd /no/such/folder
echo "still running in $PWD, user is $usrname"
false | true
echo "finished"
EOF
bash loose.sh ; echo "exit code $?"       # 0, in spite of three problems
sed '1a set -euo pipefail' loose.sh > strict.sh
bash strict.sh ; echo "exit code $?"      # stops at cd

cat > tidy.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"; echo "cleaned up"' EXIT
echo "$tmp" > last-tmp
cp /no/such/file "$tmp"
echo "never printed"
EOF
bash tidy.sh ; echo "exit code $?"
ls -d "$(cat last-tmp)"                   # the folder is gone

cat > count.sh <<'EOF'
#!/usr/bin/env bash
set -e
i=0
((i++))
echo "never printed"
EOF
bash count.sh ; echo "exit code $?"       # 1

shellcheck loose.sh                       # what does it find?
PS4='+ line $LINENO: ' bash -x loose.sh
timeout 1 sleep 5 ; echo "exit code $?"   # 124
```

## Quiz

<details><summary>1. What does set -euo pipefail do?</summary>

`-e` stops at the first failing command, `-u` stops when a variable is not set, and `pipefail` makes a pipe fail when any part of it fails.
</details>

<details><summary>2. How do you make sure a temporary file is always deleted?</summary>

Create it with `mktemp` and set `trap 'rm -f "$tmp"' EXIT` straight after. The trap also runs when the script fails.
</details>

<details><summary>3. How do you find out what a script is doing when it goes wrong?</summary>

Run `bash -x script.sh` to see each command with its real values, or put `set -x` and `set +x` around the part you doubt. ShellCheck finds many mistakes without running anything.
</details>

<details><summary>4. Why use mktemp instead of /tmp/myscript.tmp?</summary>

Two runs at the same time would use the same file. A fixed name in a shared folder also lets another user create it first, for example as a link to a file of yours.
</details>

### What does it print?

```bash
set -e
f() { false; echo "still here"; }
if f; then echo "yes"; fi
f
echo "end"
```

<details><summary>Answer</summary>

```text
still here
yes
```

Inside `if`, `set -e` is off, so `f` goes on after `false`. The second call is a normal one, so the script stops at `false`.
</details>

---

[Previous: Text processing](08-text-processing.md) · [Home](README.md) · [Next: Automation](10-automation.md)
