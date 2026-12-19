---
icon: lucide/bug
---

# Debugging Builds

When a script fails, Chariot stops the build and prints the last lines of its log. This guide covers
how to dig further from there.

## Reading the logs

Every step's full log is kept in the cache, and `chariot logs` finds it again later:

```console
$ chariot logs --arch x86_64                      # list recent runs
$ chariot logs --arch x86_64 coreutils            # print the logs of the latest coreutils run
$ chariot logs --arch x86_64 coreutils configure  # only its configure step
$ chariot logs --arch x86_64 -r 2 coreutils       # the run before that
```

Package steps are named `configure`, `build`, `install` and `package`, source steps `fetch`, `patch`
and `prepare`. When a package and a source share a name, pick one with `--kind`. `-n <lines>`
prints only the end of each log, and `-p` prints the paths of the log files so you can open them in
an editor.

## Getting a shell in the build environment

`chariot exec --build-env` assembles exactly the environment a package builds in and runs a command
of your choice in it. With `--stdin bash`, that is an interactive shell:

```console
$ chariot exec --arch x86_64 --build-env coreutils --stdin bash
```

The package's environment variables, `BUILD_DIR`, `PREFIX` and `ARCH` are set as they are for its
scripts, and its build directory from the last build is mounted read-only at `BUILD_DIR`, so you can
look at what the failed build left behind and try out commands in the same environment the script
ran in:

```console
$ chariot exec --arch x86_64 --build-env coreutils "cat \${BUILD_DIR}/config.log"
```

Unlike a build, `exec` has network access. Pass `--isolate-network` when you need to reproduce a
problem that only happens without it.

## Debugging the config

When the problem is in what the config declares rather than in a build, `print` and `table.print`
show what the Lua evaluates to. Both write to stderr, so they work with any command, including
`chariot lookup`:

```lua
table.print(chariot.options)
```
