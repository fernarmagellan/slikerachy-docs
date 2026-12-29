# CLI round-trip benchmark

Run `make benchmark` on the development host to build release binaries, start
a disposable private D-Bus and measure 25 actual `myosctl status --json`
calls against the same warm daemon. The driver discards three warm-up calls
and uses a monotonic clock and nearest-rank p95. The metric includes the
CLI process launch, D-Bus connection, daemon work, JSON serialization and
client process completion. It does not isolate IPC latency or represent boot
performance, a production system bus, or idle CPU/RAM.

Compare numbers only for the same command, build profile, hardware, toolchain
and guest/host mode. Do not compare KVM, TCG and native runs as equivalent.
