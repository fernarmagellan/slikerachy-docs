# Core OS boot foundation

This is a headless x86-64 Arch-based OS image design. It uses Arch Linux's
standard and LTS kernels, firmware and CPU microcode, mkinitcpio,
systemd and systemd-boot. There is no installer or automatic partitioning of
a real disk. The build is not a Secure Boot release.

## Verified disposable Core OS serial demo

```sh
make boot ACCEL=kvm   # or: make boot (TCG)
make boot-check ACCEL=kvm
```

This launches a **newly assembled Core OS root disk** from
`out/demo/current`, not the untouched upstream Arch VM. The builder verifies
the pinned official Arch image signer and the project runtime package
signature, restores the verified Arch filesystem under subordinate IDs,
installs the runtime into the staging tree with guest-only package paths,
sets Core OS identity and the opt-in serial service, then builds the demo
Btrfs root filesystem in a project regular file. The artifacts include
`root.raw`, the signed-source Arch kernel and initramfs, a package manifest
and SHA-256 sums. The launcher verifies these sums and writes only to a
disposable overlay.

Re-create from existing project-local signed inputs (no download or host
package installs from this target). Replace `ARCH_INPUT_DIR` and
`LOCAL_SIGNED_REPO` with the directories actually staged in the source checkout:

```sh
make boot-image \
  ARCH_DEMO_IMAGE=out/helper/ARCH_INPUT_DIR/Arch-Linux-x86_64-cloudimg-20261215.640028.qcow2 \
  MYOS_REPO_DIR=out/repos/LOCAL_SIGNED_REPO
```

The builder refuses to overwrite `out/demo/current`. For a fresh image move
the old artifact to another directory in `out/demo` first.
The boot passes `myos.demo=1` to an artifact-only service that exposes a root
bash console on ttyS0; the QEMU command supplies no NIC, physical devices,
host shares or port forwards. Do not add the service to regular installed
or live images. This demo is direct-kernel boot and does not validate UEFI
media, persistent installation, or ISO. The initial Arch initramfs banner
precedes the switch into the actual Core OS root and multi-user systemd.

## Real UEFI serial disk (normal authentication)

`make boot-uefi ACCEL=kvm` boots `out/demo/uefi/myos-uefi.qcow2` via
OVMF and GRUB with no QEMU kernel bypass. The actual Core OS guest reported
EFI/systemd PID 1, kernel 7.3.8-arch1-1, the unprivileged runtime service and
`myos login:`. Root is locked; the demo root serial unit is not on this
profile. No default password is created. This proves the disk boot path and
login prompt, not an authenticated login/password enrollment, persistence
across reboots, or a live ISO.

Build it from the verified local demo root and signed upstream Arch source
with `make uefi-image ARCH_DEMO_IMAGE=out/helper/ARCH_INPUT_DIR/Arch-Linux-x86_64-cloudimg-20261215.640028.qcow2`.
The normal launcher uses a throwaway overlay. Opting into
`bash scripts/demo-uefi-boot.sh --kvm --persistent` uses a separate
project-local persistent overlay by design. A guest-independent rollback or
installer is not provided by this command.

## Entry points

- `make doctor PROFILE=native|vm|images|all` checks preconditions without
  installing packages; choose one profile, for example `PROFILE=images`.
- `make bootstrap` lists needed software and runs the checks. It does not
  invoke sudo, install packages or modify the host.
- `make rootfs ARCH_SNAPSHOT=YYYY/MM/DD` stages an Arch root tree in
  `out/rootfs` using one dated HTTPS Arch Linux Archive snapshot. It will not
  overwrite an existing tree. ISO and disk artifacts are in `out/images`;
  workdirs and independent package verification keyrings live in `out/work`.
- `make sandbox` starts an ephemeral, private-network nspawn shell from
  that tree. It shares the host kernel, not a boot test. No fallback to host
  root is permitted when private users or nspawn's unprivileged mode fail.
- `make disk` builds an installed system GPT with FAT ESP and ext4 root from
  staged files. It uses only regular project files, never loop or physical
  devices. Default boot entry is Linux; `MYOS_DEFAULT_KERNEL=linux-lts make disk`
  changes it for an independent LTS test build.
- `make iso ARCH_SNAPSHOT=YYYY/MM/DD` stages a read-only Archiso live image
  with Linux and Linux LTS menu entries. Root changes made by the guest are
  ephemeral. Console routing uses ttyS0; the editor is disabled. The headless
  ISO uses the current upstream local-media Archiso hooks; it omits PXE and
  KMS. Image build and boot have not been run.
- `make vm` or `make vm-iso` starts QEMU using read-only OVMF code and a private,
  disposable NVRAM copy. Installed media writes use a throwaway QCOW2 overlay.
  Boot defaults to no NIC, no shares, no physical disks, no host port
  forwarding. `bash scripts/vm.sh disk --network` adds isolated slirp DHCP and a
  VirtIO NIC without Internet forwarding. `--kvm` requires an accessible KVM
  device; `--tcg` forces software emulation.

The image input set is snapshot-pinned and package signatures are required;
Arch repo DBs follow Arch's optional signature policy, while a supplied Core
OS repo requires both DB and package signatures. Inputs and the compiler setup
still need to be recorded to claim a reproducible release; no bit-identical
ISO or QCOW2 has been demonstrated. The disk uses a fresh root filesystem UUID
rather than reusing a UUID across independent builds.

## Runtime packages and guest trust

Run `make release packages repo` to stage a signed development-only runtime
repository. Pass the three values printed by the repo command as environment
variables to both `make rootfs` and `make iso`: `MYOS_REPO_DIR`,
`MYOS_REPO_PUBLIC_KEY` and `MYOS_REPO_FINGERPRINT`. The input repo must be
project-local. The image builder explicitly trusts that pinned key in its
private GPG directory; it does not reuse or modify the host package keyring.
The signing private key must never enter the guest.

Without those values the builders produce an OS-identified Arch foundation
without `myos-runtime`, not an accepted full Core OS. When the signed runtime
package is present, the builders configure its `myosd.service` for boot.
This build-only local repository is not automatically configured as a runtime
upgrade source; its key is not implicitly installed into the guest trust store.
Before enabling guest updates, provision Arch's guest-local keyring and an
explicitly trusted Core OS public key and guest-reachable repo if required.
The guest has no default password, console autologin, exposed SSH server or
assumed preapproved credentials. Serial output/getty routing is configured;
usable interactive authentication still needs secure guest account provisioning.
Guest login, first-boot trust, successful network traffic and authorization
flows were **not** verified by the early boot test.

## Omarchy preflight and isolation fallback

Verified on installed Omarchy (Arch-derived) x86-64: Rust/Git/make, QEMU
11.1.3 with TCG, and OVMF 4 MiB code + variables. KVM is masked by the
read-only execution profile; it initialized successfully in an authorized
scoped QEMU command (QMP reported KVM enabled). Both the TCG and KVM
direct-kernel smoke targets subsequently reached the project PID 1; neither
booted UEFI firmware or the Core OS guest.
Current local Codex execution was missing `arch-install-scripts` (`pacstrap`),
`archiso` (`mkarchiso`), and `mtools` (`mcopy`/`mmd`), and
`unshare --map-auto --map-root-user --mount -- true` failed in the default
read-only shell because `newuidmap` could not set capabilities. Project-scoped
execution verified UID/GID 0 and a 65,536-ID subordinate range with no mounts
performed. Do not change host UID maps, weaken the shell sandbox or run sudo
to work around missing image tooling.

The alternative is a project-local disposable **helper guest** on the same
Omarchy computer. Use a versioned signed
[official Arch ISO](https://archlinux.org/download/) or
[official Arch VM image](https://geo.mirror.pkgbuild.com/images/latest/);
verify the detached signature from Arch before attaching it. For example,
the versioned Arch cloud image and its `.sig` are published in the same
directory; its trust root is the release key documented by
[Arch's arch-boxes project](https://github.com/archlinux/arch-boxes#releases).
If using a cloud image, inject a unique public-key-only cloud-init seed into
the helper; do not use the basic image's published default password. Install
the missing build tools **inside** that guest only. Use a read-only transfer
ISO of the vetted Git tree (no signing private key or unrelated local files)
and a project-local writable guest disk. For export, explicitly stage only
the built ISO/QCOW2/manifests on a separate project-backed transport disk.
No host filesystem sharing, physical block-device passthrough, or host
port forwarding is needed.

The pinned upstream image `Arch-Linux-x86_64-cloudimg-20261215.640028.qcow2`
was cached under `out/helper/ARCH_INPUT_DIR/` and verified against
the official arch-boxes signing key and the published SHA-256. A disposable
QCOW2 overlay under KVM/OVMF, using offline NoCloud data, reached upstream
Linux, systemd and cloud-init `init-local`. The serial log is
`out/helper/<local-helper-run>/serial.log`. Network-online and
time synchronization did not complete in that trial, so the offline
NoCloud provisioning command did not produce a helper-ready marker. The
helper is **not ready**: no runtime-package guest install or image-tool
install ran, and no custom image was produced or exported. This upstream
boot does not validate the Core OS UEFI boot path.

The verified `make early-boot-smoke` path is independent of the build tools:
it uses a read-only existing Omarchy kernel and project PID 1 without a
network adapter or disk. Run `make early-boot-smoke` for TCG, or
`make early-boot-smoke ACCEL=kvm` with scoped KVM access. Neither proves
firmware, full systemd, live ISO, installed disk, standard/LTS kernel
selection, or complete acceptance. Full release
validation still requires both UEFI media paths to reach systemd, project
identity and the real daemon/CLI plus network, package and login checks.

References: [pacstrap](https://man.archlinux.org/man/extra/arch-install-scripts/pacstrap.8.en),
[mkarchiso](https://man.archlinux.org/man/extra/archiso/mkarchiso.1.en),
[Archiso profile format](https://github.com/archlinux/archiso/blob/master/docs/README.profile.rst),
[systemd-nspawn](https://man.archlinux.org/man/systemd-nspawn.1.en),
[Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/),
[QEMU](https://www.qemu.org/docs/master/system/invocation.html).
