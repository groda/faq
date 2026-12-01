# task

The `task` command runs named jobs defined in a `Taskfile.yml` (or `Taskfile.yaml`). It is a third-party tool from the go-task project, not a standard Unix utility. It does not compile code by itself, does not replace a shell, and does not exist on a minimal system until you install the binary. On Linux and macOS the behavior is the same because it is a single static binary. BusyBox does not provide it. Arguments after the task name are treated as task names unless you put `--` first; everything after `--` becomes the special `CLI_ARGS` variable. Exit status is 0 when the selected tasks succeed. It is non-zero when a task is missing, a command fails, a required variable is absent, or the Taskfile cannot be read. Use `--exit-code` if you need the exact status of the underlying command instead of Task's own codes.

Basic form: task

With no arguments it runs the task named `default` if one exists. Otherwise it tells you no tasks are available.

## List the tasks that have descriptions

Also asked as: task --list; task -l; show tasks; what can I run; list taskfile; available tasks

`task --list` (or the short form `-l`) prints every task that has a `desc:` field, one per line, with the description. Tasks without a description are omitted. Internal tasks never appear. The command prints nothing useful if the Taskfile is missing or empty of described tasks.

```sh
task --list
```

People expect every task, including helpers. Use `--list-all` for those. People also run `task` with no arguments and hope for a list; that only happens when no `default` task exists. A Taskfile that lives in a parent directory is still found if you are inside a subdirectory, unless you pass `--dir`.

## List every task including those without descriptions

Also asked as: task --list-all; task -a; list all tasks; show hidden tasks; every task name

`task --list-all` (or `-a`) prints every non-internal task, whether or not it has a `desc:`. The output is still human-readable lines. Combine it with `--json` if you need a machine-readable form.

```sh
task --list-all
```

People use `--list` and wonder why a helper task is invisible. The short form `-a` is the one that shows everything. Internal tasks stay hidden even with this flag; that is intentional so they cannot be called from the command line.

## Run a named task

Also asked as: task build; run a task; execute task; task test; how to run taskfile

`task build` looks up the task named `build` and runs its commands. Several names run in the order given: `task lint test`. If the task declares `sources` and `generates` and nothing has changed, Task prints that it is up to date and skips the commands. The working directory is the directory that contains the Taskfile unless the task itself sets `dir:`.

```sh
task -- build
```

People type `task -build` and get a flag error. The task name is a positional argument. People also expect the shell environment from their login to be present; only variables exported by the Taskfile or the calling process are visible. A missing task produces a non-zero status and a message that names the missing task.

## Create a starter Taskfile

Also asked as: task --init; task -i; new taskfile; generate Taskfile.yml; initialize task

`task --init` (or `-i`) writes a minimal `Taskfile.yml` in the current directory. The file contains a `version: '3'` key and a sample `default` task. If a Taskfile already exists the command refuses to overwrite it and exits non-zero.

```sh
task --init
```

People run it inside a subdirectory and then cannot find the file. It always writes into the current working directory. The generated file is only a starting point; you still have to edit the tasks. On some systems the file is named `Taskfile.yaml` instead of `.yml`; Task accepts either.

## Force a task that looks up to date

Also asked as: task --force; task -f; force rebuild; ignore up to date; always run task

`task --force build` (or `-f`) runs the task even when the checksums or timestamps of its `sources` and `generates` say nothing has changed. The flag applies to the tasks you name on the command line and to any dependencies they pull in.

```sh
task --force -- build
```

People add `--force` and still see the task skipped. The flag only overrides the fingerprint check; a failing `precondition` or a `status` command that returns zero will still prevent the run. People also confuse it with Make's `-B`. The two tools use different up-to-date mechanisms, so the flag names are not interchangeable.

## Preview the commands without running them

Also asked as: task --dry; task -n; dry run; what would task run; print commands

`task --dry build` (or `-n`) resolves variables and prints the commands that would be executed, in order, without running them. Dependencies are expanded. The output is the same lines Task would normally echo before each command.

```sh
task --dry -- build
```

People expect a full shell trace. The dry run still evaluates templates and dynamic `sh:` variables, so a variable that shells out will still execute. People also use it to debug quoting and then copy the printed line; the printed form is already expanded, so re-quoting it can break the real run.

## Watch files and re-run a task

Also asked as: task --watch; task -w; watch mode; rerun on change; task watch

`task --watch build` (or `-w`) runs the task once, then watches the files listed in `sources`. When any of them changes it runs the task again. The default interval is five seconds; change it with `--interval`. The process stays in the foreground until you interrupt it.

```sh
task --watch -- build
```

People list files under `generates` and expect them to be watched. Only `sources` are watched. People also leave the watch running in a CI job; the process never exits. A task without `sources` has nothing to watch and simply runs once.

## Run several tasks at the same time

Also asked as: task --parallel; task -p; run tasks in parallel; concurrent tasks; parallel build

`task --parallel lint test` (or `-p`) starts the named tasks concurrently instead of one after another. Dependencies of each task still run first. The overall status is non-zero if any task fails. There is also a `--concurrency` flag that limits how many tasks may run at once.

```sh
task --parallel -- lint test
```

People put `--parallel` on a single task and expect its internal commands to run in parallel. The flag only affects the tasks named on the command line. Commands inside one task stay sequential unless you use a `deps` list, which does run in parallel by default. Output from parallel tasks is interleaved unless you set an output style.

## Use a Taskfile that is not in the current directory

Also asked as: task --taskfile; task -t; different taskfile; task -t path; custom Taskfile

`task --taskfile path/Taskfile.yml build` (or `-t`) loads the named file instead of searching for `Taskfile.yml` in the current directory or its parents. The file can be a local path. Remote URLs are accepted only when the experiment is enabled and you trust the source.

```sh
task --taskfile -- 'path/Taskfile.yml'
```

People pass a directory and expect Task to find the file inside it. The argument must be the file itself. People also combine it with `--dir` and get confused about which path is which: `--taskfile` chooses the file, `--dir` chooses the working directory for the commands.

## Change the directory the commands run in

Also asked as: task --dir; task -d; run in directory; cwd for task; change working directory

`task --dir /some/path build` (or `-d`) makes every command run as if the shell had first `cd`'d to that path. It overrides the directory that contains the Taskfile. A task can still set its own `dir:` key; that value is relative to the `--dir` you supplied.

```sh
task --dir -- /some/path
```

People set `--dir` and then wonder why relative paths inside the Taskfile broke. Paths in `sources` and `generates` are resolved against the task's directory, not the original shell directory. People also confuse it with a shell `cd` that would persist; each command still starts a fresh shell, so a `cd` inside one command does not affect the next.

## Pass variables from the command line

Also asked as: task VAR=value; set variable; override var; task ENV=prod; pass vars

`task ENV=prod deploy` sets the variable `ENV` for that run. The value is visible inside templates as `{{.ENV}}` and, if you also put it in an `env:` block, as a real environment variable for the commands. Command-line variables override values defined in the Taskfile.

```sh
task -- ENV=prod deploy
```

People write `task deploy ENV=prod` and the assignment is treated as another task name. The `VAR=value` pairs must appear before the task names, or after `--` if you want them in `CLI_ARGS`. A variable defined with a constant inside the task itself ignores the command-line value; put the default in the global `vars:` block or use a template default if you need the override to work.

## Pass extra arguments to the task

Also asked as: task -- args; CLI_ARGS; extra arguments; task build -- --foo; forward args

Anything after a `--` is collected into the special variable `CLI_ARGS`. Inside the Taskfile you expand it with `{{.CLI_ARGS}}`. This is the way to forward flags to the underlying program without Task interpreting them.

```sh
task -- build -- --verbose
```

People put flags after the task name without the `--` and Task tries to treat them as more tasks or as its own flags. The `--` is required. People also expect `CLI_ARGS` to be an array they can index; it is a single string. Split it yourself if you need separate words.

## Show a short summary of one task

Also asked as: task --summary; what does this task do; task summary; describe task; task info

`task --summary build` prints the task's description, its dependencies, its sources and generates, and the commands it will run. It does not execute the task. The output is useful when you want to see the expanded form of a complex task.

```sh
task --summary -- build
```

People run it on a task that has no `desc:` and get almost nothing. The summary is built from the fields that are present. People also expect it to show the result of dynamic variables; those are evaluated, so a `sh:` variable will run during the summary.

## Check whether a task is already up to date

Also asked as: task --status; is task up to date; status check; exit if dirty; fingerprint status

`task --status build` exits 0 if the task is up to date and non-zero if it would run. It does not execute the commands. This is the flag scripts use to decide whether to do more work.

```sh
task --status -- build
```

People expect a human-readable message. The command is silent on success and only prints when something is wrong. People also use it on a task that has no `sources` or `status` command; such a task is always considered out of date, so the exit status is non-zero.

## Silence the command echo

Also asked as: task --silent; task -s; quiet task; no echo; hide commands

`task --silent build` (or `-s`) suppresses the `task: [name] command` lines that Task normally prints before each command. The output of the commands themselves is still shown. A task can also set `silent: true` inside the Taskfile for the same effect.

```sh
task --silent -- build
```

People add `--silent` and still see the command because the task itself prints it, or because a dependency does not inherit the flag. The flag applies to the tasks you start from the command line. People also expect it to hide stderr; it only hides Task's own prefix lines.

## See the version of the task binary

Also asked as: task --version; which task; task version; go-task version

`task --version` prints the version string and exits. It does not read a Taskfile. Use it to confirm you are not running an ancient binary that lacks a flag you need.

```sh
task --version
```

People confuse it with the `version:` key inside the Taskfile. That key is the minimum Task version the file requires, not the version of the binary. A mismatch produces an error when you try to run any task, not when you ask for `--version`.

## Run the global Taskfile from your home directory

Also asked as: task --global; task -g; home taskfile; global tasks; personal tasks

`task --global backup` (or `-g`) looks for `Taskfile.yml` in your home directory instead of the current project. The commands still run in the home directory unless a task sets `dir:`. This is how people keep a personal set of utility tasks.

```sh
task --global -- backup
```

People expect the global file to see the project they are currently in. By default the working directory is `$HOME`. Set `dir: '{{.USER_WORKING_DIR}}'` inside the global task if you need it to operate on the place you invoked `task` from. The flag is ignored if no home Taskfile exists.

## Get machine-readable task names

Also asked as: task --list --json; task --json; json list of tasks; script task list

`task --list --json` (or with `--list-all`) emits a JSON array of task objects instead of the usual text lines. Each object contains the name and the description. This is the form you pipe to `jq` or a completion script.

```sh
task --list --json
```

People add `--json` without `--list` and get an error. The flag only applies to the listing commands. People also expect the JSON to contain the full command list; it is only the summary fields used for display.

## Understand why a command's exit code disappeared

Also asked as: task exit code; exit status 0 on failure; --exit-code; nested task status; ignore_error exit

By default Task maps any command failure to its own non-zero status (often 201). The original exit code of the command is not preserved unless you pass `--exit-code`. Even then, a failure inside a nested task called with `task:` may still be wrapped. A task that sets `ignore_error: true` forces the overall status back to 0.

```sh
task --exit-code -- test
```

People write `set -e` scripts that call `task` and are surprised when a failing test still lets the script continue. The wrapper status is the reason. People also set `ignore_error` so a cleanup task can run, then discover the whole job reports success. Capture the status yourself or avoid `ignore_error` if the caller must see the failure.
