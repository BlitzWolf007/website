---
icon: lucide/rocket
---

# Getting Started

This guide sets up a minimal project that builds a single host tool. Install Chariot as described in
[Installation](installation.md), then create a project directory with two files in it.

## 1. Declare the rootfs

`chariot_project.toml` is the entry point of a Chariot project. Its directory is the _project root_
that all relative paths are resolved against. The main thing it declares is the rootfs that builds
run in:

```toml title="chariot_project.toml"
[global_environment]

[rootfs]
version = "debian/20260901T000000Z"
hash = "7a9147a2fce8ac2bae29fcde0b822ce613ffc73b66acf080c70301f386afee81"
```

The `version` names a manifest and the `hash` pins it, so the base filesystem your builds run in is
always exactly the one you expect. `[global_environment]` must be present but can stay empty. Its
keys, like every other key, are optional and documented in
[Project Config](reference/project-config.md).

## 2. Declare something to build

`chariot.lua` is the Lua script Chariot evaluates to learn about your sources, tools and packages.
This one builds a single host tool:

```lua title="chariot.lua"
local NASM_VERSION <const> = "3.02"

Tool {
    name = "nasm",
    version = NASM_VERSION,
    revision = 1,
    source = Source {
        name = "nasm",
        Archive(
            "https://www.nasm.us/pub/nasm/releasebuilds/" .. NASM_VERSION .. "/nasm-" .. NASM_VERSION .. ".tar.xz",
            "87336eba53b4acfe917424ab5d500d2b0054d9f5148d35c2273ccf2cfb712f0d"
        )
    },
    dependencies = {
        "build-essential",
    },
    configure = [[
        LDFLAGS="-static" "${SOURCE_DIR}"/configure --prefix="${PREFIX}"
    ]],
    build = [[
        make -j"${PARALLELISM}"
    ]],
    install = [[
        DESTDIR="${INSTALL_DIR}" make install
    ]]
}
```

`Tool` declares a host package, `Source` declares where to get the code from, and the three scripts
are run in that order inside the container. `Tool`, `Package` and `Source` all return a reference
that can be used in another declaration's `dependencies`, which is how the build graph is built.

## 3. Build it

```console
$ chariot build --arch x86_64 --tool nasm
```

The first run does the setup work: it downloads and verifies the rootfs into `.chariot-rootfs`,
creates the cache in `.chariot-cache`, asks you to confirm the new profile, fetches the source,
and then runs `configure`, `build` and `install`.

Run the same command again and it finishes immediately: every step was recorded by content hash,
so there is nothing left to do.

From here, other packages can depend on `nasm` and use it while they build. Once you have target
packages to assemble into a system, `chariot install` builds them and unpacks them into a directory
of your choice:

```console
$ chariot install --arch x86_64 coreutils bash /mnt/rootfs
```

## Next steps

<div class="grid cards" markdown>

- :lucide-package: [Writing Packages](guides/writing-packages.md) to package real software, with patches, dependencies and cross compilation
- :lucide-folder-tree: [Structuring a Project](guides/structuring-a-project.md) once one `chariot.lua` is no longer enough
- :lucide-book-open: [Reference](reference/index.md) for the full config format, Lua API and command line
- :lucide-code: [Editor Setup](guides/editor-setup.md) to get completion and type checking for `chariot.lua`

</div>
