# Development package and repository

`make release` builds real release binaries. `make packages` builds
`myos-runtime` with the first-party PKGBUILD; it uses installed `makepkg`
and `fakeroot`, does not request dependency installation, and writes only
below `out/`. The inputs SHA-256 inventory records the packaged binaries,
policy and API documents. The binaries come from the current development
toolchain. Building on the pinned guest/release toolchain and matching its ABI
remain release tasks.

`make repo` stages that package into a new private `out/repos/myos.*` folder,
creates a throwaway 30-day local-only signing key under `out/work`, signs the
package and database, verifies both signatures, and exports only the public
key and full fingerprint in the repository. The temporary private key is
destroyed when the command finishes. Pass the printed `MYOS_REPO_DIR`,
`MYOS_REPO_PUBLIC_KEY` and `MYOS_REPO_FINGERPRINT` to the image builder
together, with the required `ARCH_SNAPSHOT`. Never import this key into the
host package keyring or distribute it as a release trust anchor.

This path verifies package creation and local repository signatures only.
Actual install/update/removal, independent trust establishment in a guest,
lock/recovery behavior, and the high-level Package API are not yet validated.
The future native transaction backend must use Pacman/libalpm as the source of
truth, preserve signature policy and not create a second installed database.
See [makepkg](https://man.archlinux.org/man/makepkg.8.en),
[repo-add](https://man.archlinux.org/man/repo-add.8.en) and
[libalpm transactions](https://man.archlinux.org/man/libalpm_trans.3.en).
