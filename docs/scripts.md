---
icon: lucide/file-code
---

# Scripts

Scripts are code snippets used to do various things. Currently there are four places where scripts
are used:

- [Source](sources.md) &rarr; `prepare`
- [Package](packages.md) &rarr; `configure`
- Package &rarr; `build`
- Package &rarr; `install`

Scripts are run with `bash -e`, so the first failing command aborts the script and a non-zero exit
fails the build.

A script is usually given as a plain string. To change how it runs, give a table instead, with the
script as its first element or as `content`:

```lua
prepare = { [[
    cd "${SOURCE_DIR}"
    ./bootstrap
]], network = false },
```

| Key       | Type   | Default                                         | Description                              |
| --------- | ------ | ----------------------------------------------- | ---------------------------------------- |
| `content` | string | required                                        | The script. May be given positionally.   |
| `network` | bool   | `true` for `prepare`, `false` for package steps | Whether the script can reach the network. |

## Environment

Scripts run in an isolated container to maximize ease of reproducibility. The root filesystem is
read-only, the designated directories for work are accessible via
[environment variables](#environment-variables).

The container gets fresh user, PID and mount namespaces, and scripts run as an unprivileged user
rather than as root, so they cannot see or touch processes and mounts on the host.

`configure`, `build` and `install` also get their own network namespace, so they cannot reach the
network. A build that downloads things itself would not be reproducible, so declare a
[source](sources.md) instead. `prepare` keeps network access by default, because regenerating a
build system sometimes needs to fetch things. Either default can be changed per script with
`network`, see above.

### Reproducible output

Scripts see `SOURCE_DATE_EPOCH` set to `315532800` (1980-01-01 00:00:00 UTC). Tools that respect
it use it instead of the current time for timestamps they embed in their output.

After `install` finishes, every modification time in `INSTALL_DIR` that is later than that date is
clamped down to it, so the produced package does not depend on when it was built.

### Environment Variables

Chariot exposes various things into the runtime using environment variables.

| Variable      | Availability                                                         | Description                                                    |
| ------------- | -------------------------------------------------------------------- | -------------------------------------------------------------- |
| `PARALLELISM` | Everywhere                                                           | Ideal number of threads to use for parallel builds.            |
| `MAKEFLAGS`   | Everywhere                                                           | Points make compatible tools at Chariot's jobserver.           |
| `SOURCE_DATE_EPOCH` | Everywhere                                                     | Fixed timestamp for reproducible output, see above.            |
| `SOURCES_DIR` | Everywhere                                                           | Path to the directory where sources are available.             |
| `SYSROOT_DIR` | Everywhere                                                           | Path to the sysroot containing target package dependencies.    |
| `SOURCE_DIR`  | `prepare`, and any package step when the package declares a `source` | Path to the source directory.                                  |
| `BUILD_DIR`   | `configure`, `build`, `install`                                      | Path to the build directory.                                   |
| `INSTALL_DIR` | `install`                                                            | Path to the install directory.                                 |
| `PREFIX`      | `configure`, `build`, `install`                                      | Install prefix the package should install itself under.        |
| `ARCH`        | `configure`, `build`, `install`                                      | Target architecture for packages, host architecture for tools. |
| `HOME`        | Everywhere                                                           | Points at the script's working directory.                      |

Your own variables come from two places, with the package winning on collisions:

```toml title="chariot_project.toml"
[global_environment.environment_variables]
LC_ALL = "C"
```

```lua title="chariot.lua"
env = { CFLAGS = "-O2 -pipe" }
```

Both are part of the package's content hash, so changing either triggers a rebuild.

### Parallelism

All builds share one job budget, set with `-j`/`--parallelism` and defaulting to the number of
available cores. Chariot hands that budget out through a jobserver, so the total number of jobs
across every package being built at once stays within it.

Build systems that speak the make jobserver protocol pick this up on their own. Everything else
should be told explicitly, and anything that can run in parallel should be:

```bash
make -j"${PARALLELISM}"
ninja -j"${PARALLELISM}"
cmake --build . --parallel "${PARALLELISM}"
```

## Writing good scripts

Keep in mind that the source tree is read-only. Build systems that write into their own source
directory need either an out of tree build:

```bash
"${SOURCE_DIR}"/configure --prefix="${PREFIX}"
```

or a `prepare` script that produces the generated files once, as part of the cached source.

`install` is the only step whose output is kept, and only what lands in `$INSTALL_DIR`. A common
shape is:

```bash
DESTDIR="${INSTALL_DIR}" make install
find "${INSTALL_DIR}/${PREFIX}/bin" -maxdepth 1 -type f -exec strip {} + || true
```

The build directory, by contrast, is wiped before each build unless you explicitly
[enable build directory caching](caching.md#build-directories) for the package.

## Debugging a script

When a script fails, Chariot prints the last lines of its log. Every step's full log is kept in the
cache, and `chariot logs` finds it again later:

```console
$ chariot logs --arch x86_64                      # list recent runs
$ chariot logs --arch x86_64 coreutils            # print the logs of the latest coreutils run
$ chariot logs --arch x86_64 coreutils configure  # only its configure step
$ chariot logs --arch x86_64 -r 2 coreutils       # the run before that
```

Package steps are named `configure`, `build`, `install` and `package`, source steps `fetch`, `patch`
and `prepare`. Runs of sources, the rootfs, package sets and dependency sets have logs too; pick
between things with the same name with `--kind`. `-n <lines>` prints only the end of each log, `-p`
prints the paths of the log files instead, and `-a` lists every run that is kept rather than only
the most recent ones. How many runs are kept is configured with
[`[gc.logs]`](caching.md#tuning-garbage-collection).

`chariot exec --build-env <package>` assembles exactly the environment that package builds in and
runs a command of your choice in it, which is the fastest way to find out why a `configure`
invocation behaves differently than expected:

```console
$ chariot exec --arch x86_64 --build-env coreutils --stdin bash
```

The package's environment variables, `BUILD_DIR`, `PREFIX` and `ARCH` are set as they are for its
scripts, and its build directory is mounted read-only at `BUILD_DIR`, so you can inspect the output
of a failed build. Unlike a build, `exec` keeps network access unless you pass `--isolate-network`.
