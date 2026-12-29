# slikerachy desktop profile

This profile adds upstream Hyprland to a separate Core OS guest rather than
configuring the installed Arch host. The image selects `graphical.target`.
Greetd shows a local username/password prompt on VT1 using tuigreet. A
successful PAM/logind login launches the Wayland compositor as `myos-user`,
a normal user outside the sudo/wheel groups. There is no automatic graphical
login, root graphical session, or committed password. The inherited demo root
serial unit is disabled and masked; the normal authenticated serial getty on
`ttyS0` remains available. Switching the guest to `multi-user.target` at boot
provides console recovery without starting the greeter.

The signed official Firefox package is the guest default for HTTP, HTTPS, HTML
and XHTML. Open Firefox with Super+B or find it by name in Wofi. These are
guest system defaults and can be overridden by the guest user; they do not
change any browser settings on the installed Arch host.

The profile installs a compact Core OS Waybar, launches Foot on first login,
and supports these shortcuts:

| Shortcut | Action |
|---|---|
| Super+W or Super+Q | Ask the active window to close normally |
| Super+Space | Open the Wofi application launcher |
| Super+Enter / Super+B | Open Foot / Firefox |
| Super+I | Open slikerachy Settings (on the new desktop images) |
| Super+Arrow / Super+Shift+Arrow | Focus / move the window in that direction |
| Alt+Tab | Focus the last window |
| Super+F / Super+D | Toggle fullscreen / maximize |
| Super+A / Super+C | Toggle floating / center a floating window |
| Super+1…0 / Super+Page Up or Page Down | Select workspace 1…10 / previous or next workspace |
| Super+Alt+1…0 | Move the window and follow it |
| Super+Shift+1…0 | Move the window without following it |
| Super+left-drag / Super+right-drag | Move / resize the window |
| Super+Shift+E | End the guest Wayland session and return to greetd |

`Super` is the Windows/Meta key. These guest shortcuts follow the Omarchy
layout, but launch guest applications. Existing images keep their old settings.

Hyprland is obtained from signed official Arch packages together with the
profile's dependency closure. Use the same archive snapshot for the staged
base and the full package transaction; never mix date snapshots or disable
signature verification. The list lives in
[`rootfs/desktop/packages.x86_64`](../SOURCE_MAP.md#desktop-profile).
The Lua configuration is selected for Hyprland 0.55 and newer, and the
Hyprlang configuration serves older releases. Mesa and virtual graphics stay
inside the guest; no host compositor socket, host filesystem share, or host
display configuration is required. The visual VM launcher supplies its own
virtual graphics device and project-local display endpoint.

## Passwordless offline preview

Run `make preview ACCEL=kvm` inside the project to launch Hyprland from a
separate disposable guest. It builds or reuses `out/demo/desktop-preview-keys`
from the pinned signed inputs. Closing the old QEMU window and running the
same command opens a new session with the updated shortcuts; a running VM is
never updated or stopped by the build. To launch the earlier image instead,
use `make preview ACCEL=kvm PREVIEW_IMAGE=desktop-preview`.

Preview does not request a password, inspect a
personal image, attach network or shared host paths, or retain the writable
overlay. The guest's root and desktop-user passwords are locked. Greetd starts
one session as non-root `myos-user`. Closing the QEMU window discards the
session; start preview again to reopen it. `NETWORK=nat` and `PERSIST=yes`
are rejected in preview. These controls do not change `make start` or the
authenticated desktop profile.

## Passwordless online preview

```sh
make preview-online ACCEL=kvm
```

Use this explicitly when you want to browse without setting a guest password.
The regular `make preview` has no network adapter; Firefox can display
`NS_ERROR_OFFLINE` there. The new command opens a separate passwordless
Hyprland guest from `out/demo/desktop-preview-slikerachy-audio`, with a patched
Firefox from the signed Arch snapshot. In the new window, open Firefox with
`Super+B`. To launch the preceding slikerachy image without guest audio, use
`make preview-online ACCEL=kvm ONLINE_PREVIEW_IMAGE=desktop-preview-slikerachy`.
The older `ONLINE_PREVIEW_IMAGE=desktop-preview-online` is also unchanged.
No active VM or personal image is modified. Closing the window discards all
changes in that guest; neither preview supports `PERSIST=yes`.

The online guest gets a virtual Ethernet adapter and QEMU user NAT. There are
no forwarded inbound ports, bridged adapters, or shared host directories.
NAT is not an outbound firewall: the guest can reach the Internet and may
reach host or LAN services. Use the ordinary offline preview if you do not
want it to access a network. `make preview-slikerachy-check ACCEL=kvm`
checks the real display, guest CLI and GUI using their own disposable session.
The earlier online image retains `make preview-online-check ACCEL=kvm`.

## Sound in the online preview

Start a new online preview to get the virtual playback device; an already
running QEMU window cannot gain it from this update. The audio-enabled
slikerachy preview routes guest playback to the host's current default
PipeWire or PulseAudio output. The guest has no microphone or capture device,
and the launcher does not change the host's default output or volume.

The launcher prefers PipeWire and falls back to PulseAudio. You can explicitly
choose `PREVIEW_AUDIO=pa`, or set `PREVIEW_AUDIO=off` for a silent launch.
The audio test (`make preview-audio-check ACCEL=kvm`) plays only a local
synthesized tone in the isolated guest. No capture file is made by the normal
interactive launcher.

## Display and guest help

The slikerachy preview presents a 1920×1080 16:9 virtual display by default;
Hyprland uses 100% scale rather than fractional scaling. If the window does
not fit on your physical screen, use the other 16:9 launch mode:

```sh
make preview-online ACCEL=kvm PREVIEW_RESOLUTION=1280x720
```

QEMU and the host compositor can still rescale the outer window. The guest
resolution does not change the physical screen or its host settings.

Open **slikerachy Settings** from the application menu or use `Super+I`.
It sets the guest monitor to a supported mode and an integer scale. Keep a
change to save it for your guest account; an unconfirmed change reverts after
15 seconds. Preview overlays are thrown away when QEMU closes. In a personal
image, saved settings follow the guest overlay only if you launch with
`PERSIST=yes`.

From a terminal inside the guest, use:

```sh
sky arch help
sky arch help apps
sky arch status --json
```

The existing `myosctl` commands, machine ID `myos`, and system-bus interface
names do not change.

## Build and start

From the project root in your Omarchy terminal:

```sh
make desktop-image DESKTOP_IMAGE=desktop-safe
make start DESKTOP_IMAGE=desktop-safe ACCEL=kvm
```

The first command uses the cached signed Arch QCOW2, a full signed
2026/12/28 package snapshot (Firefox 162.0.2-1), and the separate
`desktop-cache-safe` package cache. It prompts for an
independent guest-only password (12–128 characters, no more than 256 UTF-8 bytes).
Typing is hidden. A short password or mismatched repeat asks again instead of
ending the build. Ctrl+C or EOF cancels without creating a personal image.
If the signed upstream input is in a
different project-local directory, supply `ARCH_DEMO_IMAGE=...`; its
detached signature and pinned signing key must be beside it. No host
packages or host account settings are changed. Sign in as `myos-user`
with the password you just selected. Omit `ACCEL=kvm` for TCG. The desktop
launcher starts a fresh disposable overlay; changes inside that session
are not persisted by default. `make desktop` and `make start` are
equivalent. `make boot ACCEL=kvm` remains the separate serial demo.

To make a new image without changing an existing desktop, give it a new name:

```sh
make desktop-image DESKTOP_IMAGE=desktop-apps
make start ACCEL=kvm DESKTOP_IMAGE=desktop-apps
```

The name must be `desktop` or a short lowercase/hyphen name such as
`desktop-apps` or `desktop-safe`. The builder will not replace an existing image or use a QA
artifact as the personal desktop. A named build does not migrate changes
from a separate desktop's saved overlay.

## Internet and saved guest data

The default is offline and changes are discarded when the VM closes.
Use NAT only with an image containing patched Firefox and a verified package
manifest. The launcher refuses packages older than Firefox 162.0.1 because of
[Mozilla MFSA 2026-142](https://www.mozilla.org/en-US/security/advisories/mfsa2026-142/).
Keep an old image offline, and create a new named image from a newer
complete signed Arch snapshot rather than modifying or overwriting it.
To allow Firefox or other apps to use the Internet and keep downloads, browser
data and installed apps in this named **guest**, opt into both:

```sh
make start DESKTOP_IMAGE=desktop-safe ACCEL=kvm NETWORK=nat PERSIST=yes
```

Omit `DESKTOP_IMAGE=desktop-safe` only if you built the default `desktop` image.
If using TCG, omit `ACCEL=kvm`. QEMU user NAT has no inbound forwarding,
bridging or host filesystem shares; the guest can reach network endpoints
(including potentially host/LAN services), so this is not a network
sandbox. The persistent QCOW2 and OVMF state stay inside the project and are
locked to that image's checksum; the launcher rejects a changed base instead
of risking existing data. To keep state, use `PERSIST=yes` on later starts
with the same name. Offline/disposable starts never reuse it. `make clean`
refuses to remove personal desktop images or saved guest state. Back up both
the base and matching overlay if the guest files are important; restore them
to the same paths.

See [app compatibility](APP_COMPATIBILITY.md) for Flatpak and running another
Linux userspace inside the Core OS guest.

When the verified `out/demo/managers-v2` runtime is present, the default build
uses it (`myos-runtime 0.1.0-2`), matching the Firefox/apps QA build. If that
image is missing, the build uses `current`. Choose
`DESKTOP_RUNTIME=current` to explicitly use the first serial-demo base
(`0.1.0-1`). The normal launcher refuses all QA image names and any image
without a successful personal-provisioning marker.

## Verified desktop behavior

A separate disposable KVM/UEFI guest built from the signed Arch Archive
snapshot 2026/12/15 ran Hyprland 0.57.2-4, Mesa 26.3.1-3, greetd 0.10.3-2,
Foot 1.28.0-2 and Waybar 0.16.0-3. The graphics harness authenticated
`myos-user` at the real VT1 greeter with QEMU virtual keyboard input.
The guest reported the active non-root graphical seat, an actual
Hyprland Wayland socket and monitor over VirtIO GL, Waybar and a native
(non-XWayland) Foot client. Sending Super+Enter through QMP opened a second
native Foot client, which was independently checked through the live
compositor. QMP did not expose accelerated framebuffer readback; there is
no screenshot verification. The production profile does not use the QA key
or password.

Two disposable guest runs checked the browser behavior. The earlier offline
KVM guest verified Firefox is the guest default for HTTP, HTTPS, HTML and
XHTML and that opening a local page with `xdg-open` uses real native Wayland
Firefox. The newer full signed 2026/12/28 guest with Firefox 162.0.2-1
verified greetd login, Hyprland, native Firefox from virtual Super+B,
HTTP/HTTPS defaults, real VirtIO DHCP, DNS and certificate-verified HTTPS
to Mozilla via guest curl in the same NAT run. Rendering the external site
inside Firefox was not verified. Its published image, package manifest and
snapshot each passed SHA-256 verification. The old Firefox 162.0-1 image
still refuses NAT.

The persistent overlay was tested by actual QCOW2 block writes/reads across
launches and rejecting a reused overlay against a changed base. That storage
test did not verify a real browser download carried across interactive
desktop sessions.

## Provisioning details

Without a provisioned credential, the desktop user is deliberately locked.
To provision an image, create a project-local mode-0600 file beneath `out/`
containing one SHA-512 crypt hash, e.g. generated from an interactive
`openssl passwd -6` prompt without giving the plaintext as an argument.
Pass its path to the desktop image builder as
`MYOS_DESKTOP_PASSWORD_HASH_FILE`. The builder consumes the hash via stdin
to the guest account tool; it is not part of the repository or a shared
universal password. Keep credential-bearing images private. For a smoke test,
use a unique disposable credential and erase any temporary host test credentials
afterward.

See [Hyprland's official configuration guide](https://wiki.hypr.land/configuring/core/),
[the official Arch Hyprland package](https://archlinux.org/packages/extra/x86_64/hyprland/),
and [the greetd configuration manual](https://man.archlinux.org/man/greetd.5.en).
