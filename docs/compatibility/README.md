<a id="readme-top"></a>

# Compatibility Matrix

Compatibility is explicit. A Realme device is **not** compatible just because a similar model is compatible.

Back to [root README](../../README.md) · [Docs](../README.md) · [Safety](../safety/README.md).

---

## Rules

1. **Match exact configuration.** Model + RMX + codename + region + SoC + Android + patch + kernel + firmware + bootloader + current root.
2. **Shared vs per-device.** `shared` = use shared guide only; `per-device` = shared guide + per-device overrides.
3. **No assumed compatibility.** Unknown/untested = not safe to proceed.
4. **Temporary only.** `not-temporary` is not compatible here.
5. **Source + date.** Every row needs a source link + last-verified date.
6. **Rollback.** `verified` requires rollback verified.

---

## Status definitions

Status labels describe the evidence, not a guarantee. Realme-only source labels used by [Realme supported builds](../../devices/realme/README.md#supported-builds):

| Status | Meaning |
| --- | --- |
| Maintainer Verified | Hardware result directly confirmed by a repository maintainer with a linked report. |
| User Reported | Community hardware report with linked evidence, not independently verified by a maintainer. |
| Tested | Hardware run documented by the upstream loader project on this exact target. |
| Experimental | Partial, shell-only, or unstable result. |
| Upstream profile | Device kernel profile shipped upstream with no documented hardware run yet. |
| Unverified candidate | Matching kernel profile exists, but this Realme model is unconfirmed on hardware. |
| Not supported | Hardware run on this exact build reported no root; the loader refused the target or reported the kernel patched. |
| Unknown | Compatibility unknown or missing exact model/firmware/patch/kernel/tool version. |

### Evidence level versus outcome

| Evidence level | Statuses | What it means |
| --- | --- | --- |
| Hardware-tested | Maintainer Verified, User Reported, Tested | Someone ran the loader on real Realme hardware on this exact build. `Tested` is the upstream author's own run; it is not independent or maintainer verification. |
| Experimental | Experimental | A run happened but was partial, shell-only or unstable, or the profile is hidden or experimental upstream. |
| Profile only | Upstream profile, Unverified candidate | A kernel profile or matching kernel exists. No hardware run is documented. |
| Not supported | Not supported | A run on this exact build failed, or the loader refused it. Another loader may still behave differently. |
| Unknown | Unknown | Missing exact model/build/kernel/tool version; not safe to proceed. |

Each row notes technical outcome where source gives one: full UID 0 root, root shell, KernelSU late-load, partial, failed, panic, or reboot. QEMU/emulator runs, vulnerability-check results, and generated profiles are not hardware results. A kernel panic does not prove the kernel is patched. A newer release does not inherit an older result. Check loader live table before running.

---

## Status values

| Status | Meaning |
|---|---|
| `verified` | Tested on exact device + firmware + patch + kernel; rollback verified. |
| `reported` | Reliable upstream report; not independently verified here. |
| `shared` | Shared guide; no per-device changes. |
| `per-device` | Per-device override linked. |
| `partial` | Works with listed caveats. |
| `untested` | Not verified. |
| `unknown` | Compatibility unknown. |
| `not-supported` | Known incompatible for this exact configuration. |
| `not-temporary` | Roots but cannot prove revertibility; not allowed. |

---

## Matrix template

Copy this table. Keep it in this README or per-device README. Sort by model, then Android, then patch.

| Realme model | RMX / model no. | Codename | Region / SKU | SoC | Android | Security patch | Kernel | Firmware / OTA | Bootloader | Current root | Method | Guide type | Guide link | Status | Last verified | Source | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `<model>` | `<RMX####>` | `<codename>` | `<region>` | `<SoC>` | `<x.y>` | `<YYYY-MM-DD>` | `<kernel>` | `<build>` | `locked/unlocked/unknown` | `none/temp/persistent/unknown` | `GhostLock/DirtyFrag/other Realme-only` | `shared/per-device` | `[guide](...)` | `unknown` | `YYYY-MM-DD` | `[source](...)` | `<caveats>` |

---

## Current matrix

No devices are marked `verified` yet. Realme-only source rows are in [Realme supported builds](../../devices/realme/README.md#supported-builds); those source labels are not the same as repository `verified`. Add rows as you test.

| Realme model | RMX / model no. | Codename | Region / SKU | SoC | Android | Security patch | Kernel | Firmware / OTA | Bootloader | Current root | Method | Guide type | Guide link | Status | Last verified | Source | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — | — | [shared](../../guides/temporary-root/README.md) | `unknown` | — | — | No verified Realme device entries yet. |

---

## Per-device rule

If a device has no overrides:

```md
Guide type: shared
Status: shared
Guide link: [Shared temporary-root guide](../../guides/temporary-root/README.md)
```

If a device has overrides:

```md
Guide type: per-device
Status: per-device
Guide link: [Device README](../../devices/RMX####/README.md)
Base guide: [Shared temporary-root guide](../../guides/temporary-root/README.md)
```

---

## Verification checklist

Before marking `verified`, confirm:

- [ ] Exact model + RMX + codename.
- [ ] Exact region / SKU.
- [ ] Exact SoC.
- [ ] Exact Android version + security patch.
- [ ] Exact kernel version + build.
- [ ] Exact firmware / OTA build.
- [ ] Bootloader state recorded.
- [ ] Current root state recorded.
- [ ] Method + upstream source recorded.
- [ ] Temporary root verified.
- [ ] Revert verified (reboot or rollback).
- [ ] No persistent partition changes.
- [ ] Source link added.
- [ ] Last-verified date added.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
