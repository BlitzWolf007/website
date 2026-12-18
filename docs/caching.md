---
icon: lucide/database
---

# Caching

Chariot never builds the same thing twice. Every fetch, patch, prepare, build and package step is
keyed on a hash of everything that went into it, and the result is kept in a content addressed
store. A rebuild after a config change only redoes the steps whose inputs actually changed.

## The cache directory

Everything lives in one directory, `.chariot-cache` by default, overridable with `--cache` or
`CHARIOT_CACHE_PATH`:

```text
.chariot-cache/
├── store/        # build results, one directory per hash
├── builddirs/    # per package build directories
├── depsets/      # cached dependency sets, if enabled
├── logs/         # logs of every run, read with `chariot logs`
├── workdirs/     # scratch space for in-flight work
├── ledger.db     # input hash -> effective hash mapping
├── state.db      # known profiles and the hashes they reference
├── state.toml    # cache format version
└── .gitignore    # written by chariot, ignores everything
```

The cache gitignores itself, so it is safe to leave inside a repository.

!!! warning

    The cache, the [rootfs](rootfs.md) and your project must be on the same filesystem. Chariot
    moves and hardlinks files between them, neither of which works across filesystems.

## How invalidation works

Every step produces a store entry named `<category>-<hash>`:

| Category         | What it holds                                             |
| ---------------- | --------------------------------------------------------- |
| `source.base`    | A fetched archive, git checkout or copied local directory |
| `source.patch`   | The patched tree                                          |
| `source.prepare` | The tree after the `prepare` script ran                   |
| `install`        | What a package's `install` script wrote                   |
| `pkg`            | The finished binary package                               |

Lookups go through two hashes:

1. The **input hash**, computed from the config alone: the scripts, environment, dependencies,
   architecture, prefix, rootfs manifest hash and config format version.
2. The **effective hash**, computed from the actual _content_ of the inputs once they are built: the
   real bytes of the sources and dependency packages.

The ledger maps input hash to effective hash, and the store is keyed on the effective hash. The
indirection is what makes rebuilds cheap: if a dependency is rebuilt but produces byte identical
output, everything downstream still resolves to the same effective hash and nothing else rebuilds.

Packaging is split from building for the same reason. A package's `install` result depends on its
content hash, while the final `pkg` depends on the metadata hash (name, version, revision, runtime
dependencies) plus the installed tree, so bumping only a `version` or `revision` repackages without
recompiling.

### What causes a rebuild

| Change                                                                    | Effect                                                                         |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| A `configure`, `build`, `install` or `prepare` script                     | That package or source rebuilds                                                |
| A package's `env`, native dependencies or dependency set                  | That package rebuilds                                                          |
| A source URL, checksum, revision, patch content, or local directory       | That source is re-fetched, dependants rebuild                                  |
| `version`, `revision` or `runtime_dependencies`                           | The package is repackaged, not rebuilt                                         |
| Anything in `[global_environment]`                                        | Everything rebuilds                                                            |
| `--arch` or `-o` options                                                  | A different [profile](configuration.md#options-and-profiles), built separately |
| The rootfs manifest hash                                                  | Everything rebuilds                                                            |
| A new Chariot release that bumps the config format version                | Everything rebuilds                                                            |

## Profiles and reachability

A profile is one combination of architecture and options. Chariot records every profile it has
built, along with the hashes that profile's config refers to, in `state.db`. That record is what
makes garbage collection possible: without it, Chariot would have no way to know whether a store
entry belongs to a configuration you still care about.

This is also why a new profile asks for confirmation. See
[Options and profiles](configuration.md#options-and-profiles).

## Reclaiming space

Chariot accumulates data in two places, and garbage collects both through the same rules:

| Category        | Lives in | Collected by `gc` when                                                                     |
| --------------- | -------- | ------------------------------------------------------------------------------------------ |
| `profiles`      | cache    | Unused for longer than `max_age_days`. Never, by default.                                  |
| `store`         | cache    | No remaining profile refers to it. Includes the ledger.                                    |
| `build_dirs`    | cache    | No remaining profile declares the package.                                                 |
| `logs`          | cache    | Not among the newest `keep` runs of a package, or older than `max_age_days`.               |
| `depsets`       | cache    | No remaining profile refers to it. Always collected, not configurable.                     |
| `pkgsets`       | rootfs   | Only leftovers of interrupted installs. Use `purge` to drop the rest.                      |
| `package_cache` | rootfs   | Every `chariot gc`, but never by the automatic run. The package manager's download cache, emptied with `commands.pkg_cache_purge`. |

Package sets are not collected by reachability, because one rootfs can be shared by several caches
and no single cache knows every set that is still needed.

```console
$ chariot gc                          # collect according to the gc config
$ chariot purge                       # delete everything in both the cache and the rootfs
$ chariot purge --logs --depsets      # delete only the given categories
$ chariot cache list-ledger
```

`gc` re-evaluates the config for every remaining profile, so that the set of referenced results is
current, then collects. `purge` ignores the gc config and deletes everything in the categories you
name, or in all of them when you name none. Neither command needs to re-download the rootfs.

After every `build` and `install`, Chariot runs the same collection automatically, which keeps the
store from accumulating results for packages you have deleted from the config. The automatic run
leaves the package cache alone, so native packages are not downloaded again on every build.

Anything currently in use is locked and never removed, so collecting is safe while another Chariot
process is building.

### Tuning garbage collection

The `[gc]` table in [`.chariot.toml`](configuration.md#chariottoml) holds a common policy that every
category inherits, and a table per category that overrides it:

```toml title=".chariot.toml"
[gc]
auto = true             # collect after every build and install
enabled = true          # applies to every category unless overridden
max_age_days = 30       # applies to profiles and logs unless overridden

[gc.profiles]
max_age_days = 90

[gc.logs]
keep = 3

[gc.package_cache]
enabled = false
```

| Key            | Type                 | Default                          | Description                                                                 |
| -------------- | -------------------- | -------------------------------- | --------------------------------------------------------------------------- |
| `auto`         | bool                 | `true`                           | Collect after every `build` and `install`. `chariot gc` runs regardless.    |
| `enabled`      | bool                 | `true`                           | Whether a category is collected at all.                                     |
| `max_age_days` | integer or `"never"` | `"never"`                        | Collect profiles and logs once they are this many days old or unused.       |
| `logs.keep`    | integer              | `1` if no `max_age_days` applies | How many runs to keep per package.                                          |

`enabled` can be set on `[gc]` and on each of `[gc.profiles]`, `[gc.store]`, `[gc.build_dirs]`,
`[gc.logs]` and `[gc.package_cache]`. `max_age_days` can be set on `[gc]`, `[gc.profiles]` and
`[gc.logs]`. A category's own value wins over the common one.

!!! note

    Forgetting a profile is what lets its results be collected. If you switch between option
    combinations a lot, give `[gc.profiles]` a `max_age_days` so that combinations you stopped
    using eventually stop holding on to their results.

## Build directories

Build directories live in `builddirs/`, one per platform, architecture and package name. By default
a package's build directory is wiped before each build, because a stale directory is a common source
of builds that only work on your machine.

For a package you iterate on constantly, such as a kernel or a large C++ tree, that wipe is
expensive. Opt into keeping it:

```toml title=".chariot.toml"
[pkgs.my-kernel]
enable_build_cache = true

[tools.gcc]
enable_build_cache = true
```

With this enabled, `make` sees its old object files and only rebuilds what changed. This is a local
development convenience, which is why it lives in the local config: results built this way are not
guaranteed to be reproducible.

A kept build directory is also what `chariot exec -b <dest>=<package>` mounts, which makes it
useful for inspecting a failed build.

## Dependency sets

Before a package builds, the host tools and target packages it depends on are installed: tools into
an overlay so they can run, target packages into the sysroot. By default that installation is redone
for every build. In a large project, where many packages share the same dependencies, this adds up.

Opt into keeping them:

```toml title=".chariot.toml"
[depsets]
enable_cache = true
```

Each installed set of dependencies is then stored in `depsets/` and reused by every later build that
needs exactly the same packages at the same versions. Files shared between sets are hardlinked,
which `enable_dedup = false` turns off.

Dependency sets are garbage collected like the store: a set goes away once no remaining profile
needs it. `chariot purge --depsets` removes all of them.

## Disk layout

Two things keep a distribution build from filling the disk:

- **overlayfs.** Sources are presented to a build as a stack of layers (base, patched, prepared)
  rather than as a merged copy, and host tools and native packages are stacked onto the rootfs the
  same way.
- **Hardlinks.** Files shared between rootfs package sets are hardlinked together instead of
  stored twice, which matters because sets overlap heavily.
