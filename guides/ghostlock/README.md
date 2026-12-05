<a id="readme-top"></a>

# GhostLock

Realme-only method page for **GhostLock**. Back to [root README](../../README.md) · [Guides](../README.md) · [Shared temporary-root guide](../temporary-root/README.md) · [Realme supported builds](../../devices/realme/README.md).

---

## Status

- **Scope:** Realme-only.
- **Guide type:** shared base + per-device overrides.
- **Compatibility:** `Unknown` until exact Realme model + firmware + patch + kernel is verified.
- **Temporary?** Must be proven; do not list as compatible unless rollback is verified.
- **No exploit steps invented here.**

---

## Specific Realme narzo 70 turbo guide

**Use this complete device-specific guide:**

- **[Realme narzo 70 turbo temporary-root guide](../../devices/realme-narzo-70-turbo/README.md)**

That page links organized assets:

- `assets/apk/Temproot.apk`
- `assets/screenshots/`
- `assets/videos/temproot-app-configuration.mp4`
- Android 15 `.conf`
- Android 16 `.conf`

It includes ordered `Guide root`, Stellar, Canta, KernelSU Next, config-loading, failure recovery, soft reboot, and safety.

---

## Realme entries using GhostLock

See [Realme supported builds](../../devices/realme/README.md#supported-builds) and [Realme narzo 70 turbo](../../devices/realme-narzo-70-turbo/README.md).

### Realme narzo 70 turbo

- Device-specific guide required.
- Match `RE6066L1`.
- Match exact `RMX5003` if applicable; verify on device.
- Android 15 + `6.1.128-android14-11-o-g9f6b860b6402` → `assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf`.
- Android 16 + `6.1.157-android14-11-o-ge61260c00360` → `assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf`.
- `schema_version = 3`.
- **Load correct `.conf` in temp root app.**
- Do not swap Android 15/16 configs.
- **Android 15 tested and working; Android 16 yet to test.**
- Android 15 OTA/flash ZIP linked in device guide; Android 16 OTA link will be updated.
- Separate reusable OTA/local-install/downgrade guide: [guides/ota-local-install/README.md](../ota-local-install/README.md).
- KernelSU Next + modules → **soft reboot only** after modules.

### Realme supported-build source rows

- Realme RMX6699 / SM8750: `CVE-2026-64560`; Android 17; `RMX6699_17.0.0.111(CN01)`; `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k`; **Tested**; loader `cve-2026-64560-rmx6699`.
- Realme 15 Pro 5G / `RMX5101` / `RE60B4L1`: Shark-en `CVE-2026-98260`; `RMX5101_17.0.0.100(EX01)`; Android 17 / ColorOS 17; SPL `2026-11-01`; `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k`; **User Reported** + **Tested** entries.
- Realme GT Neo / `RMX3031` / `MT6893`: `4.14.186+`; `ghostlock-RMX3031`; **Experimental**; stage-1 only upstream.
- Realme GT 7T / `RMX5085` / `RE6090L1`: `6.6.118-android15-8`; `ghostlock-rmx5085`; **Tested**; ReSukiSU.

---

## Upstream sources

Realme GhostLock sources:

- [cve-2026-64560-rmx6699](https://github.com/totsiaw/cve-2026-64560-rmx6699) — `CVE-2026-64560`.
- [Shark-en 2.5.7](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.5.7) — `CVE-2026-98260`.
- [Shark-en 2.5.16](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.5.16) — `CVE-2026-98260`.
- [Shark](https://github.com/kpgc10kai/Shark) — `CVE-2026-98260` chains for selected Realme kernels.
- [Shark upstream binaries](https://github.com/Yunnijian/Shark-Releases) — upstream binaries; **not bundled in this repository**.
- [ghostlock-RMX3031](https://github.com/rubnet/ghostlock-RMX3031) — stage-1 MediaTek `4.14`.
- [ghostlock-rmx5085](https://github.com/Nixbones/ghostlock-rmx5085) — Realme GT 7T.

License, last-checked date, and checksums must be verified from upstream. Not supplied here; not invented.

---

## Compatibility

See [Compatibility matrix](../../docs/compatibility/README.md). Add rows with `Method = GhostLock`. `Ghostlock` is historical casing only.

Minimum match:

- Realme model + RMX + codename + region
- SoC
- Android + security patch
- kernel + firmware
- bootloader + current root
- status + last verified + source

---

## Steps

No additional independent GhostLock steps are claimed. Follow authoritative upstream source and complete device guide. **Do not invent commands.** Keep shared workflow in [Shared temporary-root guide](../temporary-root/README.md); add only GhostLock differences per device.

---

## Verify temporary root

Use method-specific verification. Generic check where supported:

```sh
su -c id
```

Expected root indicator includes `uid=0`. Follow upstream if shell verification differs. Do not assume root if verification is ambiguous.

---

## Safety and disclaimer

Read [Safety](../../docs/safety/README.md). Warning/disclaimer: own/authorized Realme only; use at own risk; no guarantee; no warranty; no responsibility/liability/indemnity; not legal advice; stop `unknown`/`not-supported`/`not-temporary`/mismatch; no untrusted binaries/apps/scripts/modules; no secrets; exact model/firmware/kernel match; no edit/swap `.conf`; verify revert; no one should put a case on me; nothing transfers responsibility; not guarantee no legal claim.

## Revert

Use method-specific rollback. Generic: stop root-using apps/scripts; reboot or documented rollback; verify root is gone; verify no persistent partition change. For Realme narzo 70 turbo, use **soft reboot after modules**, and if already rebooted/shut down re-run temp root app, open KernelSU Next, soft reboot. See device guide.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
