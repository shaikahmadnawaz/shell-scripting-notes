# Functions

## Recall

- A function is a named group of commands. Call it like any command: `backup /etc`.
- Inside it, `$1`, `$#` and `"$@"` are the function's own arguments. `$0` is still the script.
- Variables are global unless you write `local`.
- `return` sets the exit code, from 0 to 255. It does not hand back a value.
- To get a value out, print it and catch it with `$(...)`.

| You want | In the function | When you call it |
|---|---|---|
| Yes or no | `return 0` or `return 1` | `if is_up "$host"; then` |
| Text or a number | `echo "$result"` | `result=$(get_ip "$host")` |

## Commands

```bash
log()  { echo "$(date +%T) $*" >&2; }        # stderr, so it stays out of $(...)
die()  { log "ERROR: $*"; exit 1; }

is_number() { [[ $1 =~ ^[0-9]+$ ]]; }        # the last command sets the exit code

disk_used() {
  local path=${1:-/}
  df --output=pcent "$path" | tail -1 | tr -dc '0-9'
}

is_number "$1" || die "give me a number"
used=$(disk_used /)
if (( used > $1 )); then log "disk at ${used}%"; fi
```

Functions used by several scripts can go in their own file:

```bash
here=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)      # the folder this script is in
source "$here/lib.sh"
```

## Gotchas

- `return 300` gives 44, because exit codes wrap around at 256. Never return a count or a sum this way.
- `local x=$(command)` hides a failure, since `$?` is then the result of `local`. Use two lines: `local x`, then `x=$(command)`.
- Everything a function prints ends up in `$(...)`, including debug messages. Send those to stderr with `>&2`.
- Define a function before the line that calls it. Bash reads from top to bottom.
- `exit` in a function ends the whole script, but inside `$(...)` it ends only that subshell.
- A function called `test` or `ls` replaces the real command in your script. Inside it, `command ls` reaches the real one.
- Calls have no brackets or commas: `add 2 3`, not `add(2, 3)`.

## Lab

```bash
cd /tmp
name=outside
change() { name=inside; }
keep()   { local name=hidden; echo "in the function: $name"; }
keep   ; echo "after keep: $name"         # outside
change ; echo "after change: $name"       # inside

add_wrong() { return $(($1 + $2)); }
add_wrong 200 100 ; echo "wrong: $?"      # 44
add() { echo $(($1 + $2)); }
echo "right: $(add 200 100)"              # 300

noisy() { echo "working..."; echo 42; }
quiet() { echo "working..." >&2; echo 42; }
x=$(noisy) ; echo "[$x]"                  # the message got in
x=$(quiet) ; echo "[$x]"                  # only the value

hides() { local out=$(false); echo "exit code $?"; }
shows() { local out; out=$(false); echo "exit code $?"; }
hides                                     # 0
shows                                     # 1

cat > lib.sh <<'EOF'
is_even() { (( $1 % 2 == 0 )); }
EOF
cat > main.sh <<'EOF'
#!/usr/bin/env bash
source "$(dirname "${BASH_SOURCE[0]}")/lib.sh"
for n in 1 2 3 4; do if is_even "$n"; then echo "$n is even"; fi; done
EOF
cd / && bash /tmp/main.sh                 # finds lib.sh from any folder
```

## Quiz

<details><summary>1. How does a function give a string back?</summary>

It prints the string, and the caller catches it: `ip=$(get_ip web1)`. `return` only carries a number from 0 to 255.
</details>

<details><summary>2. What does local do, and why use it?</summary>

It keeps a variable inside the function. Without it, a function can change a variable with the same name somewhere else in the script.
</details>

<details><summary>3. What is the difference between return and exit?</summary>

`return` leaves the function and the script goes on. `exit` ends the script.
</details>

<details><summary>4. If you leave out return, what is the function's exit code?</summary>

That of the last command it ran.
</details>

### What does it print?

```bash
x=1
f() { x=2; local y=3; }
f
echo "$x ${y:-unset}"
```

<details><summary>Answer</summary>

```text
2 unset
```
</details>

```bash
greet() { echo "$# $1"; }
greet "Asha Rao" Pune
greet Asha Rao Pune
```

<details><summary>Answer</summary>

```text
2 Asha Rao
3 Asha
```
</details>

---

[Previous: Loops and arrays](05-loops-and-arrays.md) · [Home](README.md) · [Next: Redirection and pipes](07-redirection-and-pipes.md)
