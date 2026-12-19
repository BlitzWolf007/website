---
icon: lucide/server
---

# Using a Custom Rootfs

Chariot publishes manifests for its default rootfs distributions. To build on a distribution it
does not publish a manifest for, or on a modified version of one, write and serve your own manifest.

## Writing the manifest

The easiest start is an existing manifest. Download the one your project currently uses, filling in
your machine's architecture and the version from `chariot_project.toml`:

```console
$ curl -O https://cdn.chariot-build.dev/manifests/x86_64/debian/20260901T000000Z.toml
```

Then adapt it. A manifest has to:

- unpack a base filesystem from one or more `archives`, each pinned by its SHA-256
- provide `setup`, `pkg_download`, `pkg_install` and `pkg_cache_purge` commands for the
  distribution's package manager
- map the binaries Chariot uses itself, such as `wget`, `git` and `patch`, to the packages that
  provide them
- produce a filesystem with the users and paths Chariot's container runtime expects

All of it is described in [Manifest format](../reference/rootfs.md#manifest-format).

## Serving it

Chariot downloads manifests from a URL template containing `@ARCH@` and `@VERSION@`. Host your
manifests anywhere that serves files over HTTP, laid out so that both placeholders map onto paths:

```text
https://example.com/manifests/@ARCH@/@VERSION@.toml
```

`@ARCH@` becomes the architecture Chariot runs on, such as `x86_64`. `@VERSION@` is whatever version
string you choose, and may contain `/` to group versions, as in `mydistro/2026-12`.

## Pinning it

Compute the manifest's hash:

```console
$ sha256sum mydistro/2026-12.toml
```

Then point the project at your manifest:

```toml title="chariot_project.toml"
[rootfs]
url = "https://example.com/manifests/@ARCH@/@VERSION@.toml"
version = "mydistro/2026-12"
hash = "<the sha256 from above>"
```

The next build sets up the new rootfs and, because the manifest hash is part of every package's
hash, rebuilds the project on it. If the rootfs directory already holds a different rootfs, Chariot
refuses to build until you delete it.

Every change to the manifest changes its hash, so publish a changed manifest under a new version
rather than replacing the old one. Projects pinned to the old version keep working.
