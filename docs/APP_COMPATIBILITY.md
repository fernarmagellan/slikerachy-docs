# Linux application compatibility

A fresh Core OS **desktop** image installs Arch-signed Flatpak, Podman and
Distrobox packages. The guest `myos-user` receives subordinate UID/GID ranges
for rootless containers. No app, Flatpak remote, image, Podman socket, or
container is configured or started by default. Existing images are not
modified. Set `MYOS_APP_COMPAT=0` when provisioning a new image to omit it.

Use the following commands **inside the Core OS desktop guest**, not in
Omarchy. The guest starts offline by default. To fetch an app or container
image, explicitly start your personal guest with networking and a persistent
overlay so the installation survives a reboot:

```sh
make start NETWORK=nat PERSIST=yes
```

The command above runs from the Core OS checkout on Omarchy. It provides
guest Internet access but does not attach host directories, devices, or a
published guest port. Choose trusted upstreams; use the offline launch when
you do not need Internet access. A persistent guest overlay is not a backup.

## GUI applications: start with Flatpak

An app distributed as a Flatpak uses its runtime rather than requiring a
specific distribution's system packages. In the **guest terminal**, as your
regular desktop user:

```sh
flatpak --user remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak --user install flathub org.gnome.Calculator
flatpak info --show-permissions org.gnome.Calculator
flatpak run org.gnome.Calculator
```

This is a real example app from [Flathub](https://flathub.org/en/apps/org.gnome.Calculator),
not an app preinstalled by Core OS. The first app may also download a larger
runtime. Inspect permissions before running a new app; sandbox access varies
with each app's permissions and the host portals. Do not grant broad file or
device access just to make an app run.

## Distribution-specific apps: use a separate userspace

Use **rootless** Podman for a foreign distro command-line environment. After
pulling or importing a trusted image once, run it with no networking, no
directory mounts and no elevated container capabilities. For example, with
the official [Ubuntu image](https://hub.docker.com/_/ubuntu):

```sh
podman pull docker.io/library/ubuntu:24.04
podman run --rm --pull=never --network=none --cap-drop=all \
  --security-opt=no-new-privileges docker.io/library/ubuntu:24.04 cat /etc/os-release
```

Use a reviewed immutable image digest instead of a mutable tag where
reproducibility matters. The container shares the Core OS guest's kernel;
it does not boot a separate distro kernel.

For a **trusted app that needs guest desktop integration**, opt into Distrobox.
As the guest desktop user, with Podman installed and without using `--root`:

```sh
mkdir -p "$HOME/.local/share/distrobox/ubuntu-home"
DBX_CONTAINER_MANAGER=podman distrobox-create --name ubuntu-apps \
  --image docker.io/library/ubuntu:24.04 --home "$HOME/.local/share/distrobox/ubuntu-home"
DBX_CONTAINER_MANAGER=podman distrobox-enter --name ubuntu-apps
# Now inside Ubuntu: install from its trusted repositories, e.g.
sudo apt update
sudo apt install xterm
distrobox-export --app xterm
```

The separate home may reduce dotfile collisions, but **Distrobox is not a
security sandbox**: it integrates with the Core OS guest's desktop, files,
sockets and devices. Do not use it for untrusted programs. Use Flatpak with
reviewed permissions, a rootless Podman container without mounts, or a separate
VM instead, depending on what the app needs. Exporting an app creates a
launcher in the guest; the distro package still lives in the container.
This example is usage guidance, not a verified app or Distrobox first launch.

Never install `.deb` or `.rpm` directly into the Arch-based Core OS root.
Use that distribution's package manager **inside** its container or VM.
Packages requiring a different kernel/architecture, system-level services,
particular GPU or media devices, DRM/anti-cheat, or deep host integration
are not guaranteed to work.

## Isolated verification

The test-only `desktop-qa-apps` artifact can stage a signed local Flatpak
runtime and static test app, plus Alpine's versioned x86-64 minirootfs. These
fixtures are not copied into personal desktop images. The Flatpak probe
checks that it is actually running inside Flatpak, sees its runtime and
cannot read a test file in the guest account's home directory. The Alpine
test checks the official pinned signer and SHA-256 before importing the
archive and running a BusyBox command under rootless Podman with networking
off. Public Flathub downloads, arbitrary GUI apps, and Distrobox first entry
are separate tests; do not infer them from fixture success.

Verified in the offline KVM QA guest as `myos-user`: Arch Flatpak 1.18.6
installed and ran both signed local refs, and the probe could not access the
home sentinel. Arch Podman 6.2.1 reported rootless mode with subordinate IDs,
then imported independently verified Alpine 3.25.1 and ran BusyBox with
`--network=none`, no mounts, and all container capabilities dropped.
Distrobox 1.8.2.6 passed the installed version check; initialization, export,
and third-party applications were not tested.

For development, `tests/fixtures/app-compat/build.sh` takes a project-local
cache of the official Alpine minirootfs, detached signature, and release
keyring. It checks the pinned fingerprint and SHA-256, builds the Flatpak
probe, signs the offline repository with a disposable key, and exports only
public verification material. `tests/e2e/app_compatibility.py --features compat`
consumes the separately authenticated QA image; use its `--help` for inputs.

References: [Flatpak CLI](https://docs.flatpak.org/en/latest/using-flatpak.html),
[Podman rootless mode](https://docs.podman.io/en/latest/markdown/podman.1.html),
[Distrobox security and integration](https://distrobox.it/),
[Alpine signed release images](https://www.alpinelinux.org/downloads/).
