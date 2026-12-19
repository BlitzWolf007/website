---
icon: lucide/braces
---

# Lua Environment

Chariot evaluates the Lua entry file, `chariot.lua` unless [`lua_path`](project-config.md#keys) says
otherwise, to learn what the project builds. This page covers the environment that script runs in.
The declarations themselves are covered in [Sources](sources.md) and [Packages](packages.md).

## Modules

`require` is available and resolves module names against the
[project root](project-config.md#project-root), with `.` as the directory separator.
`require("tools.gcc")` loads `tools/gcc.lua`, or `tools/gcc/init.lua` if that file does not exist.

## Standard library

The config runs in a restricted Lua interpreter. `math`, `string`, `table`, `package` and the basic
functions are available. `io`, `os`, `debug`, `coroutine` and `utf8` are **not**. A config cannot
read the outside world except through the `chariot` table below, which keeps config evaluation
reproducible.

`print`, and with it `table.print`, writes to stderr, so output from a config never mixes with the
output of commands like `chariot lookup`.

## Declarations

| Function                        | Description                                                                      |
| ------------------------------- | -------------------------------------------------------------------------------- |
| `Source { ... }`                | Declare a source. See [Sources](sources.md).                                     |
| `Archive(url, checksum, kind?)` | Source base for an archive. See [Sources](sources.md#archiveurl-checksum-kind).  |
| `Git(url, revision)`            | Source base for a git repository. See [Sources](sources.md#giturl-revision).     |
| `Local(path)`                   | Source base for a directory in the project. See [Sources](sources.md#localpath). |
| `Package { ... }`               | Declare a target package. See [Packages](packages.md).                           |
| `Tool { ... }`                  | Declare a host tool. See [Packages](packages.md).                                |

## The `chariot` table

| Member                     | Description                                                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `chariot.target_arch`      | The architecture passed via `--arch`.                                                                                     |
| `chariot.target_prefix`    | The effective [`target_prefix`](project-config.md#keys).                                                                  |
| `chariot.options`          | Table of user options passed via `-o KEY=VALUE`, as strings.                                                              |
| `chariot.read_file(path)`  | Read a file from the project root and return its contents as a string.                                                    |
| `chariot.list_dir(path)`   | List a directory in the project root, returning `{ filename = string, is_dir = boolean }` entries in no particular order. |
| `chariot.path_join(a, b)`  | Join two path strings. If `b` is absolute, it replaces `a`.                                                               |
| `chariot.def_source(...)`  | Low level source registration. Prefer [`Source`](sources.md).                                                             |
| `chariot.def_package(...)` | Low level package registration. Prefer [`Package` and `Tool`](packages.md).                                               |

## Helpers

Chariot adds a few helpers on top of stock Lua:

| Helper                          | Description                                                         |
| ------------------------------- | ------------------------------------------------------------------- |
| `Path(path)`                    | Path object with a `join` method. See below.                        |
| `string.starts_with(s, prefix)` | Returns `true` if `s` starts with `prefix`.                         |
| `string.ends_with(s, suffix)`   | Returns `true` if `s` ends with `suffix`.                           |
| `string.split(s, separator)`    | Split into an array of strings. `separator` defaults to whitespace. |
| `table.merge(t1, t2)`           | Shallow merge, `t2` wins on collisions.                             |
| `table.print(t)`                | Print `key=value` for each entry.                                   |

`Path(path)` returns a table holding the string in its `path` field. `join` accepts any number of
strings or other paths and returns a table with the joined `path`:

```lua
local patch = Path("patches"):join("gcc", "0001-add-my-target.patch").path
```

## Editor support

`chariot support setup-lsp` generates type definitions for everything on this page, see
[Editor Setup](../guides/editor-setup.md#lua-config-completion).
