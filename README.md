# slikerachy documentation

slikerachy is a tested **Arch-based x86-64 guest development checkpoint**
with a Hyprland desktop, a Rust system daemon and an inspectable D-Bus API.
Its stable OS identifier is `myos`. This is not an installer or a production OS
release. The kernel is the stock Arch Linux distribution build, not a
custom slikerachy kernel.

**[Source](https://github.com/fernarmagellan/slikerachy)** ·
**[Kernel and boot companion](https://github.com/fernarmagellan/slikerachy-kernel)** ·
**[Source map and provenance](SOURCE_MAP.md)**

## Start here

Run these commands **from the source checkout**, not this documentation
repository. The preview expects its verified image or the supported
project-local signed build inputs. Start with `make doctor PROFILE=vm`;
if no image is present, follow the [signed input and boot guide](docs/BOOT.md)
and [desktop setup](docs/DESKTOP.md). Use `ACCEL=tcg` if KVM is unavailable;
KVM is the verified graphical configuration.

```sh
make preview-online ACCEL=kvm
```

The online preview opens a disposable, unprivileged Hyprland session.
Super+Space opens the app menu, Super+B opens Firefox, and Super+I opens
display settings. Super+W or Super+Q asks the focused window to close.
Run these inside Foot (Super+Enter):

```sh
sky arch help
sky arch help apps
sky arch status --json
```

Use `make preview ACCEL=kvm` to stay offline. The online preview uses QEMU
user NAT, which is **not** an outbound firewall; it exposes no forwarded
inbound ports and shares no host directories. Closing either preview discards
guest changes. For authenticated, persistent use, follow the
[personal guest guide](docs/DESKTOP.md#internet-and-saved-guest-data).

## Documentation map

| Guide | What it covers |
| --- | --- |
| [Desktop and controls](docs/DESKTOP.md) | Provisioning, online/offline previews, shortcuts, Settings, browser and audio |
| [Boot and images](docs/BOOT.md) | Signed inputs, graphical vs. serial boot, UEFI and build prerequisites |
| [Architecture and trust boundaries](docs/ARCHITECTURE.md) | Guest/host boundary, unprivileged daemon and client contracts |
| [System API](docs/api/SYSTEM_API.md) | Versioned typed interfaces, SDK and CLI behavior |
| [API XML index](SOURCE_MAP.md#api-contracts) | Eight directly inspectable D-Bus interfaces |
| [Packages and repositories](docs/PACKAGE_MANAGEMENT.md) | Signed runtime packaging and current transaction scope |
| [Installed-package inventory adapter](managers/packages/README.md) | Historical adapter notes; see [current status](PROJECT_STATUS.md) for verified Packages1 integration |
| [Guest package fixture](tests/package/README.md) | Disposable signature rejection and install/upgrade/removal test |
| [Linux app compatibility](docs/APP_COMPATIBILITY.md) | Flatpak, rootless Podman and Distrobox evidence and boundaries |
| [GPU readiness](docs/GPU_READINESS.md) | Read-only hardware inventory versus virtual rendering |
| [Benchmarks](benchmarks/README.md) | Native CLI plus private IPC methodology |
| [Project status](PROJECT_STATUS.md) | Evidence, caveats and remaining release work |

## What was actually verified

- A project-built UEFI/KVM guest with native Hyprland, Waybar, Foot, and
  non-root launch. The current online preview is independently disposable.
- Firefox loaded genuine HTTPS pages. Guest playback was detected in a
  scoped virtual audio test; physical speaker audibility was not measured.
- 1920×1080 at 1× by default, plus the verified 1280×720 fallback.
  The display app applied a real scale change, reverted it, and kept a
  confirmed setting across a guest compositor reload. Preview changes do not
  outlive the VM; personal guest settings require the persistent overlay.
- Eight D-Bus interface contracts and read-only inventory. A separate signed
  guest package fixture proved signature rejection and package operations,
  not production update or recovery.

A custom live ISO, physical hardware installation, hardware-wide GPU
compatibility, and a full system-management/rollback API are **not verified**.
See the linked status ledger for exact scope. Do not substitute an unsigned
package or disable signature enforcement just to make a build run.
