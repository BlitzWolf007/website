---
icon: lucide/git-branch
---

# Developing a Component

When you work on one part of the system, such as a kernel, a C library or a bootloader, you want
Chariot to build your checkout instead of the pinned release, and you want rebuilds to be fast.
Everything in this guide goes into your [local config](../reference/local-config.md),
`.chariot.toml`, so it only affects your machine and never the project.

## Building from your checkout

Point the source at your checkout with a source override:

```toml title=".chariot.toml"
[source_overrides]
mlibc = "../mlibc"
```

The next build uses `../mlibc` instead of the archive or git revision the config declares. The
directory is hashed on every run, so an edit rebuilds the packages built from it and nothing else.
Run the same `chariot build` or `chariot install` as always.

By default the override skips the source's patches and `prepare` script, on the assumption that
your checkout already has the patches applied and its build system generated. If it does not, opt
back in:

```toml title=".chariot.toml"
[source_overrides]
mlibc = { path = "../mlibc", patch = true, prepare = true }
```

## Making rebuilds incremental

A package's build directory is normally wiped before every build, so each edit means a full
rebuild. For the package you are working on, keep it instead:

```toml title=".chariot.toml"
[pkgs.mlibc]
enable_build_cache = true
```

Now `make` or `ninja` see their previous output and only rebuild what changed. Use `[tools.<name>]`
for a host tool. Builds made this way are not guaranteed to be reproducible, so turn it off again
before you fully trust a result.

## Reusing installed dependencies

Before each build, the tools and packages it depends on are installed into a fresh environment. When
you rebuild the same package over and over, that repeated work adds up. Keep the installed
dependencies around:

```toml title=".chariot.toml"
[depsets]
enable_cache = true
```

## Getting editor support

To get completion and diagnostics while editing the component's code, run its language server
inside its build environment with [`chariot lsp`](../reference/cli.md#chariot-lsp).
Map your checkout to the source name with `-m`, and with the override above, what the language
server sees is exactly what the next build uses.

For a more detailed guide see the LSP section in [`Editor Setup`](editor-setup.md#a-language-server-for-the-code-you-are-building).
