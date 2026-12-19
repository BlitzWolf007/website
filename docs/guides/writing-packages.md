---
icon: lucide/package
---

# Writing Packages

This guide walks through packaging a piece of software: choosing what kind of declaration it is,
getting its source, patching it, declaring what it needs and writing the scripts that build it.
Every field used here is described in full in the reference for [Sources](../reference/sources.md),
[Packages](../reference/packages.md) and [Scripts](../reference/scripts.md).

## Tool or package?

Ask where the result is going to run:

- If it runs on **your machine** while other things build, such as a cross compiler, an assembler
  or a code generator, declare it with `Tool`.
- If it runs on **the system you are building**, such as a C library, a shell or coreutils, declare
  it with `Package`.

Some software is both. A host `gcc` used as a cross compiler and a target `gcc` that ships in your
system are two separate declarations with the same name, one `Tool` and one `Package`.

## Getting the source

Pick the source base that matches where the code comes from:

- A release tarball: `Archive(url, checksum)`. Download it once and run `sha256sum` on it to get
  the checksum.
- A git repository: `Git(url, revision)`, with a commit hash or a tag. Branch names are rejected.
- Code that lives in your project, such as a submodule: `Local(path)`.

```lua
local coreutils_source = Source {
    name = "coreutils",
    Archive(
        "https://ftp.gnu.org/gnu/coreutils/coreutils-9.5.tar.xz",
        "cd328edeac92f6a665de9f323c93b712af1858bc2e0d88f3f7100469470a1b8a"
    ),
}
```

### Patching it

Porting software to a new system usually means patching it. Keep the patches in the project and
list them on the source, in the order they apply:

```lua
local gcc_source = Source {
    name = "gcc",
    Archive(...),
    patches = {
        "patches/gcc/0001-add-my-target.patch",
        "patches/gcc/0002-fix-crtstuff.patch",
    },
}
```

Patches are applied with `patch -p1` from the top of the source tree, which is the format
`git format-patch` and `git diff` produce. Editing a patch rebuilds exactly the packages built from
that source.

### Regenerating the build system

If you patch `configure.ac` or `Makefile.am`, or build from a git checkout that ships no
`configure` script, the build system has to be regenerated. Do that in the source's `prepare`
script, so it happens once and every package building from the source shares the result:

```lua
local mlibc_source = Source {
    name = "mlibc",
    Git("https://github.com/managarm/mlibc.git", "8101fcc15133eedb26d7e72f3de65e12e67312ae"),
    dependencies = { "autoconf", "automake", "libtool" },
    prepare = [[
        cd "${SOURCE_DIR}"
        ./bootstrap
    ]],
}
```

`prepare` is also the place for anything else that has to write into the source tree, because the
tree is read-only once packages build from it.

## Declaring dependencies

List everything the build needs in `dependencies`. What you put in the list decides how it is
provided:

```lua
dependencies = {
    "build-essential", "texinfo",   -- native packages from the rootfs
    binutils_tool, gcc_tool,        -- host tools, available to run
    mlibc,                          -- target package, installed into the sysroot
    gnulib_source,                  -- an extra source tree under SOURCES_DIR
}
```

Declare native packages on the packages that need them. A native package every build needs, such as
`build-essential`, can go into `global_environment.native_packages` in `chariot_project.toml`
instead, but changing that list rebuilds the whole project.

To use a tool or package, assign its declaration to a local and put the local in the list:

```lua
local mlibc = Package { name = "mlibc", ... }
local coreutils = Package { name = "coreutils", dependencies = { mlibc }, ... }
```

### Runtime dependencies

If the software needs another package to run, add it to `runtime_dependencies` so the target's
package manager installs it too. A library you link against and also need at runtime belongs in
both lists:

```lua
dependencies = { mlibc },
runtime_dependencies = { mlibc },
```

## Writing the scripts

`configure`, `build` and `install` run one after another in the same build directory, which starts
out empty. The source is mounted read-only at `SOURCE_DIR`, so for autotools style software that
means an out of tree build:

```lua
configure = [[
    "${SOURCE_DIR}"/configure \
        --host="${ARCH}-chariot" \
        --prefix="${PREFIX}" \
        --with-sysroot="${SYSROOT_DIR}"
]],
```

`ARCH` and `PREFIX` are already right for the kind of declaration: the target architecture and
`target_prefix` for a `Package`, the host for a `Tool`. Target packages you depend on are in the
sysroot at `SYSROOT_DIR`, and host tools are installed under `/usr/local`, which is on the `PATH`.

### Building in parallel

Chariot shares one job budget between every package building at once. Make picks it up on its own,
but pass `PARALLELISM` explicitly anyway, and to every other build tool:

```bash
make -j"${PARALLELISM}"
ninja -j"${PARALLELISM}"
cmake --build . --parallel "${PARALLELISM}"
```

### Installing

Only what the `install` script writes to `INSTALL_DIR` ends up in the package. For most build
systems that is a `DESTDIR` install, followed by any cleanup you want:

```bash
DESTDIR="${INSTALL_DIR}" make install
find "${INSTALL_DIR}/${PREFIX}/bin" -maxdepth 1 -type f -exec strip {} + || true
```

### Passing settings to the build

Variables a single package needs, such as compiler flags, go into its `env`. Variables every build
needs go into `global_environment.environment_variables`:

```lua
env = {
    CFLAGS = "-O2 -pipe",
},
```

Scripts cannot reach the network. If a build wants to download something, declare it as a source
and add it to `dependencies` instead.

## Building it

```console
$ chariot build --arch x86_64 coreutils          # a target package
$ chariot build --arch x86_64 --tool nasm        # a host tool
```

Dependencies are built first. When building many packages at once, `--keep-going` keeps building
the ones unaffected by a failure. If a build fails, see [Debugging Builds](debugging-builds.md).

To put target packages together into a system, install them into a directory:

```console
$ chariot install --arch x86_64 coreutils bash /mnt/rootfs
```

When you later change how a target package is built without changing its upstream `version`, bump
its `revision`, so the target's package manager sees the new build as an upgrade.
