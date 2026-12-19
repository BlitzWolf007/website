---
icon: lucide/hard-drive-download
---

# Managing Disk Space

A distribution build produces a lot of data: fetched sources, build results, logs, native packages.
Chariot cleans up after itself by default, and this guide covers what it does on its own, how to
reclaim more, and how to tune it.

## What happens by default

After every `build` and `install`, Chariot garbage collects the cache. Build results that no
[profile](../reference/caching.md#profiles) refers to any more are removed, which covers packages you
deleted from the config and old versions of ones you changed. Only the latest log of each package is
kept. Profiles themselves are never forgotten.

The rootfs is mostly left alone: native package sets are kept, because a rootfs can be shared by
several projects and no single project knows which sets the others still need.

## Reclaiming more space

`chariot gc` runs the same collection by hand, and additionally empties the rootfs package
manager's download cache:

```console
$ chariot gc
```

`chariot purge` deletes everything in the categories you name, whether it is still referenced or
not, or everything in the cache and rootfs when you name none:

```console
$ chariot purge --logs --depsets      # drop all logs and cached dependency sets
$ chariot purge --pkgsets             # drop all native package sets
$ chariot purge                       # drop everything
```

Everything Chariot deletes can be recreated: a purged result is rebuilt and a purged package set is
downloaded again the next time it is needed. Neither command removes the rootfs itself. Anything in
use by a running build is skipped, so both are safe to run while another build is going.

To see how much space native package sets take, list them:

```console
$ chariot rootfs pkgset list
```

## Forgetting old profiles

Every profile you ever built keeps its results alive. If you switch between
[options](using-options.md) or architectures a lot, let profiles expire once they have not been used
for a while:

```toml title=".chariot.toml"
[gc.profiles]
max_age_days = 30
```

## Tuning collection

The whole policy lives in the `[gc]` table of `.chariot.toml`. For example, to keep the last three
runs' logs of each package for debugging, and to never empty the package manager's download cache:

```toml title=".chariot.toml"
[gc.logs]
keep = 3

[gc.package_cache]
enabled = false
```

To turn off the automatic collection after builds and only collect when you run `chariot gc`:

```toml title=".chariot.toml"
[gc]
auto = false
```

Every key is listed in [Local Config](../reference/local-config.md#garbage-collection).
