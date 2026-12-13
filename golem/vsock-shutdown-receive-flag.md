# virtio_vsock: a host close is first reported as a half-close

State on 2026-12-13. Observed on tag `openvmm-v0.4.0` (`8a15069`) on Linux
with a guest Linux kernel. Not re-checked on `main`, where the line below is
unchanged (`connections.rs` line 507) and `unix_relay.rs` only changed in how
it selects per-platform code. Lower priority than
[vsock-reset-panic.md](vsock-reset-panic.md); it is a behaviour question,
not a crash.

## What happens

When the device reads EOF from the relay socket of a hybrid vsock
connection, it sends the guest a `SHUTDOWN` whose receive flag says whether
the host also stopped reading:

```rust
ShutdownFlags::new()
    .with_send(true)
    .with_receive(self.socket.is_closed()),
```

`RelaySocket::is_closed` returns a flag that the last completed poll of the
socket set (`HUP` or `ERR` on Unix). That poll can be older than the close:
readiness cached while data was arriving lets the next read reach EOF
without a new poll. So a host that writes data and then closes its socket at
once is reported to the guest as a write shutdown only. The receive flag
follows in a later `SHUTDOWN` or as a reset, up to about two seconds later
(the graceful shutdown timeout).

## Why it mattered to us

A relay that maps "host closed the socket" to "reset the guest's TCP
connection" and "host shut down its write side" to "send a FIN" cannot tell
the two apart from the flags: the guest program sees an orderly end of the
stream first. `ya-runtime-vm` stopped depending on the flags and now marks
the end of the stream in its own framing, so nothing of ours needs this
changed.

## The patch that was used for a while

[patches/vsock-live-hangup-check.patch](patches/vsock-live-hangup-check.patch),
against `8a15069` (it applies there with `git apply`). It adds
`RelaySocket::is_hung_up`, which polls the socket without waiting at the
moment of the EOF and records `POLLHUP` or `POLLERR`, on Linux only, and
uses it for the receive flag. It needs the `poll` feature of the `nix`
dependency of the crate. It ran in `ya-runtime-vm` builds for a few days and
was then dropped together with the dependence on the flags; it has no test.

## Open questions

* Is the flag meant to be exact at the moment of the EOF, or is "eventually
  correct within the shutdown timeout" the intended contract? Read the
  `host_shutdown` test in `integration_tests.rs` first: it expects no `RST`
  after a write shutdown until the timeout or a full close.
* A fix inside the device's own readiness tracking (re-arm or re-check on
  EOF) would cover Windows too; the patch does not.
* Worth raising upstream only with a test that shows the stale flag: host
  writes, closes at once, guest must see `SHUTDOWN` with both flags or a
  `RST` without waiting.
