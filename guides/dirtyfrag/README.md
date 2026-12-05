<a id="readme-top"></a>

# DirtyFrag

Realme-only method page for **DirtyFrag**. Back to [root README](../../README.md) · [Guides](../README.md) · [Shared temporary-root guide](../temporary-root/README.md) · [Realme supported builds](../../devices/realme/README.md).

---

## Status

- **Scope:** Realme-only.
- **Guide type:** shared base + per-device overrides.
- **Compatibility:** `Unknown` until exact Realme model + firmware + patch + kernel is verified.
- **Temporary?** Must be proven; do not list as compatible unless rollback is verified.
- **No exploit steps invented here.**

---

## Realme entry using DirtyFrag

See [Realme supported builds](../../devices/realme/README.md#supported-builds).

### Realme Note 50

- `RMX3834export` / `RE5C9F`.
- Android 15.
- Fingerprint `realme/RMX3834/RE5C9F:15/AP3A.240905.015.A2/T.R4T2.1784276895:user/release-keys`.
- Security patch `2026-07-01`.
- Kernel `5.15.189-android13-8-g746e08b68bca-ab1`.
- KernelSU LKM `v3.3.1 (32680-5)`.
- SELinux Enforcing.
- Seccomp Filter.
- Loader: **DirtyFrag** (`CVE-2026-43284`).
- **User Reported**.
- Loader app version unknown.
- Source: [Realme Note 50 report](https://www.reddit.com/r/Magisk/comments/1xu5qqg/success_i_have_my_realme_note_50_rmx3834export/).

---

## Realme narzo 70 turbo note

The complete **Realme narzo 70 turbo** guide uses `Temproot.apk` + GhostLock `.conf` loading; it does not claim DirtyFrag for that device. See [Realme narzo 70 turbo](../../devices/realme-narzo-70-turbo/README.md).

---

## Upstream source

No authoritative DirtyFrag app repository/release URL is supplied in this repository. Use a trusted source; verify license, checksums/signatures, last-checked date, and compatibility. Not invented.

---

## Compatibility

See [Compatibility matrix](../../docs/compatibility/README.md). Add rows with `Method = DirtyFrag`. Match exact Realme model + RMX + codename + region + SoC + Android + patch + kernel + firmware + bootloader + current root.

---

## Steps

No additional independent DirtyFrag steps are claimed. Follow upstream + per-device guide. Keep shared workflow in [Shared temporary-root guide](../temporary-root/README.md). **Do not invent commands.**

---

## Verify temporary root

Use DirtyFrag-specific verification from upstream. Generic check where supported:

```sh
su -c id
```

Expected root indicator includes `uid=0`. Follow upstream if shell verification differs.

---

## Safety and disclaimer

Read [Safety](../../docs/safety/README.md). Warning/disclaimer: own/authorized Realme only; use at own risk; no guarantee; no warranty; no responsibility/liability/indemnity; not legal advice; stop `unknown`/`not-supported`/`not-temporary`/mismatch; no untrusted binaries/apps/scripts/modules; no secrets; exact model/firmware/kernel match; verify revert; no one should put a case on me; nothing transfers responsibility; not guarantee no legal claim.

## Revert

Use DirtyFrag-specific rollback from upstream. Generic: stop root-using apps/scripts; reboot or documented rollback; verify root is gone; verify no persistent partition change.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
