# virtio_vsock: "connection should have been removed"

State on 2026-12-13. Line numbers are for upstream `main` at `3410437`
unless a revision is named. "Verified" means a test in this fork shows it;
"read" means it follows from the code and was not run.

## Summary

The connection manager of the userspace virtio-vsock device queues a reset
for the guest in two places without removing the connection from its table.
When the reset is sent, `ConnectionManager::get_rx_packet` asserts that the
connection is gone and the device task panics.

* File: `vm/devices/virtio/virtio_vsock/src/connections.rs`.
* The assertion: line 1093, in the `RxReady::SendReset(key)` arm of
  `get_rx_packet`.
* Present since the device was added (`81adc781b`, "virtio_vsock: add virtio
  vsock device", #3162). Present in tag `openvmm-v0.4.0` (`8a15069`) and on
  `main` (`3410437`). The logic of `connections.rs` did not change between
  the two; `main` only added a unit test module at the end of the file.
* No upstream issue or pull request mentions the assertion text (searched
  2026-12-13).

## The two places

### 1. `handle_write_ready`, error arm (line 986 to 993)

```rust
Err(err) => {
    tracelimit::warn_ratelimited!(..., "failed to write buffered data to host socket on write ready");
    PendingFutures::simple_rx(RxReady::SendReset(id.key))
}
```

`write_from_buffer` fails when the relay socket cannot take the guest data
the device has buffered, for example with `EPIPE` after the host closed the
socket. The two arms above it in the same function (line 966 and 976) call
`self.remove_connection(&id.key)` before returning the same `SendReset`.

Trigger (verified): a guest-initiated connection; the host does not read, so
the socket buffer fills and the rest stays in the device's ring buffer; the
host closes the socket. Any host program can do this, also by exiting.

Test: `host_close_with_buffered_guest_data` in `integration_tests.rs`. It
fails with the panic without the fix on `8a15069` and on `main`.

### 2. `handle_shutdown_packet`, error arm (line 861 to 870)

```rust
if let Err(err) = conn.handle_shutdown(header.shutdown_flags()) {
    tracelimit::warn_ratelimited!(..., "failed to shutdown connection");
    PendingFutures::simple_rx(RxReady::SendReset(key))
}
```

`Connection::handle_shutdown` (line 295) fails when the connection is not in
state `Connected` ("peer sent shutdown before connection established"), or
when `socket.shutdown(how)` fails.

Trigger (verified): the guest sends `REQUEST` and then `SHUTDOWN` before the
`RESPONSE` was delivered (no rx buffer posted yet, state `GuestConnecting`).
**The guest alone can do this.** The same should hold for a host-initiated
connection in `HostConnecting` (read, not run).

Test: `guest_shutdown_before_response_gets_rst`, only on branch
`vsock-reset-remove-connection`. It fails with the panic without the fix on
`main`.

## Effect of the panic

* OpenVMM's own profiles use `panic = 'abort'` (root `Cargo.toml`), so the
  process ends: the VM is gone.
* In an embedding built with unwinding, the device task dies and the VM runs
  on with a dead vsock device. That is how it was first seen: `ya-runtime-vm`
  relays TCP connections over the hybrid vsock socket, and closing about 40
  relayed sockets at once while the guest was still sending killed the
  device in the first round.

Place 2 lets a guest end its own VM's VMM process. Whether upstream treats a
guest crashing its own VMM as a security matter is their decision;
`SECURITY.md` asks that vulnerabilities are not reported through public
issues. **Decide with the fork's owner whether to ask upstream privately
first (https://aka.ms/SECURITY.md) before opening a public pull request that
contains the guest-triggered test.** Place 1 needs a host program and is an
ordinary robustness bug.

## The fix in this fork

`f585612` on `v0.4.0-golem`, `65f9ca9` on `vsock-reset-remove-connection`:
one line in each place, `self.remove_connection(&key)` before the
`SendReset`, as the neighbouring arms do. `remove_connection` (line 1142)
also frees the local port of a host-initiated connection.

Checked with the fix:

* `cargo test -p virtio_vsock`: 38 passed on `8a15069` + fix, 52 passed on
  `main` + fix and both tests (Linux, x86_64).
* `cargo fmt -p virtio_vsock -- --check` and `cargo clippy -p virtio_vsock
  --all-targets` are clean.

Not checked:

* `cargo xtask fmt`, the flowey CI pipelines, the petri VM tests
  (`boot_virtio_vsock` in `vmm_tests/vmm_tests/tests/tests/multiarch.rs`).
* Windows. The first test is `#[cfg_attr(windows, ignore)]` because it fills
  the socket buffer the way `guest_send_exercises_ring_buffer` does, which
  is ignored there too. The second test has no such attribute and was never
  run on Windows.
* A VM run of `ya-runtime-vm` with the fix. A branch that uses it exists
  (`experimental/vpn-connect-openvmm-fork` of `scx1332/ya-runtime-vm`); it
  builds and its unit tests pass, and it was not run with a VM.

## Things to look at before the pull request

1. **Is removing in the caller the fix upstream would want?** An alternative
   is to make the `SendReset` arm of `get_rx_packet` remove the connection
   itself instead of asserting, which closes the whole class. The fix here
   follows the existing arms and keeps the assertion as a check.
2. **Other producers of `SendReset`.** On `main`: line 774 (through
   `SendResetError`, removal guarded by `err.remove`), 869 (place 2), 875,
   967, 977, 992 (place 1). `SendResetError::remove` is `true` by default
   (line 1276) and every `with_remove` call passes `true`, so the flag is
   always set today; a later `with_remove(false)` for an existing connection
   would hit the same assertion. Read `get_connection_mut` errors
   ("connection not found"): there the connection does not exist, which is
   fine.
3. **Futures left behind.** After `remove_connection` a read-ready or
   write-ready future of that connection may still fire. `handle_write_ready`
   returns early for an unknown key and compares `seq`, and `get_rx_packet`
   does the same for `RxReady::Connection`. Check the timeout paths too.
4. **What the guest sees in place 1.** With the fix the guest gets `RST`
   while it may still have unacknowledged data; that matches a peer that
   closed without reading. Confirm no `SHUTDOWN` or credit update for the
   removed connection is emitted after the `RST`.
5. **Open upstream pull request #4982** ("virtio: add userspace vsock
   save/restore") touches the same crate and may conflict.
6. **The stale `main`.** The branch is based on `3410437`; rebase onto
   current upstream `main` first (the fork has no `upstream` remote
   configured in the clone that made these notes).

## Upstream process

* `CONTRIBUTE.MD`: fork-and-pull, pull request against `main`; the
  maintainers suggest asking in GitHub Discussions before larger work. This
  change is small.
* Coding rules: `Guide/src/dev_guide/contrib/code.md`. Run `cargo xtask fmt`
  before pushing.
* Microsoft repositories require a signed CLA from the pull request's
  author; a bot asks for it on the first pull request. The commits here are
  authored as the fork's owner. The owner has to open the pull request or
  agree to it; nothing was opened or posted upstream so far.

## Draft text for the pull request

Title: `virtio_vsock: remove the connection before resetting it`

> `ConnectionManager::get_rx_packet` asserts that a connection is gone when
> it sends a queued reset. Two error paths queue the reset without removing
> the connection, so the device task panics with "connection should have
> been removed":
>
> * `handle_write_ready`, when flushing buffered guest data to the relay
>   socket fails. A host that closes its end of a hybrid vsock connection
>   while the device still buffers guest data for it is enough.
> * `handle_shutdown_packet`, when the guest's SHUTDOWN cannot be applied,
>   for example because the connection is not established yet.
>
> Both now call `remove_connection` first, like the other arms that queue a
> reset. Two integration tests cover the paths; each fails with the panic
> without the change.

## Reproducing by hand

```sh
git checkout vsock-reset-remove-connection
PROTOC=/usr/bin/protoc cargo test -p virtio_vsock            # 52 pass
git show 65f9ca9 -- vm/devices/virtio/virtio_vsock/src/connections.rs | git apply -R
PROTOC=/usr/bin/protoc cargo test -p virtio_vsock host_close_with_buffered
PROTOC=/usr/bin/protoc cargo test -p virtio_vsock guest_shutdown_before_response
# both: panicked at .../connections.rs:1093: connection should have been removed
git checkout -- vm/devices/virtio/virtio_vsock/src/connections.rs
```
