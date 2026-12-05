---
url: https://awesome-temporary-root.pages.dev/devices/realme.md
description: >-
  Temporary-root device reports, exact firmware builds, and compatibility notes
  for Realme phones.
---

<a id="readme-top"></a>

# Realme

Realme-only index for this repository.

Realme devices in this index use dedicated **GhostLock** ports or **DirtyFrag** loaders matched to the device kernel.

Back to [Realme devices](../README.md) · [Shared temporary-root guide](../../guides/temporary-root/README.md) · [Compatibility](../../docs/compatibility/README.md) · [Safety](../../docs/safety/README.md).

---

## Status definitions

Status labels describe the evidence, not a guarantee. See [status definitions](../../docs/compatibility/README.md#status-definitions).

---

## Supported builds

| Device / status | Model | Build or kernel / loader |
| --- | --- | --- |
| Realme RMX6699 <br> **Tested** | RMX6699 (SM8750) | Android 17 / realme UI 17, `RMX6699_17.0.0.111(CN01)`, `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k` (4 KB) <br> Loader: [cve-2026-64560-rmx6699](https://github.com/totsiaw/cve-2026-64560-rmx6699) (`CVE-2026-64560`; Shizuku shell required, KernelSU components not bundled; race can panic; upstream fix in `6.6.147`) |
| Realme 15 Pro 5G <br> **User Reported** <br> [Source](https://github.com/fynks/awesome-temporary-root/issues/49) | RMX5101 / RE60B4L1 | `RMX5101_17.0.0.100(EX01)` (`RMX5101_11.F.10_2100_202611041505`), Android 17 / ColorOS 17, SPL `2026-11-01`, `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` (4 KB) <br> Loader: [Shark-en 2.5.7](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.5.7) (`CVE-2026-98260`) over Shizuku + KernelSU late-load; manager KernelSU `3.3.1 (32680-5)` LKM / Jailbreak mode |
| Realme 15 Pro 5G (Shark-en) <br> **Tested** | RMX5101 | ColorOS 17, `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` <br> Loader: [Shark-en 2.5.16](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.5.16) (`CVE-2026-98260`); upstream reports 3/3 cold-boot runs, separate from the 2.5.7 user report above. |
| Realme GT Neo <br> **Experimental** | RMX3031 (MT6893) | `4.14.186+` <br> Loader: [ghostlock-RMX3031](https://github.com/rubnet/ghostlock-RMX3031) (stage-1 GhostLock port for the MediaTek 4.14 kernel) |
| Realme GT 7T <br> **Tested** | RMX5085 | `RE6090L1`, `6.6.118-android15-8` <br> Loader: [ghostlock-rmx5085](https://github.com/Nixbones/ghostlock-rmx5085); manager ReSukiSU |
| Realme Note 50 <br> **User Reported** <br> [Source](https://www.reddit.com/r/Magisk/comments/1xu5qqg/success_i_have_my_realme_note_50_rmx3834export/) | RMX3834export / RE5C9F | Android 15; fingerprint `realme/RMX3834/RE5C9F:15/AP3A.240905.015.A2/T.R4T2.1784276895:user/release-keys`; security patch `2026-07-01`; `5.15.189-android13-8-g746e08b68bca-ab1` <br> KernelSU LKM `v3.3.1 (32680-5)`; SELinux Enforcing; Seccomp Filter <br> Loader: DirtyFrag (CVE-2026-43284); loader app version unknown |

---

## Specific device guide

**Realme narzo 70 turbo** has a separate README: [devices/realme-narzo-70-turbo/README.md](../realme-narzo-70-turbo/README.md).

It links organized assets: `assets/apk/Temproot.apk`, `assets/screenshots/`, `assets/videos/temproot-app-configuration.mp4`, Android 15 config `assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf`, Android 16 config `assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf`, and KernelSU Next. It includes pasted `Guide root`, properly formatted, with temp-root app instruction to **load correct kernel configuration `.conf`**. Android 15 tested and working; Android 16 yet to test. Android 15 OTA/flash ZIP linked; Android 16 OTA link will be updated.

---

## Additional Realme ports

* [cve-2026-64560-rmx6699](https://github.com/totsiaw/cve-2026-64560-rmx6699) is the first entry in this index on `CVE-2026-64560`, a separate POSIX CPU timer use-after-free from `CVE-2026-98260`.
* [ghostlock-RMX3031](https://github.com/rubnet/ghostlock-RMX3031) targets a MediaTek `4.14` kernel and is marked stage-1 only upstream.

Upstream reference: [ghostlock-rmx5085](https://github.com/Nixbones/ghostlock-rmx5085).

---

## Compatibility notes

* The Realme 15 Pro 5G entry is a user report. It reached `uid=0(root)` on the first attempt (`exploit exit=0`), unloaded `oplus_secure_guard_new`, and ended with SELinux Enforcing. Re-rooting after a full reboot worked through Shark-en's `Verify / root again` button; root itself is still lost on reboot. The build shares the full `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` kernel string with other reports; that is a shared kernel, not cross-model verification.
* The Realme Note 50 entry is a user report. The DirtyFrag app version is unknown.
* A post-OTA follow-up reports Android 16 (36), manager `v3.4.2-spoofed (33355-5)`, Tracepoint hook mode, Hybrid Mount `6.2.6-rc.4`, SuSFS `v2.3.0 (GKI)`, and Zygisk Next `1.5.2 (864-a4a72ce-release)`. The exact post-OTA build is not confirmed. Treat it as separate from the Android 15 row.
* [Shark](https://github.com/kpgc10kai/Shark) ([upstream binaries](https://github.com/Yunnijian/Shark-Releases)) lists `CVE-2026-98260` chains (`6.6.118`, `6.12.38`, `6.12.58`, `6.12.69`, `6.18.21`) for selected Realme kernels. Upstream binaries are not bundled in this repository; verify checksums/signatures from upstream.

---

## Realme-only compatibility rules

* Match full Realme model + RMX + codename + region.
* Match exact Android version + security patch + firmware/OTA build.
* Match full kernel release (`uname -r`), including Android suffix, build id, page size, and vendor hardening. A partial match is not enough.
* A shared kernel string is not cross-model verification.
* A newer release does not inherit an older result.
* Check the loader's live table before running; if kernel or tool version is missing, treat it as `Unknown`.
* This repository is **Realme-only**; non-Realme pages are intentionally omitted.

Return to [Realme devices](../README.md) or [Supported Realme builds](#supported-builds). Back to [root README](../../README.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>
