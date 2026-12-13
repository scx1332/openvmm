# Notes of this fork

This fork of `microsoft/openvmm` exists for one purpose: to prepare fixes for
defects found in OpenVMM's userspace virtio-vsock device
(`vm/devices/virtio/virtio_vsock`) while it was used through its hybrid vsock
Unix socket relay in `ya-runtime-vm`, and to get them upstream.

The `golem/` directory holds notes only. It is on branch `v0.4.0-golem` and
must not be part of a pull request to upstream.

## Branches

| Branch | Base | Content |
|---|---|---|
| `v0.4.0-golem` | tag `openvmm-v0.4.0` (`8a15069`) | Commit `f585612`: the fix of [vsock-reset-panic.md](vsock-reset-panic.md) with one regression test; tagged `openvmm-v0.4.0-golem.1`. Then these notes. `ya-runtime-vm` pins OpenVMM 0.4.0, so a build of it can take this commit by revision without other changes. Do not rewrite `f585612` or move the tag |
| `vsock-reset-remove-connection` | upstream `main` at `3410437` (2026-12-12) | The same fix cherry-picked (`65f9ca9`) and a second regression test (`9632a90`). Starting point for the upstream pull request; rebase and squash as needed |
| `main` | upstream `main` | Untouched copy |

## Documents

* [vsock-reset-panic.md](vsock-reset-panic.md): the device panics with
  "connection should have been removed". Fix and tests exist. This is the
  item to send upstream first.
* [vsock-shutdown-receive-flag.md](vsock-shutdown-receive-flag.md): when the
  host closes its socket right after writing, the guest is told of a
  half-close, and of the full close only later. A patch exists; it was not
  proposed and may not be the right fix.

## Building and testing here

The repository's `.cargo/config.toml` points `PROTOC` at a packaged binary
that a plain checkout does not have. With a system `protoc`:

```sh
PROTOC=/usr/bin/protoc cargo test -p virtio_vsock
PROTOC=/usr/bin/protoc cargo clippy -p virtio_vsock --all-targets
cargo fmt -p virtio_vsock -- --check
```

Upstream's own checks are `cargo xtask fmt` (formatting and house lints, see
`Guide/src/dev_guide/contrib/code.md`) and the flowey pipelines; they were
not run here.
