# Realme `<MODEL>`

README-only per-device template. Copy to `devices/<MODEL>/README.md`.

- Base guide: [Shared temporary-root guide](../../guides/temporary-root/README.md)
- Compatibility: [docs/compatibility/README.md](../../docs/compatibility/README.md)
- Safety: [docs/safety/README.md](../../docs/safety/README.md)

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

- Guide type: `shared / per-device`
- Method: `GhostLock / DirtyFrag / other Realme-only`
- Status: `unknown`
- Base guide: [shared](../../guides/temporary-root/README.md)
- Overrides: `none / list below`

---

## Overrides

### Prerequisites

`TODO`

### Device-specific artifacts

`TODO: link upstream; no untrusted binaries.`

### Device-specific steps

`TODO: only differences; source required.`

### Verify

`TODO`

### Revert

`TODO`

### Known incompatible

`TODO`

---

## Safety, warnings, and disclaimer

> **WARNING / DISCLAIMER.** Use at own risk; no guarantee; no warranty; no responsibility; no liability; no indemnity; no legal shield; not authorization; not legal/security/medical advice. Only owned/authorized Realme. No one should put a case on me; no contributor/maintainer grants warranty/indemnity; nothing transfers responsibility; not guarantee no legal claim; consult qualified legal counsel.

- Own/authorized; backup; no untrusted binaries/apps/scripts/modules/firmware/OTA/secrets; stop `unknown`/`not-supported`/`not-temporary`/mismatch; exact model/firmware/kernel match; no permanent changes; verify revert.
- **After root:** no untrusted apps/modules; minimum root; no secrets; no sensitive apps unless necessary; no auto update; no restart/shutdown at unsafe points; KernelSU Next after modules soft reboot; rebooted/shut down re-run + reconfigure + reload `.conf` + soft reboot.
- **Every failure:** restart; reconfigure Stellar; reopen temp root app; reload `.conf`; retry after checks.
- Read [Safety](../../docs/safety/README.md).
