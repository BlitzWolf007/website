---
icon: lucide/user-cog
---

# Local Config

The local config holds settings that belong to a developer rather than to the project.

By default it is read from `.chariot.toml` in the working directory. With
`--local-config-format json` the default becomes `.chariot.json` and the file is parsed as JSON
instead, with the same structure. `--local-config <path>` reads it from a different path, and
requires `--local-config-format` to be given as well. Both flags go before the command:

```console
$ chariot --local-config-format json build --arch x86_64 my-package
```

!!! note

    This file is generally not meant to tracked by a version control system (such as git).

## Keys

```toml title=".chariot.toml"
[pkgs.my-kernel]
enable_build_cache = true

[tools.gcc]
enable_build_cache = true

[source_overrides]
my-kernel = "../my-kernel"
mlibc = { path = "../mlibc", patch = true, prepare = true }

[depsets]
enable_cache = true
```

| Key                               | Type           | Default | Description                                                                                               |
| --------------------------------- | -------------- | ------- | --------------------------------------------------------------------------------------------------------- |
| `gc`                              | table          |         | Garbage collection policy for the cache and rootfs. See [below](#garbage-collection).                     |
| `pkgs.<name>.enable_build_cache`  | bool           | `false` | Keep the build directory of a target package between builds. See [Caching](caching.md#build-directories). |
| `tools.<name>.enable_build_cache` | bool           | `false` | Same, for a host tool.                                                                                    |
| `source_overrides.<name>`         | string, a path |         | Replace the source named `<name>` with a local directory. Shorthand for `{ path = "..." }`.               |
| `source_overrides.<name>.path`    | string, a path |         | The local directory to use instead of the declared source. See [Sources](sources.md#overrides).           |
| `source_overrides.<name>.patch`   | bool           | `false` | Still apply the source's declared patches to the override.                                                |
| `source_overrides.<name>.prepare` | bool           | `false` | Still run the source's `prepare` script on the override.                                                  |
| `depsets.enable_cache`            | bool           | `false` | Keep installed dependency sets between builds. See [Caching](caching.md#dependency-sets).                 |
| `depsets.enable_dedup`            | bool           | `true`  | Hardlink files shared between cached dependency sets.                                                     |

### Garbage collection

The `[gc]` table holds a common policy that every category inherits, and a table per category that
overrides it. The categories and what collecting each of them means are described in
[Caching](caching.md#garbage-collection).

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

| Key            | Type                 | Default                          | Description                                                              |
| -------------- | -------------------- | -------------------------------- | ------------------------------------------------------------------------ |
| `auto`         | bool                 | `true`                           | Collect after every `build` and `install`. `chariot gc` runs regardless. |
| `enabled`      | bool                 | `true`                           | Whether a category is collected at all.                                  |
| `max_age_days` | integer or `"never"` | `"never"`                        | Collect profiles and logs once they are this many days old or unused.    |
| `logs.keep`    | integer              | `1` if no `max_age_days` applies | How many runs to keep per package.                                       |

`auto` can only be set on `[gc]`. `enabled` can be set on `[gc]` and on each of `[gc.profiles]`,
`[gc.store]`, `[gc.build_dirs]`, `[gc.logs]` and `[gc.package_cache]`. `max_age_days` can be set on
`[gc]`, `[gc.profiles]` and `[gc.logs]`. A category's own value wins over the common one.
