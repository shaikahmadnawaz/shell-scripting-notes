# Variables and quoting

## Recall

- Set with `name=value`, with no spaces around `=`. Read with `"$name"`.
- Everything is text. Bash does arithmetic only where you ask for it, and only with whole numbers.
- A normal variable belongs to this shell. `export` also passes it to the programs you start.
- Without quotes, Bash splits a value at spaces and expands `*` in it. Put double quotes around every variable unless you want that.

| Written as | Result |
|---|---|
| `"$name"` | The value, kept as one piece |
| `$name` | The value, split at spaces and with `*` expanded |
| `'$name'` | The text `$name` itself |
| `"${name}_old"` | Braces show where the name ends |
| `$(command)` | The output of a command |
| `$((a + b))` | The result of a sum |

| Expansion | Gives |
|---|---|
| `${v:-text}` | `text` if `v` is unset or empty |
| `${v:=text}` | The same, and also sets `v` |
| `${v:?message}` | Stops the script with an error if `v` is unset or empty |
| `${#v}` | Length |
| `${v:0:3}` | The first three characters |
| `${v#pattern}`, `${v##pattern}` | Removes the shortest or longest match from the start |
| `${v%pattern}`, `${v%%pattern}` | Removes the shortest or longest match from the end |
| `${v/old/new}`, `${v//old/new}` | Replaces the first match, or all of them |
| `${v^^}`, `${v,,}` | Upper case, lower case |

To remember which is which: on a US keyboard `#` is left of `$` and `%` is right of it. `#` cuts from the left, `%` from the right.

## Commands

```bash
name="Asha"
readonly max=5                    # cannot be changed later
export APP_ENV=prod               # programs started from here can see it
APP_ENV=test ./run.sh             # set for this one command only
unset name

today=$(date +%F)                 # 2026-01-31
count=$((count + 1))
half=$(awk 'BEGIN { print 5 / 2 }')      # Bash cannot do decimals

path=/var/log/app.log
echo "${path##*/}"                # app.log, like basename
echo "${path%/*}"                 # /var/log, like dirname
printf '%-10s %5d\n' "disk" 42    # columns, more predictable than echo
env | sort                        # everything that is exported
```

## Gotchas

- `name = Asha` tries to run a command called `name`.
- `$name_old` reads a variable called `name_old`. Write `${name}_old`.
- **`rm -rf "$dir"/*` deletes from `/` if `dir` is empty.** Write `rm -rf "${dir:?}"/*`, which stops with an error instead.
- Numbers with a leading zero are read as octal, so `$((08))` is an error. This happens with hours and months from `date`. Use `$((10#$month))`.
- `$((5 / 2))` is 2. Bash drops the rest.
- Do not use upper case for your own variables unless you export them. You could overwrite `PATH`, `HOME` or `USER`.
- Do not write passwords in a script. Read them from the environment or a secret store.

## Lab

```bash
cd /tmp && mkdir -p quotes && cd quotes
file="my report.txt"
touch $file ; ls -1                       # two files: my, report.txt
rm my report.txt
touch "$file" ; ls -1                     # one file

star="*"
echo $star                                # expands to file names
echo "$star"                              # a star

color=blue
bash -c 'echo "child sees: [$color]"'     # empty
export color
bash -c 'echo "child sees: [$color]"'     # blue

echo "${city:-not set}"
( : "${city:?is required}" ; echo "never printed" )
month=08
echo $((month + 1))                       # error: 08 is not octal
echo $((10#$month + 1))                   # 9
```

## Quiz

<details><summary>1. What is the difference between single and double quotes?</summary>

Double quotes keep the value in one piece but still replace `$var`, `$(command)` and backslashes. Single quotes keep every character as it is.
</details>

<details><summary>2. What does export do?</summary>

It passes the variable to programs started from this shell. They get a copy, so a child cannot change the parent's variable.
</details>

<details><summary>3. How do you give a variable a default value?</summary>

`port=${PORT:-8080}` uses 8080 when `PORT` is unset or empty.
</details>

<details><summary>4. Why is $(command) better than backticks?</summary>

It does the same thing, but it is easier to read and can be nested without escaping.
</details>

### What does it print?

```bash
file=/var/log/nginx/access.log.gz
echo "${file##*/}"
echo "${file%/*}"
echo "${file%.gz}"
echo "${file%%.*}"
```

<details><summary>Answer</summary>

```text
access.log.gz
/var/log/nginx
/var/log/nginx/access.log
/var/log/nginx/access
```
</details>

```bash
name="a    b"
echo $name
echo "$name"
echo '$name'
```

<details><summary>Answer</summary>

```text
a b
a    b
$name
```

Without quotes, `echo` gets two separate words and joins them with one space.
</details>

---

[Previous: Your first script](01-first-script.md) · [Home](README.md) · [Next: Arguments and input](03-arguments-and-input.md)
