---
icon: lucide/hammer
---

# Introduction

Chariot is a meta-build system written in Rust, used for building/bootstrapping operating systems.

## Why Chariot

Building a distribution means building hundreds of small, interdependent things: host tools that run
on your machine, target packages that run on the system you are creating, and the sources both are
built from. Chariot describes all of that in one [Lua config](reference/lua.md), builds it in
isolated containers, and caches every step by content hash so that nothing is ever built twice.

- Zero runtime dependencies, shipped as a static binary
- Parallel package building with a shared job budget
- Flexible Lua based config format
- Custom rootfs support
- Hash based package invalidation

## Where to start

The documentation is split in two. The **guides** walk through how to get things done, step by
step. The **reference** describes every config key, Lua function and command in full.

<div class="grid cards" markdown>

- :lucide-download: [Installation](installation.md) to get Chariot onto your machine
- :lucide-rocket: [Getting Started](getting-started.md) to set up a project and build a first tool
- :lucide-compass: [Guides](guides/index.md) for packaging software, structuring a project, debugging and more
- :lucide-book-open: [Reference](reference/index.md) for the full config format, Lua API and command line

</div>
