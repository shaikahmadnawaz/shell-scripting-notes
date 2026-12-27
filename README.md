# Shell Scripting Notes

Bash scripting notes for DevOps work and interviews, from a first script to jobs that run on their own.

Each topic starts with a short summary, then the commands, the mistakes people usually make, a lab you can paste into a container, and a quiz with the answers hidden. Most quizzes end with a few lines of Bash where you say what they print.

## How to revise

If you are new to scripting, go through 01 to 10 in order and run every lab, then do the tasks in 11 without looking at the solutions.

If you already know it, start with "What does it print?" at the end of each quiz, and read the notes only for the ones you got wrong. After that, pick two or three tasks from [Practice](11-practice.md) and write them from memory.

With five minutes left before an interview, read the [cheatsheet](cheatsheet.md).

## Topics

| # | Topic | Covers |
|---|---|---|
| | Basics | |
| 01 | [Your first script](01-first-script.md) | Shebang, running it, exit codes |
| 02 | [Variables and quoting](02-variables-and-quoting.md) | Quotes, defaults, cutting strings, arithmetic |
| 03 | [Arguments and input](03-arguments-and-input.md) | `$1`, `"$@"`, getopts, read |
| 04 | [Conditions](04-conditions.md) | if, tests, case |
| 05 | [Loops and arrays](05-loops-and-arrays.md) | for, while read, until, arrays |
| 06 | [Functions](06-functions.md) | Arguments, local, return values |
| | Data | |
| 07 | [Redirection and pipes](07-redirection-and-pipes.md) | stdout, stderr, here documents, pipefail |
| 08 | [Text processing](08-text-processing.md) | grep, sed, awk, sort, jq |
| | Real scripts | |
| 09 | [Errors and debugging](09-errors-and-debugging.md) | set -euo pipefail, trap, ShellCheck |
| 10 | [Automation](10-automation.md) | cron, locks, ssh, curl, parallel jobs |
| 11 | [Practice](11-practice.md) | Ten tasks with solutions |

These notes assume you know basic Linux commands. If not, start with [linux-notes](https://github.com/shaikahmadnawaz/linux-notes). For networks, see [networking-notes](https://github.com/shaikahmadnawaz/networking-notes). For containers, see [docker-notes](https://github.com/shaikahmadnawaz/docker-notes).

## Lab machine

You need [Docker](https://docs.docker.com/get-started/get-docker/) on Windows, macOS or Linux. The labs run as root in an Ubuntu container that is deleted when you type `exit`. Start a new one for each lab:

```bash
docker run -it --rm ubuntu:24.04 bash
```

## Contributing

Found a mistake or have a better quiz question? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Further reading

The [Bash manual](https://www.gnu.org/software/bash/manual/bash.html) has every detail. [ShellCheck](https://www.shellcheck.net/) checks a script in the browser and explains each warning.

## License

[MIT](LICENSE)
