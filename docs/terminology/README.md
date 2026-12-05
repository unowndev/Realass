# Terminology

README-only glossary. Back to [root README](../../README.md).

---

## Realme device identity

| Term | Meaning |
|---|---|
| **Realme** | Device brand. “Realme” ≠ one device; compatibility must match exact model. |
| **Marketing name** | e.g. Realme GT, Realme C3, Realme Narzo, Realme 12, Realme Pad. |
| **Model number** | Manufacturer model string; on Realme often `RMX####`. |
| **RMX** | Common Realme model prefix; exact number matters. |
| **Codename** | Internal device name used by firmware/fastboot/kernel; e.g. `ro.product.device`. |
| **Region / SKU** | Market/region variant; global/India/China/EU etc. can differ. |
| **SoC / chipset** | Qualcomm, MediaTek, Unisoc, etc.; kernel + method compatibility often depends on it. |
| **Firmware / OTA build** | Exact software build; patch level can differ within same Android version. |
| **Android version** | Major/minor Android release. |
| **Security patch** | `YYYY-MM-DD`; critical for temporary-root compatibility. |
| **Kernel version + build** | Exact kernel; method compatibility often depends on it. |
| **Bootloader** | Locked/unlocked/unknown; not all temporary-root methods require unlocked bootloader. |
| **AVB / verified boot** | Android Verified Boot state; temporary methods must not require disabling it permanently. |
| **Encryption / FBE** | File-based encryption; data safety + method compatibility. |

---

## Temporary root terms

| Term | Meaning |
|---|---|
| **Root** | Administrative privileges (`uid=0`). |
| **Temporary root / temproot** | Root without permanent modification; revertible, often reboot-clears. |
| **Persistent root** | Root survives reboot; **not** this repo’s target. |
| **Temporary routing** | Network routing mode, not rooting. This repo currently uses “temporary routeing” to mean temproot. |
| **su** | Superuser binary; check `su -c id`. |
| **Magisk** | Common root solution; not assumed. A method may not use Magisk. |
| **KernelSU** | Kernel-level root; not assumed. |
| **APatch** | Kernel patch root; not assumed. |
| **Magisk module** | Persistent/systemless add-on; not temporary unless method proves revertibility. |
| **Systemless** | Avoids modifying `/system`; still must prove revertibility. |
| **Bootloader unlock** | Separate action; not assumed by temporary root. |
| **Bootloop** | Repeated boot failure; why exact match + backup + rollback matter. |
| **Brick** | Device unable to boot/recover; risk of any low-level modification. |

---

## Methods named by this repo

Current Realme-only source uses **GhostLock** + **DirtyFrag**. Original seed named Dirtyfrog / Temproot / Ghostlock; those are historical names, not current Realme supported-build entries.

| Name | Meaning in this repo |
|---|---|
| **GhostLock** | GhostLock Realme ports. See [GhostLock guide](../../guides/ghostlock/README.md) + [Realme supported builds](../../devices/realme/README.md). No exploit steps invented. |
| **DirtyFrag** | DirtyFrag Realme loaders. See [DirtyFrag guide](../../guides/dirtyfrag/README.md) + [Realme supported builds](../../devices/realme/README.md). No exploit steps invented. |
| **Temproot** | Generic temporary-root wording; not a separate current Realme method in the attached Realme-only source. |
| **Dirtyfrog** | Historical seed name; current Realme source uses **DirtyFrag**. |
| **Ghostlock** | Historical casing/name; current source uses **GhostLock**. |

---

## Guide structure terms

| Term | Meaning |
|---|---|
| **Shared guide** | Base guide works for multiple devices; `guides/temporary-root/README.md`. |
| **Per-device guide** | Device-specific README in `devices/<MODEL>/README.md`; links to shared base + overrides. |
| **Override** | Device-specific difference only; don’t duplicate whole shared guide. |
| **Compatibility row** | Matrix entry in `docs/compatibility/README.md`. |
| **Source** | Authoritative upstream link; required for claims. |
| **Last verified** | Date + exact config tested. |
