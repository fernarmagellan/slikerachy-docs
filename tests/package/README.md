# Disposable guest package acceptance

Build signed test data as the regular project user:

```sh
tests/package/build-fixture.sh
```

Use the printed project directory and record its `fingerprint` separately.
The builder has no Pacman commands; it creates two versions of a synthetic
package and signs the packages and repository databases. The negative controls
use the same signing key but intentionally mismatched DB and package signatures.
The temporary private key is deleted after building. The public key expires
after seven days; regenerate rather than bypassing signature checks.

In a freshly booted disposable **Core OS QEMU/KVM guest**, add
`myos.package-test=1` to the guest kernel command line and make the fixture
directory and guest runner available read-only using the boot/test harness.
Run on the guest serial console as root (not on the development host), replacing
the directory and full fingerprint with the development-side values:

```sh
bash guest-transactions.sh /mnt/fixture DEV_FIXTURE_FULL_FINGERPRINT
```

The runner refuses to proceed without Core OS identity, QEMU/KVM detection and
the explicit command-line marker. The generated Pacman config contains only
the local file repository; keys, cache, installed DB, hooks and target root
are temporary beneath guest `/run`. Policies require trusted package **and**
database signatures. The test expects signature failures before the positive
cases: preview without installing, install 1.0-1, upgrade to 2.0-1, remove,
then assert absence in both target filesystem and installed package database.

Success prints `PASS myos-package-test signature-rejection preview install upgrade remove`.
A fixture build is not a guest execution result. This test does not validate the
production runtime package lifecycle, power-loss recovery, upstream package
provenance, or policy integration with a high-level Package API.

## Automated KVM/TCG serial proof

If the signed Core OS demo artifacts already exist, create a **new** regular
fixture ISO under `out/package-test/` with only the synthetic fixture
directory and runner:

```sh
# Set FIXTURE_DIR to the absolute output of build-fixture.sh and
# FINGERPRINT to the independently recorded fixture fingerprint.
xorriso -as mkisofs -R -V MYOS_PACKAGE_TEST \
  -o out/package-test/fixture.iso -graft-points \
  "/fixture=$FIXTURE_DIR" "/guest-transactions.sh=$PWD/tests/package/guest-transactions.sh"
python3 -B tests/package/verify-guest.py \
  "$PWD/out/package-test/fixture.iso" "$FINGERPRINT" --accel kvm
```

Use `--accel tcg` if KVM is unavailable. The profile passes the marker only
for this test, uses a disposable overlay and read-only optical media, and
disables networking. The serial verifier powers the guest off and writes a
bounded log under `out/logs/`. Do not overwrite an existing fixture ISO.
