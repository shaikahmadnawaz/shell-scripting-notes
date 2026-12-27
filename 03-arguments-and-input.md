# Arguments and input

## Recall

| Variable | Holds |
|---|---|
| `$0` | The script's name, as it was called |
| `$1` to `$9`, `${10}` | The arguments |
| `$#` | How many there are |
| `"$@"` | All of them, each kept separate |
| `"$*"` | All of them joined into one string |
| `$?` | Exit code of the last command |
| `$$` | Process ID of the script |
| `$!` | Process ID of the last background job |

- `shift` drops `$1` and moves the rest down by one.
- `getopts` reads short options such as `-v` and `-n 5`. In its list, a colon after a letter means the option takes a value.
- `read` takes one line of input. Always add `-r`, or it treats backslashes as special.
- Check the arguments first. If they are wrong, print the usage to stderr and exit with a code other than 0.

## Commands

```bash
#!/usr/bin/env bash
# greet.sh: greet someone, one or more times

usage() { echo "usage: $0 [-n times] [-l] name" >&2; exit 2; }

times=1
loud=false
while getopts "n:l" opt; do
  case $opt in
    n) times=$OPTARG ;;
    l) loud=true ;;
    *) usage ;;
  esac
done
shift $((OPTIND - 1))             # drop the options, keep the rest
[[ $# -eq 1 ]] || usage

text="Hello $1"
if $loud; then text=${text^^}; fi
for ((i = 0; i < times; i++)); do echo "$text"; done
```

```bash
read -rp "Name: " name            # ask, then wait
read -rsp "Password: " pass       # do not show what is typed
read -rt 10 answer                # give up after 10 seconds
IFS=, read -r user role <<< "asha,admin"      # split one line at commas
```

For long options such as `--name`, loop over the arguments yourself:

```bash
while [[ $# -gt 0 ]]; do
  case $1 in
    --name) name=$2; shift 2 ;;
    --dry-run) dry=true; shift ;;
    --) shift; break ;;
    -*) echo "unknown option: $1" >&2; exit 2 ;;
    *) break ;;
  esac
done
```

## Gotchas

- `$10` is `$1` followed by a zero. Write `${10}`.
- Use `"$@"` with the quotes. Without them, an argument like `my file.txt` becomes two.
- A password given as an argument shows up in `ps` and in your shell history. Use `read -s`, an environment variable or a file.
- `read` waits forever when there is nobody to type, for example in cron or CI. Offer an option instead, or use `-t`.
- Forgetting `shift $((OPTIND - 1))` leaves the options in `$1`.
- `getopts` stops at the first argument that is not an option, so options have to come before names.

## Lab

```bash
cd /tmp
cat > args.sh <<'EOF'
#!/usr/bin/env bash
echo "script $0 got $# arguments"
for a in "$@"; do echo "  [$a]"; done
EOF
bash args.sh one "two words" three
bash args.sh *                            # Bash expands * before the script starts

cat > greet.sh <<'EOF'
#!/usr/bin/env bash
usage() { echo "usage: $0 [-n times] [-l] name" >&2; exit 2; }
times=1
loud=false
while getopts "n:l" opt; do
  case $opt in
    n) times=$OPTARG ;;
    l) loud=true ;;
    *) usage ;;
  esac
done
shift $((OPTIND - 1))
[[ $# -eq 1 ]] || usage
text="Hello $1"
if $loud; then text=${text^^}; fi
for ((i = 0; i < times; i++)); do echo "$text"; done
EOF
bash greet.sh Asha
bash greet.sh -l -n 2 Asha
bash greet.sh ; echo "exit code $?"       # usage, 2
bash greet.sh -x Asha                     # unknown option, then usage

echo "asha,admin" | { IFS=, read -r user role; echo "$user is $role"; }
```

Change `greet.sh` so that `-g` sets a different greeting. The letter needs a colon in the `getopts` list.

## Quiz

<details><summary>1. What is the difference between "$@" and "$*"?</summary>

`"$@"` gives each argument as its own word. `"$*"` joins them all into one word. To pass arguments on to another command, use `"$@"`.
</details>

<details><summary>2. How do you make sure a script gets exactly two arguments?</summary>

`[[ $# -eq 2 ]] || { echo "usage: $0 source target" >&2; exit 2; }`
</details>

<details><summary>3. In getopts "ab:c", which option takes a value?</summary>

`-b`, because of the colon after it. The value is in `$OPTARG`.
</details>

<details><summary>4. Why print usage errors to stderr?</summary>

So they do not get mixed into the output when someone pipes it to another command or saves it in a file.
</details>

### What does it print?

```bash
set -- "one two" three
echo $#
for a in "$@"; do echo "[$a]"; done
for a in $@; do echo "<$a>"; done
```

<details><summary>Answer</summary>

```text
2
[one two]
[three]
<one>
<two>
<three>
```

`set --` replaces the arguments, which is handy for trying things out.
</details>

---

[Previous: Variables and quoting](02-variables-and-quoting.md) · [Home](README.md) · [Next: Conditions](04-conditions.md)
