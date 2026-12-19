---
icon: lucide/folder-tree
---

# Structuring a Project

A distribution quickly outgrows a single `chariot.lua`. This guide shows a layout that scales to many tools and packages, and the small amount of Lua that holds it together. Note that this is only one way to structure a project, you can choose to do things the way you prefer.

## Layout

```text
my-distro/
├── chariot_project.toml
├── recipes/
│   ├── init.lua              # entry file: options, helpers, loads every recipe
│   ├── tools/
│   │   ├── binutils.lua
│   │   └── gcc.lua
│   └── packages/
│       ├── bootloader.lua
│       ├── kernel.lua
│       └── libc/
│           └── init.lua
├── patches/
│   ├── tools/
│   │   └── gcc/
│   │       └── 0001-add-my-target.patch
│   └── packages/
├── support/                  # files that go into the image but are not built
├── scripts/
│   └── build.sh              # builds the packages and assembles the image
├── .gitignore
└── .chariot.toml             # personal, not committed
```

| Path                   | What it holds                                                                     |
| ---------------------- | --------------------------------------------------------------------------------- |
| `chariot_project.toml` | The rootfs and global settings. Its directory is the project root.                |
| `recipes/`             | All the Lua. `init.lua` is the entry file, every other file declares one thing.   |
| `patches/`             | Patches, mirroring the layout of `recipes/`.                                      |
| `support/`             | Configuration files and other inputs for assembling the final image.              |
| `scripts/`             | Wrappers that run Chariot and turn its output into something you can boot.        |
| `build/`               | Created by the scripts. Not committed.                                            |

## The project config

Point `lua_path` at the entry file, so the project root only holds the project config:

```toml title="chariot_project.toml"
lua_path = "recipes/init.lua"

[global_environment]
target_prefix = "/usr"

[rootfs]
version = "debian/20260901T000000Z"
hash = "7a9147a2fce8ac2bae29fcde0b822ce613ffc73b66acf080c70301f386afee81"
```

Everything in `[global_environment]` and `[rootfs]` is part of every package's hash, so changing it rebuilds the whole project. Keep `[global_environment]` to what really every build needs and declare the rest on the packages that need it.

## One recipe per file

Every file in `recipes/tools` and `recipes/packages` declares one tool or package, and returns whatever other recipes need from it. Usually that is the declaration itself:

```lua title="recipes/tools/binutils.lua"
return Tool {
    name = "binutils",
    version = "1.0",
    source = Source { "binutils", Archive(...) },
    dependencies = { "build-essential" },
    -- ...
}
```

A recipe can also return a table when there is more to share. Here the bootloader exposes its source, so the kernel can use the bootloader's headers without depending on the built bootloader:

```lua title="recipes/packages/bootloader.lua"
local source = Source { "bootloader", Git("https://example.com/bootloader.git", "...") }

local bootloader = Package {
    name = "bootloader",
    version = "1.0",
    source = source,
    -- ...
}

return { package = bootloader, source = source }
```

When a recipe grows helper files of its own, turn it into a directory with an `init.lua`, like `libc/` above. It is loaded under the same name.

## Loading the recipes

`recipes/init.lua` finds every recipe, defines `RequireTool` and `RequirePackage` for recipes to refer to each other, and then loads them all:

```lua title="recipes/init.lua"
local function find_recipes(dir)
    local names = {}
    for _, entry in ipairs(chariot.list_dir(dir)) do
        if entry.is_dir then
            names[entry.filename] = true
        elseif entry.filename:ends_with(".lua") then
            names[entry.filename:sub(1, -5)] = true
        end
    end
    return names
end

local tools <const> = find_recipes("recipes/tools")
local packages <const> = find_recipes("recipes/packages")

function RequireTool(name)
    if not tools[name] then
        error("Unknown tool `" .. name .. "`")
    end
    return require("recipes.tools." .. name)
end

function RequirePackage(name)
    if not packages[name] then
        error("Unknown package `" .. name .. "`")
    end
    return require("recipes.packages." .. name)
end

for name in pairs(tools) do
    RequireTool(name)
end

for name in pairs(packages) do
    RequirePackage(name)
end
```

Adding a tool or package is now just adding a file. A few things make this work:

- **Names are collected before anything is loaded.** A recipe can require another one no matter which is loaded first. `chariot.list_dir` returns entries in no particular order, so this matters.
- **Every recipe is evaluated once.** `require` caches what a module returns, so a package required by ten others is still declared once, and every recipe gets the same reference.
- **Typos fail with a clear message.** A plain `require` of a missing module fails with a list of every path it searched, `RequirePackage("kernal")` fails with ``Unknown package `kernal` ``.

Recipes then refer to each other through the helpers:

```lua title="recipes/packages/kernel.lua"
return Package {
    name = "kernel",
    version = "0.1",
    source = Source { "kernel", Git("https://example.com/kernel.git", "...") },
    dependencies = {
        "nasm", "ninja-build",
        RequireTool("gcc"),
        RequirePackage("bootloader").source,
    },
    -- ...
}
```

## Declaring options

[Options](using-options.md) are free-form strings, and every new combination is a new profile. The entry file is a good place to declare which architectures and options the project supports, and which values each option takes, so a missing option or a typo fails immediately instead of starting a build:

```lua title="recipes/init.lua"
local architectures <const> = { x86_64 = true, aarch64 = true }

local options <const> = {
    debug = { "true", "false" },
}

if not architectures[chariot.target_arch] then
    error("Unsupported architecture `" .. chariot.target_arch .. "`")
end

for name in pairs(chariot.options) do
    if options[name] == nil then
        error("Unknown option `" .. name .. "`")
    end
end

for name, allowed in pairs(options) do
    local value = chariot.options[name]
    local valid = false
    for _, allowed_value in ipairs(allowed) do
        valid = valid or allowed_value == value
    end

    if not valid then
        error("Option `" .. name .. "` must be one of: " .. table.concat(allowed, ", "))
    end
end

function GetOption(name)
    if options[name] == nil then
        error("Unknown option `" .. name .. "`")
    end
    return chariot.options[name]
end
```

In `init.lua`, put this above the code that loads the recipes, so it runs first and `GetOption` exists when they need it. Recipes pass options to their scripts through `env`:

```lua
env = {
    DEBUG = GetOption("debug"),
},
```

## Patches

Patch paths are relative to the project root, not to the recipe listing them. Mirroring `recipes/` in `patches/` keeps it obvious which patches belong to what:

```lua title="recipes/tools/gcc.lua"
return Tool {
    name = "gcc",
    source = Source {
        "gcc",
        Archive(...),
        patches = {
            "patches/tools/gcc/0001-add-my-target.patch",
        },
    },
    -- ...
}
```

## Assembling the system

Chariot builds packages and installs them into a directory. Turning that directory into a bootable image is specific to every project, so keep it in a script. If the image is made by a tool the project builds itself, say one called `image-builder` in `recipes/tools`, `chariot exec` can run it, so it does not have to be installed on your machine:

```bash title="scripts/build.sh"
#!/usr/bin/env bash
set -euo pipefail

cd "$(dirname "$0")/.."

chariot_args=(--arch x86_64 -o debug=false)

mkdir -p build/images

chariot install "${chariot_args[@]}" --force kernel bootloader "$PWD/build/sysroot"

chariot exec "${chariot_args[@]}" --tool image-builder \
    -m "$PWD/build/sysroot=/sysroot:ro" \
    -m "$PWD/support=/support:ro" \
    -m "$PWD/build/images=/images" \
    "image-builder /sysroot /support /images/my-distro.img"
```

- `--force` reinstalls packages that are already in `build/sysroot` at the same version. Chariot rebuilds a package whenever its inputs change, without a version bump, so without `--force` the sysroot would keep the old build.
- `chariot exec` gets the same `--arch` and options as `chariot install`, so it uses the same profile and the tools built for it.
- `-m` mounts directories from your machine into the environment, `:ro` makes a mount read-only. Only `/images` needs to be writable.

See [Command Line](../reference/cli.md#chariot-exec) for every option of `chariot exec`.

## Local settings

Settings for your own machine go into `.chariot.toml`. A common setup is to keep checkouts of the components you work on next to the project and point their sources at them, see [Developing a Component](developing-a-component.md):

```toml title=".chariot.toml"
[depsets]
enable_cache = true

[source_overrides]
kernel = "../kernel"
bootloader = "../bootloader"
```

Neither that file, the `.luarc.json` written by [editor setup](editor-setup.md#lua-config-completion), nor the build output belongs in the repository. `.chariot-cache` and `.chariot-rootfs` gitignore themselves.

```text title=".gitignore"
.chariot.toml
.luarc.json
build/
```
