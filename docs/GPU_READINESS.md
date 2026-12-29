# Headless GPU readiness (design, not an implemented GPU manager)

`Hardware1.ListPciDevices` is PCI inventory. It can include display-class
devices and their bound PCI drivers but it does not claim GPU usage,
temperatures, VRAM, working graphics APIs, or access to DRM nodes.

A future `GPU1` read-only backend should correlate PCI display devices with
DRM nodes through the canonical physical sysfs parent, not a transient
`cardN` number. Inventory must include unbound adapters and allow non-PCI
platform or VirtIO display devices. Distinguish absence, unsupported values,
permission errors and disappearances. Where available, identify the physical
driver separately from transport (e.g. virtio-pci can bind the PCI device
while virtio_gpu binds its VirtIO child). Use optional vendor-specific metrics
with provenance; no constant zeros for unsupported reads. Do not open DRM
device files solely for inventory, enable device passthrough, query the
host's NVIDIA stack from the guest, or require graphics libraries.
A future compositor can acquire devices through the active logind session;
the central daemon should not own KMS or hand out privileged DRM descriptors.

Verify a real serial-only guest with an explicit 2D VirtIO display adapter,
then a negative boot with default VGA and other display devices removed.
`-display none` hides presentation, not emulated hardware. Check firmware
simpledrm independently; only expect an empty inventory if the guest's own
PCI and DRM sysfs exports confirm there is no exposed GPU. Compare the real
CLI/D-Bus result to independent sysfs/udev evidence. Keep mocked cases for
multi-node GPUs, hybrid graphics, disappearance and denied reads separate
from guest and native results. Neither fixtures nor these QEMU guests prove
physical AMD/Intel/NVIDIA behavior, Vulkan, OpenGL, EGL or acceleration.

References: [Linux sysfs rules](https://docs.kernel.org/admin-guide/sysfs-rules.html),
[Linux DRM userspace API](https://docs.kernel.org/gpu/drm-uapi.html),
[QEMU options](https://www.qemu.org/docs/master/system/invocation.html).
