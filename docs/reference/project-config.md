---
icon: lucide/settings
---

# Project Config

`chariot_project.toml` is the entry point of a Chariot project. It holds the settings that belong to
the project as a whole.

## Project root

The directory containing `chariot_project.toml` is the **project root**.
Every path evaluated in the config is resolved relative to this directory and cannot escape it.
For example, the path `/root/hello.txt` would evaluate to `<project root>/root/hello.txt`.

Chariot does not care what the current working directory is as long as it can find the project config.
The path defaults to `./chariot_project.toml` and is set with `--project-config`, see [Command Line](cli.md#common-options).

## Keys

```toml title="chariot_project.toml"
lua_path = "chariot.lua"

[global_environment]
target_prefix = "/usr"
native_packages = ["build-essential"]

[global_environment.environment_variables]
LC_ALL = "C"

[rootfs]
version = "debian/20260901T000000Z"
hash = "7a9147a2fce8ac2bae29fcde0b822ce613ffc73b66acf080c70301f386afee81"
```

| Key                                        | Type                    | Default       | Description                                                                                               |
| ------------------------------------------ | ----------------------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| `lua_path`                                 | string, a path          | `chariot.lua` | The Lua file Chariot evaluates first, relative to the project root.                                       |
| `global_environment.target_prefix`         | string                  | `/usr`        | Install prefix for target packages, exposed to their scripts as `PREFIX`.                                 |
| `global_environment.native_packages`       | array of strings        | empty         | Native rootfs packages installed into every build environment, on top of each package's own dependencies. |
| `global_environment.environment_variables` | map of string to string | empty         | Environment variables exported into every script.                                                         |
| `rootfs.version`                           | string                  | required      | Manifest version to use, for example `debian/20260901T000000Z`.                                           |
| `rootfs.hash`                              | string                  | required      | SHA-256 of the manifest. Chariot refuses to use a manifest that does not match.                           |
| `rootfs.url`                               | string                  | CDN default   | Manifest URL template, must contain `@ARCH@` and `@VERSION@`. See [Root Filesystem](rootfs.md#manifests). |

!!! warning

    Everything in `[global_environment]` and `[rootfs]` is part of every package's content hash. Changing any of
    it invalidates the whole project and rebuilds everything. See
    [Caching](caching.md#what-causes-a-rebuild).
