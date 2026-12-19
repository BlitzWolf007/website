---
icon: lucide/sliders-horizontal
---

# Using Options

Options let one config build variants of a system, such as a debug build or a build with an
optional component, without editing the config. They are string key/value pairs passed on the
command line and read from Lua.

## Passing an option

```console
$ chariot build --arch x86_64 -o debug=true my-package
```

`-o` can be repeated, or given a comma separated list. To set options for every command in a shell,
use `CHARIOT_OPTIONS`:

```console
$ export CHARIOT_OPTIONS=debug=true,with-x11=false
```

## Reading an option

The config sees options in `chariot.options`, always as strings. An option that was not passed is
`nil`, so give it a default:

```lua
local debug = (chariot.options["debug"] or "false") == "true"

if debug then
    -- ...
end
```

Options can change anything the config declares, including which packages exist at all:

```lua
if chariot.options["with-x11"] == "true" then
    require("packages.xorg")
end
```

## Using an option in a script

Options are not visible to build scripts on their own. To use one inside a script, pass it through
the package's `env`:

```lua
Package {
    name = "my-package",
    env = { DEBUG = chariot.options["debug"] or "false" },
    configure = [[
        if [ "${DEBUG}" = "true" ]; then
            "${SOURCE_DIR}"/configure --enable-debug
        else
            "${SOURCE_DIR}"/configure
        fi
    ]],
    -- ...
}
```

Changing the option then rebuilds the packages that pass it through, and whatever depends on their
output, but nothing else.

## Profiles

Every combination of `--arch` and options is a separate **profile**, built separately and cached
separately. Switching back to a profile you built before is instant.

The first time Chariot sees a new profile, it asks for confirmation:

```text
Detected a new profile (profile describes a specific combination of architecture and options). Proceed?
```

This catches typos like `-o debgu=true`, which would otherwise silently start building a whole
second distribution. Where nobody can answer the prompt, such as in CI, pass `--allow-new-profiles`.

Every profile keeps its build results from being garbage collected. If you try out many option
combinations, let profiles you stopped using expire, see
[Managing Disk Space](managing-disk-space.md#forgetting-old-profiles).
