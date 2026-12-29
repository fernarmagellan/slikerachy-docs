# Scope and trust boundaries

* **Base**: stock Linux/Arch packages, mkinitcpio, systemd and UEFI tooling. Image
  artifacts are regular files with project-local caches and keyrings. The
  surrounding Omarchy host is not the guest OS; the Linux kernel running under
  a userspace container is the host kernel.
* **Daemon**: `myosd` owns the one well-known D-Bus name `org.myos`.
  Versioned interfaces live under `/org/myos`. Release configuration stages
  an unprivileged `myosd` account and grants it name ownership. The supported
  read methods are explicitly allowed; service units and policy are packaged
  for the guest, not installed on the development host.
* **Managers**: collect typed observations through narrow Linux adapters.
  JSON is CLI presentation, not the D-Bus transport. Clients use the SDK and
  do not read Linux paths or execute privileged commands on behalf of the daemon.
* **Mutations**: not implemented in this checkpoint. A future authorized
  operation must bind to the caller's authenticated unique bus name, check
  narrowly scoped policy just before mutation, and execute a reviewed typed
  action using a dedicated service rather than a generic command runner.
  Package plans need to be validated again before apply; Pacman/libalpm owns
  the installed state and package locks. No universal rollback is assumed.
* **Native workflow**: a private Unix bus, real binaries, no guest unit install.
  This proves the API/SDK/CLI leg but not guest authorization or service activation.
  No build tool should enable devices, install packages, alter account maps, or
  elevate privileges by default.
* **Desktop separation**: the headless Rust core and its API do not depend
  on Qt, Wayland, Vulkan, or a graphical session. A separate guest desktop
  profile uses signed Arch Hyprland, Mesa and VirtIO graphics. Hardware
  inventory is read-only; guest graphics proof is not physical GPU or
  renderer validation.

Reference: [D-Bus API design](https://dbus.freedesktop.org/doc/dbus-api-design.html)
and [polkit action authorization](https://polkit.pages.freedesktop.org/polkit/).
