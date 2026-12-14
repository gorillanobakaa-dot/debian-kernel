# Rebase of the Gorilla Unleashed patch set from Linux 7.1.2 to 7.2.9

**Version:** 7.2.9
**Date:** 2026-12-14

---

## Summary

A rebase of 13 patches (+189 / -103 against pristine) from Linux 7.1.2 to 7.2.9, plus one config change-set fix (CONFIG_SCSI_MQ_DEFAULT removed), built as Debian and RPM packages. Twelve patches apply with fuzz 0; alc269.c fails 3 of 3 hunks and was ported by anchor. Trust level: built and statically verified, not boot-tested.

## Known alternatives considered

Not available in the source material.

## Architecture impact

None. The patch set changes the same lines as on 7.1.2: the sorted multiset of + and - lines is identical for 13 of 13 patches.

## Toolchain

```
Gorilla Fieldkit debian-kernel pipeline (deps, extract, config, build, rpm, collect), Ubuntu 24.04, gcc 13.3.0, KCFLAGS=-O3 -pipe, bindeb-pkg with KDEB_PKGVERSION=7.2.9, then binrpm-pkg with LOCALVERSION read from include/config/kernel.release.
```

## Resource deltas

N/A: not measured for 7.2.9. bindeb-pkg wall time about 16 minutes on 4 cores. Decompressed RPM and deb images are 72,940,392 bytes each and differ in 69 bytes (build number and timestamp).

## Code changes

| File | Change | Old Behavior | New Behavior |
|------|--------|--------------|--------------|
| `patches/alc269.c.patch` | modified | Hunks anchored in the 7.1.2 sound code. | Ported by anchor: enum entry appended, alc269_fixup_vaio_eapd_5db() before alc269_fixups[], table entry before [ALC269_FIXUP_SONY_VAIO], Sony VAIO vendor quirk re-pointed. |
| `kernel_config_injector.py` | modified | Set CONFIG_SCSI_MQ_DEFAULT, which no Kconfig defines. | The line is commented out. olddefconfig dropped it anyway; the Fieldkit config stage verify failed on it. |
| `patches/*.patch (other 12)` | modified | Generated against 7.1.2. | Regenerated with make_patches.py against pristine 7.2.9; apply with offsets only (reg.c +3, mlme.c +364, hw.c +3, tcp.c -1 and -6). |

## Subsystem changes

**NETWORK:** reg.c, regd.c, mlme.c, hw.c, init.c, gpio.c, btcoex.c, tcp.c, tcp.h carried unchanged in effect; upstream added wdev_running() and an NL80211_IFTYPE_PD case in reg.c.

**OTHER:** thinkpad_acpi.c and dell-pc.c patches are carried but inert: CONFIG_THINKPAD_ACPI is not set and the Dell platform driver is off, as on 7.1.2.

## Test coverage

- **Added:** None.
- **Removed:** None.
- **Notes:** Applying the patches to pristine 7.2.9 reproduces all 14 registry files byte for byte; 248 of 248 config settings verified in the tree and in the packaged /boot/config-*.

## Security posture

No telemetry or network code added. The patch set removes regulatory limits on purpose (Wi-Fi channels, power, DFS radar back-off). The signature on kernel.org sha256sums.asc was not checked; the tarball sha256 b4c5dfbe51a364a6c7f03869200f88c8e1f77403539005f14b7fc6bc91b8d8ba matched.

## Deployment

**Prerequisites:**
- Debian or Ubuntu for the .deb packages, Fedora-type for the .rpm
- A bootloader menu that offers an older kernel
- SHA256SUMS from the release page

```bash
# verify
sha256sum -c SHA256SUMS --ignore-missing
# Expected: Every downloaded file listed with OK.
# install
sudo apt install ./linux-image-7.2.9-unleashed*.deb ./linux-headers-7.2.9-unleashed*.deb
# Expected: GRUB updated, no line starting with E:. Never install linux-libc-dev.
# install
sudo dnf install ./kernel-7.2.9_unleashed*.x86_64.rpm
# Expected: Package installed (Fedora-type systems).
# verify_active
uname -r
# Expected: 7.2.9-unleashed.gorilla-eapd-bbr-<date>--<time>
```

**Rollback:**
  1. Reboot and choose the previous kernel in the boot menu.
  2. Remove the packages.
     `sudo apt remove 'linux-image-7.2.9-unleashed*'`

## Known issues

**[high]** The machine stops during boot on the new kernel.
- Cause: Not boot-tested on real hardware.
- Remedy: Boot the previous kernel and report taint, failed units and the last console lines.

**[low]** The deb and rpm kernels differ in 69 bytes.
- Cause: binrpm-pkg re-links with build number #2 and a new build timestamp.
- Remedy: Set KBUILD_BUILD_TIMESTAMP, KBUILD_BUILD_VERSION, KBUILD_BUILD_USER and KBUILD_BUILD_HOST in both Fieldkit stages.

**[medium]** patch --dry-run fails on alc269.c.
- Cause: Upstream added enum entries, a Yoga Book 9i fixup and a Star Labs quirk around the old anchors.
- Remedy: Use the ported patches/alc269.c.patch, regenerated with make_patches.py.

## Claim sources

| Claim | Basis | Evidence |
|-------|-------|----------|
| alc269.c fails 3 of 3 hunks | 📄 stated in input | 3 of 3 hunks fail |
| 13 patches, +189 / -103 | 📄 stated in input | 13 patches, `+189 / -103` against pristine |
| Not boot-tested | 📄 stated in input | not boot-tested |


---
**How to verify this document:**
`📄 stated in input` — the model's phrasing of something your source text said.
Find the matching line in the original to verify.
`🤖 model inference` — the model's own judgment or synthesis. Treat as opinion,
not measurement. Re-run on the same input and check whether specific numbers
stay consistent between runs.

*Auto-generated DITA-structured technical release notes.*