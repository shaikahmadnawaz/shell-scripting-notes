# Conditions

## Recall

`if` runs a command and looks at its exit code. 0 is true, anything else is false. `[ ]` and `[[ ]]` are tests that set an exit code, and any other command can go after `if` too:

```bash
if grep -q error app.log; then
  echo "found errors"
elif [[ ! -f app.log ]]; then
  echo "no log file"
else
  echo "all fine"
fi
```

| | `[ ]` | `[[ ]]` | `(( ))` |
|---|---|---|---|
| For | Tests in plain `sh` | Tests in Bash | Numbers in Bash |
| Unquoted variables | Get split, can break it | Safe on the left side | No `$` needed |
| Extras | None | `&&`, `\|\|`, patterns, `=~` | `<`, `>`, `==`, `%`, `++` |

| Text | True when |
|---|---|
| `[[ $a == "$b" ]]` | Equal |
| `[[ $a != "$b" ]]` | Different |
| `[[ -z $a ]]` | Empty |
| `[[ -n $a ]]` | Not empty |
| `[[ $a == *.log ]]` | Matches the pattern |
| `[[ $a =~ ^[0-9]+$ ]]` | Matches the regular expression |

| Number | Means | File | True when |
|---|---|---|---|
| `-eq` | = | `-e` | It exists |
| `-ne` | ≠ | `-f` | It is a regular file |
| `-gt` | > | `-d` | It is a folder |
| `-ge` | ≥ | `-s` | It is not empty |
| `-lt` | < | `-r`, `-w`, `-x` | You can read, write, run it |
| `-le` | ≤ | `-L` | It is a symbolic link |

`a && b` runs `b` only if `a` worked. `a || b` runs `b` only if `a` failed.

## Commands

```bash
if (( usage > 80 )); then echo "disk is filling up"; fi
if [[ -f $file && -r $file ]]; then cat "$file"; fi
if ! command -v jq >/dev/null; then echo "please install jq" >&2; exit 1; fi

mkdir -p /tmp/out && cd /tmp/out
cd /data || exit 1                # stop if the folder is missing

case $1 in
  start|up)  echo "starting" ;;
  stop)      echo "stopping" ;;
  *.log)     echo "a log file" ;;
  *)         echo "usage: $0 start|stop" >&2; exit 2 ;;
esac
```

## Gotchas

- `[ $a > $b ]` does not compare anything. `>` redirects, so it creates a file named after the value of `b` and is true. Use `-gt` or `(( a > b ))`.
- Inside `[[ ]]`, `<` and `>` compare as text, so `[[ 10 > 9 ]]` is false. Use `-gt` for numbers.
- Spaces are required: `[[ $a == 1 ]]`. `[[$a == 1]]` is "command not found".
- `[ $name = asha ]` breaks when `name` is empty. Quote it, or use `[[ ]]`.
- `a && b || c` is not if/else. If `b` fails, `c` runs too.
- Do not quote the pattern on the right of `==` or `=~`. In quotes it is plain text.
- `if [ false ]` is true, because `[` with one word only checks that the word is not empty. Write `if false`.

## Lab

```bash
mkdir -p /tmp/cond && cd /tmp/cond
a=4 ; b=10
if [ $a > $b ]; then echo "4 is greater than 10?"; fi
ls                                        # a file called 10 was created
rm 10
(( a > b )) || echo "no, it is not"

cat > check.sh <<'EOF'
#!/usr/bin/env bash
if [[ ! $1 =~ ^[0-9]+$ ]]; then echo "$1: not a number"
elif (( $1 % 2 == 0 )); then echo "$1: even"
else echo "$1: odd"
fi
EOF
for n in 7 10 abc -3; do bash check.sh "$n"; done

cat > what.sh <<'EOF'
#!/usr/bin/env bash
if   [[ -d $1 ]]; then echo "$1 is a folder"
elif [[ -s $1 ]]; then echo "$1 is a file with content"
elif [[ -e $1 ]]; then echo "$1 is empty or special"
else echo "$1 does not exist"
fi
EOF
touch empty
for f in /etc /etc/passwd empty nothing; do bash what.sh "$f"; done

name=""
[ $name = asha ]                          # error
[[ $name = asha ]] ; echo "no error, exit code $?"
```

`check.sh` says -3 is not a number. Change the expression so that a minus sign is allowed.

<details><summary>Answer</summary>

`^-?[0-9]+$`
</details>

## Quiz

<details><summary>1. What is the difference between [ ] and [[ ]]?</summary>

`[` is an ordinary command that works in every shell, so variables inside it must be quoted. `[[ ]]` is Bash syntax. It does not split variables, and it adds patterns, regular expressions, `&&` and `||`.
</details>

<details><summary>2. How do you check whether a command worked?</summary>

Put it straight after `if`: `if cp a b; then ...`. You do not need to compare `$?` with 0.
</details>

<details><summary>3. How do you check whether a program is installed?</summary>

`command -v jq >/dev/null`. It works in every shell and its exit code tells you the answer.
</details>

<details><summary>4. When is case better than if?</summary>

When you compare one value with several fixed options or patterns, for example `start`, `stop` and `restart`.
</details>

### What does it print?

```bash
a=4 b=10
if [[ $a > $b ]]; then echo "text: bigger"; fi
if (( a > b )); then echo "number: bigger"; fi
true && false || echo "or"
```

<details><summary>Answer</summary>

```text
text: bigger
or
```

As text, "4" comes after "1". The last line shows why `a && b || c` is not an if/else.
</details>

---

[Previous: Arguments and input](03-arguments-and-input.md) · [Home](README.md) · [Next: Loops and arrays](05-loops-and-arrays.md)
