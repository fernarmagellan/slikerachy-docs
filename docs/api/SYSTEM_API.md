# Core OS system API

The current headless slice has eight read-only interfaces under the well-known
D-Bus destination `org.myos`. Native development uses an explicitly addressed
private Unix bus. A guest deployment uses its own system bus and bus policy;
do not use the installed Arch host system bus as a substitute for a guest.
An explicit address must not silently fall back to another bus.

| Object path | Interface | Method | Input | Output, in wire order |
|---|---|---|---|---|
| `/org/myos/System` | `org.myos.System1` | `GetStatus` | none | `os_id:s, os_version:s, api_major:u, daemon_version:s` |
| `/org/myos/System` | `org.myos.System1` | `GetInfo` | none | `kernel_release:s, architecture:s, uptime_seconds:t` |
| `/org/myos/System` | `org.myos.System1` | `ListCapabilities` | none | `capabilities:as` |
| `/org/myos/Memory` | `org.myos.Memory1` | `GetInfo` | none | `total_bytes:t, available_bytes:t, swap_total_bytes:t, swap_free_bytes:t` |
| `/org/myos/Hardware` | `org.myos.Hardware1` | `ListPciDevices` | none | `devices:a(sqqus)` |
| `/org/myos/CPU` | `org.myos.CPU1` | `GetTopology` | none | `online:au, present:au, entries:a(uuu)` |
| `/org/myos/Drivers` | `org.myos.Drivers1` | `ListBindings` | none | `bindings:a(sss)` |
| `/org/myos/Storage` | `org.myos.Storage1` | `ListBlockDevices` | none | `devices:a(stbb)` |
| `/org/myos/Packages` | `org.myos.Packages1` | `ListInstalled` | none | `packages:a(ss)` |
| `/org/myos/GPU` | `org.myos.GPU1` | `ListDevices` | none | `devices:a(sasaqaqauasasas)` |

Types are D-Bus `s` string, `q` unsigned 16-bit integer, `u` unsigned 32-bit integer, `t` unsigned 64-bit
integer, `b` boolean, and `aT` array of type T. Multi-value replies have separate top-level
out arguments, not one nested struct. Capability strings currently are
`system.status`, `system.info`, `memory.info`, `hardware.list`, `cpu.info`,
`drivers.list`, `storage.list`, `packages.list`, and `gpu.info`; treat their order as
unspecified. They indicate available features, not successful reads or permission
to execute an operation. Memory and uptime describe the daemon's Linux
environment; they are not automatically adjusted to cgroup limits.

Each PCI device struct is `(bdf:s, vendor_id:q, device_id:q, class_code:u,
driver:s)`. BDF is the Linux PCI domain:bus:device.function address; IDs and
class are integer values; an empty driver string denotes an unbound device.
The inventory reports devices visible to the daemon; it does not attach,
detach, or configure physical devices.

CPU entries are `(cpu_id:u, package_id:u, core_id:u)` for online CPUs, based
on kernel sysfs topology. Present can include offline CPUs. Unknown or changing
topology is an error, not a synthesized zero or a reported failure-free snapshot.

PCI driver bindings are `(bdf:s, modalias:s, driver:s)`. Empty driver means
unbound, not an assertion that a module is missing, recommended, loadable, or inactive.
The API reads binding identity; it does not manage kernel modules or firmware.

Block-device entries are `(name:s, size_bytes:t, read_only:b, removable:b)`.
The size is sysfs sectors times 512, not logical block size; removable describes
the kernel device flag, not whether the system allows safe removal. These are
top-level Linux block devices, including virtual devices. No partition,
filesystem, mount, SMART, serial, or controller operations are exported.

Package entries are `(name:s, version:s)`; only the native installed Pacman
database is read. No sync database refresh, downloads, writes, or package
transactions are available through this API. Concurrent inventory requests can
receive Unavailable while another query is active.

GPU entries are `(id:s, pci_slot:as, vendor_id:aq, device_id:aq, pci_class:au,
driver:as, primary_nodes:as, render_nodes:as)`. Between id and the node lists
inclusive of driver, each field is an array of zero or one value: absent is
empty on the wire and null in JSON. The node lists have ordinary array semantics.
See [GPU readiness](../GPU_READINESS.md) for source semantics and limits.

## Clients

With a running `myosd` on a private bus and `MYOS_BUS` set to that explicit
Unix address, use:

```sh
myosctl --bus-address="$MYOS_BUS" status --json
myosctl --bus-address="$MYOS_BUS" system info --json
myosctl --bus-address="$MYOS_BUS" memory info --json
myosctl --bus-address="$MYOS_BUS" hardware list --json
myosctl --bus-address="$MYOS_BUS" cpu info --json
myosctl --bus-address="$MYOS_BUS" drivers list --json
myosctl --bus-address="$MYOS_BUS" storage list --json
myosctl --bus-address="$MYOS_BUS" packages list --json
myosctl --bus-address="$MYOS_BUS" gpu info --json
```

Successful JSON results expose the corresponding field names in the table above.
The hardware result is an object with a `devices` array, whose elements have
`bdf`, `vendor_id`, `device_id`, `class_code`, and `driver` fields.
Use `--help` for the actual command grammar. Current exit categories:
`0` success, `1` other execution failure, `2` usage, `3` unavailable/connection,
`4` timeout. Do not interpret human-readable diagnostics as a stable API.

The Rust SDK is the typed client path used by the CLI. External C/C++ clients
can consume the pinned introspection XML in this directory with their D-Bus
binding tooling. A future Qt client can use QtDBus-generated proxies and
asynchronous calls without linking to Rust internals or spawning privileged CLI
processes. Qt, QML, and desktop code are not dependencies of Core OS v0.1.
No C ABI is promised by this contract.

## Compatibility and future changes

Existing method names, signatures, output positions, field meaning and wire
units on a versioned interface are stable within that interface version.
Add typed methods rather than changing existing out arguments. Put breaking
changes on a new versioned interface; do not infer compatibility solely from
the daemon package version. Clients should tolerate unknown capabilities and
re-query after the D-Bus service owner changes. The introspection XML describes
the custom interfaces only; a runtime export may also include standard D-Bus
interfaces.

No mutator, progress signal, cancellation or authorization workflow is exported
by this slice. Define those in an API revision alongside real implementations.
Future privileged operations must authenticate the bus peer, enforce policy
server side, and expose typed actions rather than arbitrary shell commands.
Long-running operations should use queryable task IDs, with signals as hints
rather than the only result channel.

## Verify client bindings

If QtDBus development tools are already installed, this optional check generates
C++ proxy source to stdout and syntax-checks it without writing a generated file
or linking a GUI:

```bash
set -e -o pipefail
for xml in docs/api/org.myos.{System1,Memory1}.xml; do
    qdbusxml2cpp -p - "$xml" |
        g++ $(pkg-config --cflags Qt6DBus) -std=c++17 -fPIC -fsyntax-only -x c++ -
done
```

This only validates client binding generation and C++ syntax. To check the
running daemon's wire contract, compare the versioned custom interfaces from
`org.freedesktop.DBus.Introspectable.Introspect` on each custom object path against
the pinned XML. Run against the guest or an explicit private test bus.
For Hardware1, the Qt code generator also needs a client-provided
`MyosPciDevice` type matching the wire tuple, with D-Bus argument marshalling
and meta-type registration. The Qt annotation is for code generation only,
not part of the wire signature; Core OS does not ship the Qt type.

## Current failure behavior

For a native test, start `myosd --bus-address="$MYOS_BUS"` on the same explicit
private bus as the client. Pass just `unix:path=/absolute/socket`, not an
address list or a `,guid=...` suffix. `myosd --system` explicitly requests the
local system bus inside a guest; omitting the client's `--bus-address` also
selects the local system bus. Always pass the explicit address when running
the client on the development host.

The daemon returns `org.myos.Error.Unavailable` for unavailable Linux
telemetry, `org.myos.Error.Internal` for invalid backend responses, and
`org.myos.Error.Timeout` for a package query exceeding its runtime limit.
Transport and D-Bus routing can fail independently of the daemon. On CLI
failure, inspect the exit status and stderr; the current slice does not
produce a JSON error envelope.
