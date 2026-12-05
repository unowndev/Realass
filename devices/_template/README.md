<a id="readme-top"></a>

# Realme `<MODEL>`

> Copy this file to `devices/<MODEL>/README.md`. Fill exact values. Do not mark `verified` until tested. README-only.

Back to [Devices](../README.md) · [Shared temporary-root guide](../../guides/temporary-root/README.md) · [Compatibility](../../docs/compatibility/README.md) · [Safety](../../docs/safety/README.md).

---

## Identity

| Field | Value |
|---|---|
| Realme marketing name | `<name>` |
| Model number / RMX | `<RMX####>` |
| Codename | `<codename>` |
| Region / SKU | `<region>` |
| SoC / chipset | `<SoC>` |
| Android version | `<x.y>` |
| Security patch | `<YYYY-MM-DD>` |
| Kernel version + build | `<kernel>` |
| Firmware / OTA build | `<build>` |
| Bootloader | `locked / unlocked / unknown` |
| Current root | `none / temporary / persistent / unknown` |
| Last verified | `YYYY-MM-DD` |
| Source | `[link](...)` |

---

## Compatibility

- **Guide type:** `shared` / `per-device`
- **Method:** `GhostLock` / `DirtyFrag` / `other Realme-only`
- **Status:** `unknown` (until verified)
- **Base guide:** [Shared temporary-root guide](../../guides/temporary-root/README.md)
- **Method guide:** [GhostLock](../../guides/ghostlock/README.md) / [DirtyFrag](../../guides/dirtyfrag/README.md)
- **Compatibility row:** [matrix](../../docs/compatibility/README.md)

---

## Shared guide use

If no overrides, state:

```md
No device-specific overrides. Use shared guide with exact identity above.
```

---

## Overrides (only if `per-device`)

### Prerequisites

`TODO`

### Device-specific artifacts

`TODO: link upstream; do not commit binaries.`

### Device-specific steps

`TODO: only differences from shared guide; source required.`

### Verify

`TODO`

### Revert

`TODO`

### Known incompatible

`TODO`

---

## Safety, warnings, and disclaimer

> **WARNING / DISCLAIMER.** Use at your own risk. No guarantee; no warranty; no responsibility; no liability; no indemnity; no legal shield; not authorization; not legal/security/medical advice. Only owned/authorized Realme device. No one should put a case on me; no contributor/maintainer grants warranty/indemnity; nothing transfers responsibility; not guarantee no legal claim; consult qualified legal counsel.

- Own/authorized device only.
- Backup; assume data loss, brick, bootloop, warranty loss, security exposure.
- Stop if `unknown`, `not-supported`, `not-temporary`, mismatch, suspicious.
- No untrusted binaries/apps/scripts/modules/firmware/OTA/secrets.
- Exact model + RMX + codename + region + Android + patch + kernel + firmware + `.conf` match.
- Temporary only; no permanent changes unless proven revertible.
- No auto updates; no OTA while rooted; no sensitive apps while rooted unless necessary.
- Verify root + no persistent changes + appropriate security + revert.
- **After root:** no untrusted apps/modules; minimum root; no secrets; no restart/shutdown at unsafe points; KernelSU Next after modules **soft reboot only**; if rebooted/shut down re-run temp root app, recheck Stellar, reload `.conf`, verify, open KernelSU Next, soft reboot.
- **Every failure:** restart; reconfigure Stellar; re-open temp root app; reload correct `.conf`; retry only after checks.
- **OTA separate:** backup; trusted matching OTA; factory reset after flash; verify `uname -r`.
- Follow [Safety](../../docs/safety/README.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>
