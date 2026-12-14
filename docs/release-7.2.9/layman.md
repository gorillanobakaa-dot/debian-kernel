# Gorilla Unleashed kernel 7.2.9 — Gorilla Unleashed moves up to Linux 7.2.9, not yet started on real hardware

**Date:** 2026-12-14
**Previous version:** 7.1.2

---

## Why this release exists

This is the Gorilla Unleashed kernel moved from Linux 7.1.2 to Linux 7.2.9. The kernel is the program that lets every other program use the hardware. This one is set up for older laptops, the Sony VAIO SVE first, and removes limits that cost them speed, range and volume. Every change from 7.1.2 is still here; none was added or taken away. Twelve of the thirteen patches fitted exactly. The speaker patch had to be moved by hand because Linux added new lines around it. One dead setting was removed.

## What you will notice

**Base Linux**
- Before: Linux 7.1.2
- After:  Linux 7.2.9
- Affects: everyone

**Speaker boost patch**
- Before: It sat in its old place in the Linux sound code.
- After:  It sits in the new layout. The changed lines are identical.
- Affects: Sony VAIO owners

**One old build setting**
- Before: A setting that no longer exists in Linux was listed and silently ignored.
- After:  It is removed from the list. It did nothing in 7.1.2 either.
- Affects: nobody

## Deliberately not done

- **linux-libc-dev and the kernel-headers RPM** — They replace the system's own userspace kernel headers, which can break other programs.
- **Speed, battery and heat measurements** — They need a real laptop. Every such number is not measured.
- **The ThinkPad and Dell patches** — They are carried but switched off, as in 7.1.2, because those drivers are not built.

## Privacy and security

Privacy is unchanged. Nothing in the patch set reads, sends or collects anything, and there is no telemetry. The Wi-Fi changes let the card use channels and power levels your country may not allow, and the kernel does not step back when it hears radar. Near an airport, a weather radar or a harbour this can disturb equipment. Whether it is allowed where you live is a question for your local radio authority.

## How to install

**Before you start:**
- A computer running Debian or Ubuntu (use the .deb files) or Fedora or a similar system (use the .rpm files).
- You can pick an older kernel from the start-up menu (GRUB) when the computer starts.
- You accept that this kernel ignores some radio rules on purpose.
- The package files and the file SHA256SUMS from this page are in your Downloads folder.

**Step 1:** Open a terminal. On Ubuntu press the Super key, type Terminal and press Enter.
✓ A window with a blinking cursor opens.

**Step 2:** Go to the folder where your browser saved the downloads.
```
cd ~/Downloads
```
✓ The prompt shows the Downloads folder.

**Step 3:** Check each file against its checksum.
```
sha256sum -c SHA256SUMS --ignore-missing
```
✓ Each file you downloaded is followed by OK. If any line says FAILED, stop and delete that file.

**Step 4:** On Debian or Ubuntu, install the image and the headers (never linux-libc-dev). Type your password when asked.
```
sudo apt install ./linux-image-7.2.9-unleashed*.deb ./linux-headers-7.2.9-unleashed*.deb
```
✓ The last lines mention updating GRUB and no line starts with E:.

**Step 5:** On Fedora and similar systems, install the RPM instead.
```
sudo dnf install ./kernel-7.2.9_unleashed*.x86_64.rpm
```
✓ dnf reports the package as installed.

**Step 6:** Restart, choose the new kernel in the start-up menu, open a terminal and check the kernel name.
```
uname -r
```
✓ The name starts with 7.2.9-unleashed.gorilla-eapd-bbr-. Anything else means you are still on your old kernel, which is safe.

**To go back:** Restart and choose your previous kernel in the start-up menu (on Ubuntu, under Advanced options). To remove this kernel on Debian or Ubuntu, type: sudo apt remove 'linux-image-7.2.9-unleashed*'. Your files are not touched by installing a kernel.

## If something goes wrong

**The screen stops with text on it, or goes black, after choosing the new kernel.**
The kernel did not start on your machine. It has not been started on real hardware yet.
What to do: Hold the power button to switch off, start again, choose your previous kernel, and report what you saw to the maintainer.
Status: investigating

**The new kernel is not in the start-up menu.**
The install did not finish, or the menu is hidden.
What to do: On Ubuntu, hold Shift (older machines) or tap Esc (newer machines) while starting.
Status: deferred

**Wi-Fi does not connect on the new kernel.**
The Wi-Fi changes are made for Atheros cards such as the AR9485 in the VAIO. Other cards are not tested.
What to do: Choose your previous kernel.
Status: deferred

**sha256sum says No such file or directory.**
You are in the wrong folder, or the file name differs.
What to do: Type ls and press Enter to see the files in the folder.
Status: fixed in the guide

## Common questions

**Q: Should I install this today?**
A: Only if you can pick an older kernel at start-up and accept the radio rules point. It has not been started on a real laptop yet, so wait for the maintainer to confirm it boots on the VAIO if you need the machine tomorrow.

**Q: Will it touch my files?**
A: No. Installing a kernel adds a start-up menu entry and files in /boot and /lib/modules. Your existing kernels stay.

**Q: Is it faster or lighter on battery?**
A: Not measured for 7.2.9. Stronger Wi-Fi transmission uses more power than weaker transmission.

**Q: How big is the download?**
A: About 40 MB for the Debian pair and about 46 MB for the RPM trio, from the measured file sizes in docs/VERIFIED_MEASUREMENTS.md.

**Q: How do I know the files are the ones that were built?**
A: Run the checksum command in the install steps. Every file you downloaded must show OK.

## Bottom line

This release carries every Gorilla change from 7.1.2 onto Linux 7.2.9 and removes one dead setting. The patches rebuild every shipped source file exactly, and all 248 required settings are confirmed. The packages were built on GitHub's machines from kernel.org's own copy of Linux, checked against kernel.org's published checksum. It has not been started on real hardware, and speed, battery and heat are not measured. The Debian and RPM kernels carry different build stamps, so they are not identical files. Keep your old kernel installed beside it and treat the first boot as a test.

## Claim sources

| Claim | Basis | Evidence |
|-------|-------|----------|
| Twelve of thirteen patches fitted exactly | 📄 stated in input | Twelve of thirteen fitted exactly |
| Not started on real hardware | 📄 stated in input | has not been started on real hardware yet |
| All 248 settings confirmed | 📄 stated in input | All 248 were confirmed |


---
**How to verify this document:**
`📄 stated in input` — the model's phrasing of something your source text said.
Find the matching line in the original to verify.
`🤖 model inference` — the model's own judgment or synthesis. Treat as opinion,
not measurement. Re-run on the same input and check whether specific numbers
stay consistent between runs.

*Auto-generated plain-language release notes.*