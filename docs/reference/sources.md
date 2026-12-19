---
icon: lucide/package-search
---

# Sources

A source is something to build from. Chariot fetches it, verifies it, patches it and optionally runs
a `prepare` script on it, then hands the result to one or more packages as a read-only directory.

## `Source`

```lua
local coreutils_source = Source {
    name = "coreutils",
    Archive(
        "https://ftp.gnu.org/gnu/coreutils/coreutils-9.5.tar.xz",
        "cd328edeac92f6a665de9f323c93b712af1858bc2e0d88f3f7100469470a1b8a"
    ),
    patches = {
        "patches/coreutils/0001-fix-build.patch",
    },
}
```

`Source` returns a reference used by packages. Source names must be unique across the project.

| Field          | Type                    | Required | Description                                                                                                        |
| -------------- | ----------------------- | -------- | ------------------------------------------------------------------------------------------------------------------ |
| `name`         | string                  | yes      | Unique name. Also the name it appears under in `SOURCES_DIR`.                                                      |
| `base`         | source base             | yes      | Where to get the code: [`Archive`](#archiveurl-checksum-kind), [`Git`](#giturl-revision) or [`Local`](#localpath). |
| `patches`      | array of strings, paths | no       | Patch files, relative to the project root, applied in order. See [Patches](#patches).                              |
| `prepare`      | script                  | no       | A [script](scripts.md) run once on the patched tree. See [`prepare`](#prepare).                                    |
| `dependencies` | array                   | no       | Dependencies available to the `prepare` script. Same forms as a [package's](packages.md#dependencies).             |
| `env`          | map of string to string | no       | Environment variables for the `prepare` script.                                                                    |

`name` and `base` may also be given positionally: the first string in the table becomes the name and
the first table becomes the base. The example above uses that shorthand for `base`, and both forms
can be mixed freely.

!!! note

    `dependencies` and `env` only apply to `prepare`. If you set either without a `prepare` script, they are ignored.

## Source bases

### `Archive(url, checksum, kind?)`

Downloads an archive and verifies it against a SHA-256 checksum before unpacking.

```lua
Archive(
    "https://www.nasm.us/pub/nasm/releasebuilds/3.02/nasm-3.02.tar.xz",
    "87336eba53b4acfe917424ab5d500d2b0054d9f5148d35c2273ccf2cfb712f0d"
)
```

`kind` is `"tar"` or `"zip"` and is normally inferred from the URL: `.tar`, `.tar.*` and `.tgz` mean
`tar`, `.zip` means `zip`. If the URL does not end in a recognizable extension the inference fails,
and `kind` must be given explicitly.

The contents of the archive become the source directly. The wrapper directory archives usually
contain, such as `nasm-3.02/`, are stripped away.

### `Git(url, revision)`

Clones a repository at an exact revision.

```lua
Git("https://github.com/managarm/mlibc.git", "8101fcc15133eedb26d7e72f3de65e12e67312ae")
```

`revision` must be immutable, so a commit hash or a tag. Branch names are rejected, because a branch
would silently change what gets built while the config stays the same. The clone is shallow.

### `Local(path)`

Uses a directory inside the project root, for example vendored code or a submodule.

```lua
Local("sources/my-bootloader")
```

The directory is copied into the cache and hashed at config evaluation time, so edits are picked up
on the next run.

## Patches

Patch files are read from the project root at config evaluation time and applied in the listed order
with `patch -p1`, each on top of the previous result.

```lua
patches = {
    "patches/gcc/0001-add-my-target.patch",
    "patches/gcc/0002-fix-crtstuff.patch",
}
```

!!! note

    The patch contents are hashed, the path itself chaning does not cause a source to invalidate.

## `prepare`

`prepare` runs once per source, after patching, and its output becomes part of the cached source.

```lua
Source {
    name = "mlibc",
    Git("https://github.com/managarm/mlibc.git", "8101fcc15133eedb26d7e72f3de65e12e67312ae"),
    dependencies = { "autoconf", "automake", "libtool" },
    prepare = [[
        cd "${SOURCE_DIR}"
        ./bootstrap
    ]],
}
```

The scripts working directory is in the source tree with `SOURCE_DIR` pointing at this same directory,
and unlike during a package build, the tree is writable for this step.
`prepare` can also reach the network by default, which package steps cannot.
See [Scripts](scripts.md) for the full environment.

## In packages

A package names one source as _its_ source, and may depend on any number of others:

```lua
Package {
    name = "gcc",
    source = gcc_source,
    dependencies = { gmp_source },
    -- ...
}
```

Scripts reach the package's own source through `SOURCE_DIR`, and every source dependency through
`SOURCES_DIR`, where each one appears under its declared name. Both are read-only during a package
build.

## Overrides

A [source override](local-config.md#keys) in the local config replaces a source's base with a local
directory. By default it also drops the source's patches and `prepare` script; the override's
`patch` and `prepare` keys opt back in to each.

Overridden directories are hashed like any `Local` source, so edits to them invalidate exactly the
packages built from them and nothing else.
