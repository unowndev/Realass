<a id="readme-top"></a>

# Realass — Realme-Only Temporary Root Guide

> **README-only documentation repository for temporary rooting ("temproot") of Realme devices only.**
> Shared guides for devices that work the same + per-device guides for devices that need different steps + a compatibility matrix + copyable templates.

[![Repository](https://img.shields.io/badge/repo-unowndev%2FRealass-1f6feb)](https://github.com/unowndev/Realass)
[![Docs style](https://img.shields.io/badge/docs-README--only-2ea44f)](templates/README.md)
[![Template](https://img.shields.io/badge/template-Best--README--Template-8957e5)](https://github.com/othneildrew/Best-README-Template)
[![Compatibility](https://img.shields.io/badge/compatibility-matrix-orange)](docs/compatibility/README.md)

Original seed line preserved: **Guide Dedicated to REALME devices - Dirtyfrog, Temproot, Ghostlock**. Current Realme-only index: **GhostLock + DirtyFrag** on exact Realme builds. See [Realme supported builds](devices/realme/README.md).

---

## Table of Contents

<details>
  <summary>Expand</summary>

- [About](#about)
- [What "temporary" means](#what-temporary-means)
- [Reading order](#reading-order)
- [Compatibility model](#compatibility-model)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Shared guide vs per-device guide](#shared-guide-vs-per-device-guide)
- [Method index](#method-index)
- [Devices](#devices)
- [Resources](#resources)
- [Safety, warnings, and disclaimer](#safety-warnings-and-disclaimer)
- [Templates](#templates)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

</details>

---

## About

**Realass** is a documentation hub for applying **temporary root** to **Realme** devices. It is intentionally **README-only documentation**: every page is Markdown, every cross-reference is a hyperlink, and every reusable pattern is a template you can copy. Organized non-documentation assets live under `assets/`.

This repository is built for two realities at once:

1. **Some Realme devices share the same guide.** One shared base guide + a tiny compatibility entry per device.
2. **Some Realme devices need a different guide.** A shared base guide + a per-device override that documents only the differences.

The goal is **compatibility across every supported Realme model**: nothing is assumed to work on every Realme. A guide is only "compatible" when it names the exact Realme device, firmware, Android version, security patch, kernel, SoC, bootloader state, method, and verified result. Non-Realme devices are out of scope.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## What "temporary" means

In this repo, **temporary rooting / temproot** means obtaining root privileges **without permanently modifying** the device, bootloader, partitions, or persistent root state—and being able to **revert to the un-rooted state**, usually by rebooting or by following a documented rollback.

It does **not** mean:

- permanent root;
- bootloader unlocking as an end goal;
- modifying `/system`, `/vendor`, `/boot`, `boot.img`, `vbmeta`, or partitions;
- shipping exploit binaries in this repository;
- bypassing security controls on a device you do not own or are not authorized to test.

Every method page must state **how temporary it is**, **what it changes**, **how to verify root**, and **how to revert**. If a method cannot prove revertibility, mark it **not temporary** and do not list it as compatible here.

> Assumption: you read “temporary routeing” as **temporary rooting**. If you meant **temporary network routing** (e.g. `adb reverse`, USB tethering, hotspot, port forwarding, VPN routing), rename `guides/temporary-root/` to `guides/temporary-routing/` and adjust the compatibility columns.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Reading order

1. **[Safety](docs/safety/README.md)** — read first. Backup, warranty, security, brick risk, rollback, no untrusted binaries.
2. **[Terminology](docs/terminology/README.md)** — Realme naming, codenames, RMX numbers, Android, patch, kernel, SoC, bootloader, `su`, `magisk`, `kernelsu`, `apatch`, `temproot`.
3. **[Devices](devices/README.md)** — find your exact Realme model.
4. **[Compatibility matrix](docs/compatibility/README.md)** — check Android/patch/kernel/bootloader/method/status.
5. **[Shared temporary-root guide](guides/temporary-root/README.md)** — base workflow for all devices.
6. **[Per-device guide](devices/README.md)** — overrides only where your device differs.
7. **[Method guides](guides/README.md)** — GhostLock / DirtyFrag details + upstream sources. **[Realme supported builds](devices/realme/README.md)** — exact Realme-only builds.
8. **[Resources](resources/README.md)** — curated links, official docs, community sources, stored notes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Compatibility model

Compatibility is **explicit, not implied**. A Realme device is not “supported” just because another Realme device with a similar name is supported.

### Keys to match

A guide must match, at minimum:

- **Realme marketing name** — e.g. Realme GT, Realme C3, Realme Narzo, Realme 12, Realme Pad.
- **Model number / RMX** — e.g. `RMX####`; exact string matters.
- **Codename** — device tree / fastboot / `ro.product.device` name.
- **Region / SKU** — global, India, China, EU, etc.
- **SoC / chipset** — MediaTek, Qualcomm, Unisoc, etc.
- **Android version** — major + minor.
- **Security patch** — `YYYY-MM-DD`.
- **Kernel version + build**.
- **Firmware / OTA build**.
- **Bootloader state** — locked / unlocked / unknown.
- **Current root state** — none / temporary / persistent / unknown.
- **Method** — GhostLock / DirtyFrag / other Realme-only upstream method.
- **Guide type** — `shared` or `per-device`.
- **Status** — see below.
- **Last verified** — date + source.

### Status values

Use exactly these strings in the [compatibility matrix](docs/compatibility/README.md):

| Status | Meaning |
|---|---|
| `verified` | Tested on this exact device + firmware + patch + kernel; rollback verified. |
| `reported` | A reliable upstream source reports it; not independently verified here. |
| `shared` | Uses the shared guide with no per-device changes; see linked shared guide. |
| `per-device` | Uses a per-device override; see linked device README. |
| `partial` | Works with caveats; caveats listed. |
| `untested` | Structure exists; not verified. |
| `unknown` | Compatibility not known. |
| `not-supported` | Known not to work on this exact configuration. |
| `not-temporary` | Roots, but cannot prove revertibility; **not allowed** as compatible here. |

### Same guide vs different guide

- **Same guide:** device README only records identity + compatibility + links back to `guides/temporary-root/README.md`.
- **Different guide:** device README links to shared base **and** documents only device-specific differences: prerequisites, exact artifacts, commands, verification, rollback, known incompatible patches, screenshots-as-text, upstream source.
- Never fork the entire shared guide per device unless the device truly diverges. Prefer “shared + overrides”.

See [shared vs per-device](guides/temporary-root/README.md#shared-vs-per-device) and [compatibility](docs/compatibility/README.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Repository layout

```text
Realass/
├── README.md                         # this landing page
├── docs/
│   ├── README.md                     # docs index
│   ├── compatibility/README.md       # compatibility matrix + rules
│   ├── safety/README.md              # safety / rollback / no untrusted binaries
│   └── terminology/README.md         # Realme + temproot glossary
├── guides/
│   ├── README.md                     # guide index
│   ├── temporary-root/README.md      # shared base workflow for all Realme devices
│   ├── ghostlock/README.md           # GhostLock method page + Realme upstream links
│   ├── dirtyfrag/README.md           # DirtyFrag method page + Realme upstream links
│   └── ota-local-install/README.md   # reusable Realme OTA local-install / upgrade-downgrade guide
├── devices/
│   ├── README.md                     # Realme device index + naming + shared/per-device rules
│   ├── realme/README.md              # Realme-only supported builds + compatibility notes
│   ├── realme-narzo-70-turbo/README.md # specific Realme narzo 70 turbo guide
│   └── _template/README.md           # copyable per-device README
├── assets/
│   ├── apk/Temproot.apk              # user-uploaded temp root app
│   ├── screenshots/                  # renamed app + KernelSU screenshots
│   ├── videos/temproot-app-configuration.mp4 # renamed configuration video
│   └── kernel-configs/               # Android 15 + Android 16 .conf files
├── templates/
│   ├── README.md                     # template index + external README-template sources
│   ├── device/README.md              # copyable device template
│   ├── guide/README.md               # copyable method/shared-guide template
│   └── resource/README.md            # copyable resource/link template
├── resources/
│   └── README.md                     # curated links + stored notes
└── contributing/
    └── README.md                     # how to add devices / guides / resources
```

Every documentation page is a `README.md`. No code is included. Organized non-documentation assets live under `assets/`; no untrusted binaries are included.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Quick start

1. Read **[Safety](docs/safety/README.md)**.
2. Identify your device: marketing name, `RMX####`, codename, region, SoC, Android version, security patch, kernel, firmware, bootloader, current root.
3. Find it in **[Devices](devices/README.md)** or add a new device from **[devices/_template](devices/_template/README.md)**.
4. Check **[Compatibility](docs/compatibility/README.md)**. If status is `unknown`, `untested`, or `not-supported`, do not assume it works.
5. Read the **[shared temporary-root guide](guides/temporary-root/README.md)**.
6. Apply any **per-device overrides** in `devices/<MODEL>/README.md`.
7. Follow the selected **[method guide](guides/README.md)** and its upstream source.
8. **Verify temporary root** using the guide’s verification steps.
9. **Revert** (reboot or documented rollback) and verify root is gone.
10. Record the result in the compatibility matrix with date + source.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Shared guide vs per-device guide

| Situation | What to do |
|---|---|
| Realme device has no differences from shared guide | Add a short `devices/<MODEL>/README.md`; link to shared guide; add compatibility row. |
| Realme device needs different prerequisites | Keep shared guide; add per-device “Prerequisites” override. |
| Realme device needs different artifacts | Keep shared guide; link upstream artifact source in per-device README; do not commit binaries. |
| Realme device needs different commands | Keep shared guide; add per-device “Device-specific steps” override. |
| Realme device needs different verification | Keep shared guide; add per-device “Verify” override. |
| Realme device needs different rollback | Keep shared guide; add per-device “Revert” override. |
| Realme device is incompatible | Add `not-supported` row; do not pretend shared guide works. |
| Realme device is unknown | Add `unknown` / `untested`; ask for exact firmware before proceeding. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Method index

Realme-only focus. Original seed named **Dirtyfrog**, **Temproot**, and **Ghostlock**; current Realme source uses **GhostLock** + **DirtyFrag**. No exploit steps are invented; method pages use authoritative upstream sources and require status + verification + rollback.

| Method | Page | Purpose | Status rule |
|---|---|---|---|
| **GhostLock** | [guides/ghostlock/README.md](guides/ghostlock/README.md) | GhostLock Realme ports, upstream links, compatibility, verification, rollback. | `Unknown` until verified on exact Realme config. |
| **DirtyFrag** | [guides/dirtyfrag/README.md](guides/dirtyfrag/README.md) | DirtyFrag Realme loaders, upstream links, compatibility, verification, rollback. | `Unknown` until verified on exact Realme config. |
| **Shared temporary root** | [guides/temporary-root/README.md](guides/temporary-root/README.md) | Realme-only safe workflow used by all methods. | `shared`. |
| **Realme supported builds** | [devices/realme/README.md](devices/realme/README.md) | Realme-only exact builds + compatibility notes. | `Tested` / `User Reported` / `Experimental` per source; not guarantee. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Devices

See **[Devices](devices/README.md)**.

To add a Realme device:

```text
devices/<MODEL>/README.md
```

Use `<MODEL>` exactly, e.g. `RMX####` or a stable codename. Copy [devices/_template/README.md](devices/_template/README.md). Link back to the shared guide and add a compatibility row. Only create device-specific steps when the shared guide is not sufficient.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Resources

See **[Resources](resources/README.md)**. Store curated links, official docs, upstream repos, release notes, compatibility reports, and short notes as Markdown. Do **not** store secrets, keys, personal data, or untrusted binaries.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Safety, warnings, and disclaimer

Read **[Safety](docs/safety/README.md)** before following any method and re-read after root is achieved. Applies at main README, individual device/guide level, and template level.

> **WARNING / DISCLAIMER.** Use at your own risk. No guarantee; no warranty; no responsibility; no liability; no indemnity; no legal shield; not authorization; not legal/security/medical advice. Only owned/authorized Realme devices. Stop if `unknown`, `untested`, `not-supported`, `not-temporary`, `Unknown`, `Experimental`, mismatch, or suspicious. No untrusted binaries/apps/scripts/modules/OTA/secrets. No one should put a case on me; no contributor/maintainer grants warranty or indemnity; nothing transfers responsibility; **not guarantee no one can make a legal claim; not legal advice; consult qualified legal counsel.**

### Key rules

- Own the device or have explicit authorization.
- Back up data; assume risk of data loss, brick, bootloop, warranty loss, security exposure, factory reset data loss.
- Exact match `uname -r`, Android, security patch, firmware/OTA, `RMX5003`, `RE6066L1`, app version, `.conf`, `release`, `schema_version`.
- Temporary root is not a security boundary; apps/scripts running while rooted can modify anything root can modify.
- Do not commit or link untrusted exploit binaries, firmware, keys, secrets, APKs, modules, `.ko`, OTA.
- Verify checksums/signatures/trust; prefer official/upstream; `assets/apk/Temproot.apk` is user-uploaded; verify trust.
- Prefer reversible, documented steps; always document rollback.
- Reboot or follow rollback to remove temporary root; verify it is gone.
- If anything is `unknown`, stop and verify exact model + firmware + patch + kernel.
- Not medical, legal, or security advice; follow device manufacturer terms, upstream license, local law.

### After root is achieved

- Verify root; verify temporary; verify no persistent changes; check SELinux/appropriate security.
- Stop root-using apps/scripts; no untrusted apps/scripts/modules; minimum root; no secrets; no sensitive apps while rooted unless necessary; no guarantee Play Integrity/banking/payment/OTA.
- No auto updates; no OTA; no unsafe restart/shutdown.
- KernelSU Next + modules: once all modules installed, **do not restart/shutdown**; **always soft reboot**; open KernelSU Next verify.
- If rebooted/shut down: re-run temp root app, recheck Stellar/Shizuku, reload correct `.conf`, verify, open KernelSU Next, **soft reboot**.
- Finish by verifying revert/soft reboot, no persistent changes, appropriate security re-enabled.
- **Every failure:** restart, reconfigure Stellar, re-open temp root app, reload correct `.conf`, retry only after checks; stop blind retry.
- OTA/local-install separate; see [OTA guide](guides/ota-local-install/README.md). Full details: [docs/safety/README.md](docs/safety/README.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Templates

See **[Templates](templates/README.md)**.

This repo uses the structure inspired by **[othneildrew/Best-README-Template](https://github.com/othneildrew/Best-README-Template)**, found via **[GitHub topic: readme-template](https://github.com/topics/readme-template)**. Because this repo is **README-only**, the template is adapted into nested `README.md` files instead of requiring images, `LICENSE`, issue templates, or non-README assets.

Local copyable templates:

- [Device template](templates/device/README.md) / [devices/_template](devices/_template/README.md)
- [Guide template](templates/guide/README.md)
- [Resource template](templates/resource/README.md)

External template sources:

- [othneildrew/Best-README-Template](https://github.com/othneildrew/Best-README-Template)
- [race2infinity/The-Documentation-Compendium](https://github.com/race2infinity/The-Documentation-Compendium)
- [Louis3797/awesome-readme-template](https://github.com/Louis3797/awesome-readme-template)
- [PurpleBooth/a-good-readme-template](https://github.com/PurpleBooth/a-good-readme-template)
- [dguo/make-a-readme](https://github.com/dguo/make-a-readme)
- [GitHub topic: readme-template](https://github.com/topics/readme-template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

See **[Contributing](contributing/README.md)**.

Short version:

1. Copy a template.
2. Fill exact device + firmware + patch + kernel + method + source.
3. Mark status honestly (`unknown` until verified).
4. Link, don’t duplicate; shared + overrides.
5. No untrusted binaries, no secrets, no untrusted links.
6. Include verification + rollback.
7. Keep documentation README-only; keep assets organized under `assets/`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Acknowledgements

- **[othneildrew/Best-README-Template](https://github.com/othneildrew/Best-README-Template)** — README structure inspiration.
- **[race2infinity/The-Documentation-Compendium](https://github.com/race2infinity/The-Documentation-Compendium)** — documentation guidance.
- **[GitHub Topics: readme-template](https://github.com/topics/readme-template)** — template discovery.
- **Realme** — device ecosystem; not affiliated; verify official docs.
- Original seed: `Guide Dedicated to REALME devices - Dirtyfrog, Temproot, Ghostlock`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
