# Source map and provenance

Documentation checkpoint: `26bca29ffae3ab9093c8f77374ee601c1598a8bb`
(`Enable verified Firefox playback in the slikerachy preview`).
This is a provenance identifier from the source workspace; the companion
repositories may have their own publication commit IDs.

| Companion | Role |
| --- | --- |
| [slikerachy](https://github.com/fernarmagellan/slikerachy) | Main source tree, Rust runtime and SDK, packaging, guest configuration, build and QA |
| [slikerachy-kernel](https://github.com/fernarmagellan/slikerachy-kernel) | Boot and image integration based on **stock, signed Arch packages**, not an independent kernel fork |
| [slikerachy-docs](https://github.com/fernarmagellan/slikerachy-docs) | This documentation snapshot and versioned System API contracts |

[Source README snapshot](SOURCE_README.md) preserves the checkpoint's
entry point. The guide tree keeps its original paths where practical.
Local output identifiers were normalized in the boot guide and status
ledger, the remaining release work is distinguished from earlier verified
graphical/network flows, a source-only link now points to this index, and the architecture
guide distinguishes the headless core from the separate GUI guest.
No test logs, private keys, user data or VM disks are part of this bundle.

## Desktop profile

Source repository paths: [guest desktop manifest](https://github.com/fernarmagellan/slikerachy/blob/main/rootfs/desktop/packages.x86_64)
and [desktop configurations](https://github.com/fernarmagellan/slikerachy/tree/main/rootfs/desktop).
The host and guest are separate; these files are staged into guest images.

## Package implementation

[Historical read-only adapter notes](managers/packages/README.md),
[current Packages1 integration status](PROJECT_STATUS.md), and the
[disposable package transaction fixture](tests/package/README.md).

## API contracts

- [System overview](docs/api/SYSTEM_API.md)
- [System1](docs/api/org.myos.System1.xml)
- [CPU1](docs/api/org.myos.CPU1.xml)
- [Memory1](docs/api/org.myos.Memory1.xml)
- [Hardware1](docs/api/org.myos.Hardware1.xml)
- [Drivers1](docs/api/org.myos.Drivers1.xml)
- [GPU1](docs/api/org.myos.GPU1.xml)
- [Storage1](docs/api/org.myos.Storage1.xml)
- [Packages1](docs/api/org.myos.Packages1.xml)

The XML is the pinned read-only wire surface. CLI JSON presentation and
availability are documented separately; a successful native API test
does not imply a production system service or mutation path.
