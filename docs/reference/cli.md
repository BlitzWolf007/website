---
icon: lucide/terminal
---

# Command Line

```text
chariot [--local-config-format <FORMAT>] [--local-config <PATH>] <COMMAND>
```

`chariot --help` and `chariot <COMMAND> --help` print the same information in the terminal.

| Command                             | What it does                                                   |
| ----------------------------------- | -------------------------------------------------------------- |
| [`build`](#chariot-build)           | Build packages without installing them                         |
| [`install`](#chariot-install)       | Build packages and install them into a directory               |
| [`lookup`](#chariot-lookup)         | Print the store path of an already built package               |
| [`logs`](#chariot-logs)             | List recent runs, or print the logs of one                     |
| [`exec`](#chariot-exec)             | Run a command inside a build environment                       |
| [`lsp`](#chariot-lsp)               | Run a language server inside a package's build environment     |
| [`gc`](#chariot-gc)                 | Garbage collect the cache and rootfs according to the gc config |
| [`purge`](#chariot-purge)           | Delete cached data from the cache and rootfs                   |
| [`cache`](#chariot-cache)           | Inspect the cache                                              |
| [`rootfs`](#chariot-rootfs)         | Set up and inspect the rootfs                                  |
| [`support`](#chariot-support)       | Editor support, shell completions and licenses                 |

## Global options

These go before the command.

| Option                           | Description                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------ |
| `--local-config-format <FORMAT>` | `toml` or `json`. Format of the [local config](local-config.md), and with it its default path.   |
| `--local-config <PATH>`          | Read the local config from `<PATH>`. Requires `--local-config-format`.                           |

## Common options

Options shared by several commands. Each command lists which of them it takes.

| Option                        | Environment variable          | Default                  | Description                                                                                                     |
| ----------------------------- | ----------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `--arch <ARCH>`               | `CHARIOT_ARCH`                | required                 | Target architecture.                                                                                            |
| `-o`, `--option <KEY=VALUE>`  | `CHARIOT_OPTIONS`             |                          | A user option, read in the config as [`chariot.options`](lua.md#the-chariot-table). Repeatable, and accepts comma separated lists. |
| `--allow-new-profiles`        |                               |                          | Accept a new [profile](caching.md#profiles) without asking for confirmation.                                    |
| `--cache <PATH>`              | `CHARIOT_CACHE_PATH`          | `.chariot-cache`         | The [cache directory](caching.md#the-cache-directory).                                                          |
| `--project-config <PATH>`     | `CHARIOT_PROJECT_CONFIG_PATH` | `./chariot_project.toml` | The [project config](project-config.md). Its directory is the project root.                                     |
| `--rootfs <PATH>`             | `CHARIOT_ROOTFS_PATH`         | `.chariot-rootfs`        | The [rootfs](rootfs.md) directory.                                                                              |
| `-j`, `--parallelism <N>`     |                               | available cores          | Total job budget shared by all builds through a jobserver. See [Parallelism](scripts.md#parallelism).           |
| `--simple-output`             |                               |                          | Report progress as plain log lines instead of progress bars. The default when stderr is not a terminal.         |
| `--keep-going`                |                               |                          | Keep building unrelated packages after a failure instead of stopping at the first one.                          |

The commands that build take all of them. The rest take a subset:

| Command                                                 | Takes                                                                         |
| ------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `build`, `install`, `exec`, `lsp`                       | All common options                                                            |
| `logs`, `lookup`                                        | `--arch`, `-o`, `--allow-new-profiles`, `--cache`, `--project-config`         |
| `gc`                                                    | `--cache`, `--rootfs`, `--project-config`                                     |
| `purge`                                                 | `--cache`, `--rootfs`                                                         |
| `cache`                                                 | `--cache`                                                                     |
| `rootfs`                                                | `--rootfs`                                                                    |

## `chariot build`

```text
chariot build [OPTIONS] [--tool] <PACKAGES>...
```

Build the given packages and stop once they are in the store. Dependencies are built first.

| Option   | Description                                              |
| -------- | -------------------------------------------------------- |
| `--tool` | The names refer to host tools instead of target packages. |

## `chariot install`

```text
chariot install [OPTIONS] [--tool] [--force] <PACKAGES>... <DEST>
```

Build the given packages, then install them into the directory `<DEST>`.

| Option    | Description                                                 |
| --------- | ----------------------------------------------------------- |
| `--tool`  | The names refer to host tools instead of target packages.   |
| `--force` | Install even if the package is already installed in `<DEST>`. |

## `chariot lookup`

```text
chariot lookup [OPTIONS] [--tool] <NAME>
```

Print the store path of an already built package and exit `0`, or exit `1` if it has not been built.
Never builds anything.

| Option   | Description                                              |
| -------- | -------------------------------------------------------- |
| `--tool` | The name refers to a host tool instead of a target package. |

## `chariot logs`

```text
chariot logs [OPTIONS] [<NAME> [<STEP>]]
```

Without `<NAME>`, list recent runs. With it, print the logs of the latest run of that package, tool,
source, rootfs version or package set hash. `<STEP>` limits the output to one
[step](scripts.md#logs).

| Option                 | Description                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------- |
| `-k`, `--kind <KIND>`  | Only consider logs of this kind: `pkg` (or `package`), `tool`, `source`, `rootfs`, `pkgset` or `depset`. |
| `-l`, `--list`         | List runs instead of printing their logs.                                           |
| `-r`, `--run <N>`      | Print the logs of the `N`th most recent run, `1` being the latest.                  |
| `-n`, `--tail <LINES>` | Only print the last `LINES` lines of each log.                                      |
| `-p`, `--path`         | Print the paths of the log files instead of their contents.                         |
| `-a`, `--all`          | List every run that is kept instead of only the most recent ones.                   |
| `--no-pager`           | Never pipe output through a pager.                                                  |

How many runs are kept is set by [`gc.logs`](local-config.md#garbage-collection).

## `chariot exec`

```text
chariot exec [OPTIONS] <COMMAND>
```

Assemble a build environment and run `<COMMAND>` in it with bash. Unlike a build, the environment
has network access unless `--isolate-network` is given.

| Option                                 | Description                                                                                                                                       |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--build-env <PACKAGE>`                | Reproduce the environment a target package builds in, with its build directory mounted read-only at `BUILD_DIR`. |
| `-b`, `--build-dir <DEST=PACKAGE>`     | Mount the build directory of a target package read-only at `DEST`. Repeatable.                                                                    |
| `-p`, `--native-pkg <PACKAGES>`        | Native packages to install, comma separated.                                                                                                      |
| `--tool <TOOLS>`                       | Host tools to install, comma separated.                                                                                                           |
| `--pkg <PACKAGES>`                     | Target packages to install into the sysroot, comma separated.                                                                                     |
| `--cwd <PATH>`                         | Working directory inside the environment. Defaults to `/`.                                                                                        |
| `-e`, `--env-var <KEY=VALUE>`          | Set an environment variable. Repeatable, and accepts comma separated lists.                                                                       |
| `-m`, `--mount <HOST=DEST[:ro][:file]>` | Bind mount `HOST` at `DEST`. `ro` makes it read-only, `file` marks `HOST` as a single file rather than a directory. Repeatable.                               |
| `--stdin`                              | Forward stdin into the environment.                                                                                                               |
| `--no-stdout`                          | Do not forward stdout from the environment.                                                                                                       |
| `--no-stderr`                          | Do not forward stderr from the environment.                                                                                                       |
| `--isolate-network`                    | Give the environment its own network namespace, as during a build.                                                                                |

## `chariot lsp`

```text
chariot lsp [OPTIONS] [-m <LOCAL=SOURCE>]... <LSP> <PACKAGE>
```

Run a language server inside the build environment of a target package, speaking the Language
Server Protocol over stdin and stdout. `<LSP>` is currently always `clangd`. The package must have
been built at least once, and the rootfs manifest must [provide](rootfs.md#binaries-chariot-needs)
the server's binary.

| Option                                 | Description                                                                         |
| -------------------------------------- | ----------------------------------------------------------------------------------- |
| `-m`, `--source-mappings <LOCAL=SOURCE>` | Treat the local directory `LOCAL` as the source named `SOURCE` when translating paths. Repeatable. |

## `chariot gc`

```text
chariot gc [--cache <PATH>] [--rootfs <PATH>] [--project-config <PATH>]
```

Re-evaluate the config for every known profile, then collect the cache and rootfs according to the
[gc config](local-config.md#garbage-collection). See
[Garbage collection](caching.md#garbage-collection) for what each category means.

## `chariot purge`

```text
chariot purge [--cache <PATH>] [--rootfs <PATH>] [CATEGORIES]
```

Delete everything in the given categories regardless of the gc config, or in all of them when none
is given. Anything currently in use is skipped.

| Option            | Deletes                                         |
| ----------------- | ----------------------------------------------- |
| `--profiles`      | Every known profile                             |
| `--store`         | Every store and ledger entry                    |
| `--build-dirs`    | Every build directory                           |
| `--logs`          | Every log                                       |
| `--depsets`       | Every cached dependency set                     |
| `--pkgsets`       | Every native package set in the rootfs          |
| `--package-cache` | The rootfs package manager's download cache     |

## `chariot cache`

```text
chariot cache [--cache <PATH>] list-ledger
```

| Subcommand    | Description                                                                      |
| ------------- | -------------------------------------------------------------------------------- |
| `list-ledger` | Print every entry in the [ledger](caching.md#how-invalidation-works).           |

## `chariot rootfs`

```text
chariot rootfs [--rootfs <PATH>] <SUBCOMMAND>
```

| Subcommand                              | Description                                                                                         |
| --------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `init [--url <URL>] <VERSION> <HASH>`   | Download and set up the rootfs for the given manifest. `--url` is a manifest URL template, as [`rootfs.url`](project-config.md#keys). |
| `status`                                | Print what the existing rootfs is.                                                                  |
| `pkgset list`                           | List the [native package sets](rootfs.md#native-package-sets) in the rootfs.                        |
| `pkgset cache <PACKAGES>...`            | Create the package set for the given native packages if it does not exist yet, for example to warm up a CI image. |

## `chariot support`

| Subcommand                            | Description                                                                                                                                  |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `setup-lsp [--support-dir <PATH>]`    | Write Lua type definitions to `<PATH>`, by default `~/.local/share/chariot/lsp-support`, and a `.luarc.json` pointing at them to the current directory. |
| `completions <SHELL>`                 | Print shell completions for `bash`, `zsh`, `fish`, `elvish` or `powershell`.                                                                 |
| `licenses`                            | Print Chariot's license and the third party notices of every crate it links against.                                                         |

## Environment variables

| Variable                      | Equivalent to      |
| ----------------------------- | ------------------ |
| `CHARIOT_ARCH`                | `--arch`           |
| `CHARIOT_OPTIONS`             | `-o`, comma separated |
| `CHARIOT_CACHE_PATH`          | `--cache`          |
| `CHARIOT_ROOTFS_PATH`         | `--rootfs`         |
| `CHARIOT_PROJECT_CONFIG_PATH` | `--project-config` |

A flag given on the command line takes precedence over its environment variable.
