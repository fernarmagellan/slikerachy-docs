# slikerachy 0.1 development checkpoint

slikerachy is an Arch-based guest system with a Hyprland desktop, Rust
services, a typed system API, and a CLI/SDK. The stable machine ID is still
`myos`. This checkout is a **tested development checkpoint**, not a
complete or ready-to-install OS release. See [project status](PROJECT_STATUS.md)
for what was tested and what is still blocked.

## Open Hyprland without a password

```sh
make preview-online ACCEL=kvm
```

This opens the separate slikerachy online preview as `myos-user`, not root.
In the guest, `Super+I` opens display settings and `Super+Enter` opens a
terminal where `sky arch help` lists the new commands. The default guest
resolution is 1920×1080 at 100%; use `PREVIEW_RESOLUTION=1280x720` for a
smaller 16:9 window. Use `make preview ACCEL=kvm` to start the earlier offline
preview. Both preview modes are disposable and do not open personal images.
The authenticated workflow below is used for a personal persistent desktop.

## Start the default Hyprland desktop

```sh
make desktop-image DESKTOP_IMAGE=desktop-safe  # choose your own guest password
make start DESKTOP_IMAGE=desktop-safe ACCEL=kvm
```

Log in as `myos-user`; greetd starts the real Hyprland Wayland session with
Waybar and Foot. Omit `ACCEL=kvm` for TCG. Firefox is the guest default. New images use the full signed 2026/12/28
Arch snapshot with Firefox 162.0.2-1. To use guest Internet and keep downloads
and installed apps, start with `make start DESKTOP_IMAGE=desktop-safe ACCEL=kvm NETWORK=nat PERSIST=yes`.
Existing images are not replaced. Older unpatched images are offline-only. See
[desktop development](docs/DESKTOP.md) and [app compatibility](docs/APP_COMPATIBILITY.md)
for setup and verification boundaries.
The working serial rescue below stays separate.

## Boot the verified offline guest

From this checkout, with the locally built artifact present:

```sh
make boot ACCEL=kvm  # faster when /dev/kvm is accessible; make boot uses TCG
```

After the real Linux and systemd boot messages, the guest serial console opens
an actual bash prompt, `root@myos:~#`. Try `myosctl status --json` and exit the
VM with `systemctl poweroff` (QEMU emergency exit: Ctrl+A then X).
The demo has no NIC, host shares or physical disks, and starts with a fresh
writable overlay. Its unauthenticated root console is deliberately local to
this opt-in artifact and is not an installation default. See
[boot development](docs/BOOT.md) for signed inputs, re-creation, tests and limits.

## Start without changing the host

On the existing Arch-based development machine:

```sh
make doctor PROFILE=native
make run
make test
make lint
make early-boot-smoke
```

`make run` builds and uses the actual binaries on a disposable Unix D-Bus
with an unprivileged daemon. It reports the running host's identity honestly;
it does not change the system bus or install services. `make early-boot-smoke`
runs the project's minimal PID 1 in a disposable QEMU TCG VM. It tests a Linux
kernel and early userspace, not the Core OS rootfs or its UEFI/systemd boot.

Use `make packages` after `make release` to stage the runtime package and
`make repo` to create a signed local test repository. These commands never
install the package. See [package development](docs/PACKAGE_MANAGEMENT.md) and
[boot development](docs/BOOT.md). Project outputs are in `out/` and `target/`.

See [architecture](docs/ARCHITECTURE.md), [System API](docs/api/SYSTEM_API.md),
and the [benchmark methodology](benchmarks/README.md).
