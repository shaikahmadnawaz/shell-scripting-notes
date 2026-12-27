# Text processing

## Recall

| Tool | Use it to |
|---|---|
| `grep` | Keep the lines that match |
| `cut` | Take columns split by one fixed character |
| `tr` | Replace or delete single characters |
| `sort`, `uniq` | Order lines, remove or count repeats |
| `sed` | Find and replace, delete or print some lines |
| `awk` | Work with columns, sums and conditions |
| `jq` | Read and change JSON |
| `xargs` | Turn lines of input into arguments |

In `awk`, `$1` is the first column, `$NF` the last, `$0` the whole line and `NR` the line number. A program is `condition { action }`. `BEGIN` runs before the first line and `END` after the last.

| Regular expression | Matches |
|---|---|
| `^`, `$` | Start, end of the line |
| `.` | Any one character |
| `*`, `+`, `?` | 0 or more, 1 or more, 0 or 1 of the thing before |
| `[0-9]`, `[^0-9]` | A digit, anything but a digit |
| `(a\|b)` | a or b |
| `{3}` | Exactly 3 times |

`+`, `?`, `|`, `()` and `{}` need `grep -E` or `sed -E`.

## Commands

```bash
grep -i error app.log             # ignore case
grep -v '^#' app.conf             # lines that do not match
grep -c 500 access.log            # count matching lines
grep -oE '[0-9]+ms' app.log       # only the matching part
grep -rn "TODO" src/              # search a folder, with line numbers

cut -d: -f1,7 /etc/passwd         # user and shell
tr 'a-z' 'A-Z' < file
tr -d '\r' < windows.txt > unix.txt
sort -k2 -n file                  # by the second column, as numbers
sort file | uniq -c | sort -rn | head       # most common lines

sed 's/old/new/g' file            # print with replacements
sed -i.bak 's/port=80/port=8080/' app.conf  # change the file, keep a copy
sed -n '10,20p' file              # only lines 10 to 20
sed '/^$/d' file                  # drop empty lines
sed "s|/old/path|$new|" file      # another separator, when there are slashes

awk '{ print $1, $NF }' file
awk -F: '$3 >= 1000 { print $1 }' /etc/passwd
awk '{ sum += $2 } END { print sum, sum / NR }' file
awk -v limit=80 '$5+0 > limit' data.txt     # pass a shell value in with -v

jq -r '.items[].name' data.json   # -r prints without quotes
jq '.[] | select(.age > 30)' people.json
jq -n --arg name "$name" '{name: $name}'    # build JSON safely

find . -name '*.tmp' -print0 | xargs -0 rm -f      # safe with spaces
```

## Gotchas

- `uniq` only removes repeats that are next to each other. Run `sort` first.
- `cut` does not treat several spaces as one. Use `awk` for output like that of `ps` or `df`.
- `grep` exits with 1 when nothing matches, which ends a script that uses `set -e`. Write `grep ... || true` if that is fine.
- `ps -ef | grep nginx` also finds the `grep` itself. Use `pgrep -a nginx`.
- `.` in a pattern matches any character, so `10.0.0.1` also matches `10a0b0c1`. Escape it (`10\.0\.0\.1`) or use `grep -F`.
- Put `awk` and `sed` programs in single quotes. In double quotes Bash replaces `$1` first.
- `sed -i` works differently on macOS, where it needs `sed -i ''`. `sed -i.bak` works on both.
- `sort` compares as text, so 10 comes before 9. Use `-n`, or `-h` for sizes such as 2G.

## Lab

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y jq
mkdir -p /tmp/text && cd /tmp/text
cat > access.log <<'EOF'
10.0.0.5 GET /index.html 200 120
10.0.0.7 GET /login 500 900
10.0.0.5 GET /about.html 200 80
10.0.0.9 POST /login 200 310
10.0.0.5 GET /missing 404 15
10.0.0.7 GET /login 500 870
EOF
grep -c ' 500 ' access.log                              # 2
awk '{ print $1 }' access.log | sort | uniq -c | sort -rn        # requests per IP
awk '$4 >= 500 { print $1, $3 }' access.log             # who got server errors
awk '{ sum += $5 } END { print "average:", sum / NR, "ms" }' access.log
awk '{ n[$4]++ } END { for (c in n) print c, n[c] }' access.log | sort
sed -E 's/^([0-9]+\.[0-9]+)\.[0-9]+\.[0-9]+/\1.x.x/' access.log | head -2      # hide part of the IP

printf 'port=80\n# note\n\nhost=web\n' > app.conf
sed -i.bak 's/^port=.*/port=8080/' app.conf
diff app.conf.bak app.conf
grep -vE '^(#|$)' app.conf                              # only the real settings

echo '[{"name":"web1","up":true},{"name":"db1","up":false}]' > hosts.json
jq -r '.[] | select(.up | not) | .name' hosts.json      # db1
jq length hosts.json
```

Before you look at the commands again, try to print the slowest request from `access.log`.

<details><summary>Answer</summary>

`sort -k5 -rn access.log | head -1`
</details>

## Quiz

<details><summary>1. How do you find the 10 IP addresses with the most requests in a log?</summary>

`awk '{ print $1 }' access.log | sort | uniq -c | sort -rn | head`
</details>

<details><summary>2. When do you use awk instead of cut?</summary>

When columns are separated by a varying number of spaces, or when you need conditions or sums.
</details>

<details><summary>3. How do you change a value in a config file from a script?</summary>

`sed -i.bak 's/^port=.*/port=8080/' app.conf`. Matching the whole line means it works whatever the old value was, and running it twice does no harm.
</details>

<details><summary>4. Why not build JSON with echo?</summary>

A quote or a backslash in a value breaks the JSON. `jq -n --arg` escapes it for you.
</details>

### What does it print?

```bash
printf '%s\n' b a b | uniq | wc -l
printf '%s\n' b a b | sort | uniq | wc -l
printf '%s\n' 10 9 100 | sort | head -1
echo "a  b" | cut -d' ' -f2
echo "a  b" | awk '{ print $2 }'
```

<details><summary>Answer</summary>

```text
3
2
10

b
```

`cut` prints an empty line, because there is nothing between the two spaces.
</details>

---

[Previous: Redirection and pipes](07-redirection-and-pipes.md) · [Home](README.md) · [Next: Errors and debugging](09-errors-and-debugging.md)
