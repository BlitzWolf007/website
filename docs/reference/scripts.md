---
icon: lucide/file-code
---

# Scripts

Scripts are the shell snippets that do the actual work of a build. There are four places where
scripts are used:

- [Source](sources.md#prepare) &rarr; `prepare`
- [Package](packages.md#fields) &rarr; `configure`
- Package &rarr; `build`
- Package &rarr; `install`

Scripts are run with `bash -e`, so the first failing command aborts the script and a non-zero exit
fails the build.

## Script options

A script is usually given as a plain string. To change how it runs, give a table instead, with the
script as its first element or as `content`:

```lua
prepare = { [[
    cd "${SOURCE_DIR}"
    ./bootstrap
]], network = false },
```

| Key       | Type   | Default                                         | Description                               |
| --------- | ------ | ----------------------------------------------- | ----------------------------------------- |
| `content` | string | required                                        | The script. May be given positionally.    |
| `network` | bool   | `true` for `prepare`, `false` for package steps | Whether the script can reach the network. |

## Environment

Scripts run in an isolated container whose root filesystem is the [rootfs](rootfs.md), mounted
read-only.

The container gets fresh user, PID and mount namespaces, and scripts run as an unprivileged user
rather than as root, so they cannot see or touch processes and mounts on the host.

`configure`, `build` and `install` also get their own network namespace, so they cannot reach the
network. `prepare` keeps network access by default. Either default can be changed per script with
[`network`](#script-options).

### Directories

| Directory     | `prepare` | `configure`, `build` | `install` |
| ------------- | --------- | -------------------- | --------- |
| `SOURCE_DIR`  | writable  | read-only            | read-only |
| `SOURCES_DIR` | read-only | read-only            | read-only |
| `SYSROOT_DIR` | read-only | read-only            | read-only |
| `BUILD_DIR`   |           | writable             | writable  |
| `INSTALL_DIR` |           |                      | writable  |

### Environment variables

| Variable            | Availability                                                         | Description                                                    |
| ------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------- |
| `PARALLELISM`       | Everywhere                                                           | Ideal number of threads to use for parallel builds.            |
| `MAKEFLAGS`         | Everywhere                                                           | Points make compatible tools at Chariot's jobserver.           |
| `SOURCE_DATE_EPOCH` | Everywhere                                                           | Fixed timestamp for reproducible output, see below.            |
| `SOURCES_DIR`       | Everywhere                                                           | Path to the directory where sources are available.             |
| `SYSROOT_DIR`       | Everywhere                                                           | Path to the sysroot containing target package dependencies.    |
| `SOURCE_DIR`        | `prepare`, and any package step when the package declares a `source` | Path to the source directory.                                  |
| `BUILD_DIR`         | `configure`, `build`, `install`                                      | Path to the build directory.                                   |
| `INSTALL_DIR`       | `install`                                                            | Path to the install directory.                                 |
| `PREFIX`            | `configure`, `build`, `install`                                      | Install prefix the package should install itself under.        |
| `ARCH`              | `configure`, `build`, `install`                                      | Target architecture for packages, host architecture for tools. |
| `HOME`              | Everywhere                                                           | Points at the script's working directory.                      |

User defined variables come from two places, with the package winning on collisions:

- [`global_environment.environment_variables`](project-config.md#keys) in `chariot_project.toml`
- the `env` field of the [package](packages.md#fields) or [source](sources.md#source)

### Reproducible output

Scripts see `SOURCE_DATE_EPOCH` set to `315532800` (1980-01-01 00:00:00 UTC). Tools that respect
it use it instead of the current time for timestamps they embed in their output.

After `install` finishes, every modification time in `INSTALL_DIR` that is later than that date is
clamped down to it, so the produced package does not depend on when it was built.

### Parallelism

All builds share one job budget, set with [`-j`/`--parallelism`](cli.md#common-options) and
defaulting to the number of available cores. Chariot hands that budget out through a jobserver, so
the total number of jobs across every package being built at once stays within it.

Build systems that speak the make jobserver protocol pick this up from `MAKEFLAGS` on their own.
Everything else only runs in parallel when given `PARALLELISM` explicitly.

## Logs

The output of every step is captured to a log and kept in the [cache](caching.md#the-cache-directory).
When a step fails, Chariot prints the end of its log. [`chariot logs`](cli.md#chariot-logs) prints
the full log later. Steps are named:

| Kind    | Steps                                      |
| ------- | ------------------------------------------ |
| Package | `configure`, `build`, `install`, `package` |
| Source  | `fetch`, `patch`, `prepare`                |
