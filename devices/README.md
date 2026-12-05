<a id="readme-top"></a>

# Realme Devices

README-only per-device index for **Realme-only** models. Back to [root README](../README.md) · [Compatibility](../docs/compatibility/README.md) · [Shared temporary-root guide](../guides/temporary-root/README.md) · [Realme supported builds](realme/README.md).

---

## Folder layout

```text
devices/
├── README.md                         # this Realme device index
├── _template/README.md               # copyable per-device template
├── realme/README.md                  # Realme-only supported builds + compatibility notes
└── realme-narzo-70-turbo/README.md   # specific Realme narzo 70 turbo guide
```

Organized non-documentation assets live at repository `assets/`, not inside each device page:

```text
assets/
├── apk/
├── kernel-configs/
├── screenshots/
└── videos/
```

---

## Naming

Create a device page as:

```text
devices/<MODEL>/README.md
```

- Use exact Realme model + RMX + codename when known.
- Prefer `RMX####` or stable codename for `<MODEL>`.
- Specific device slugs are allowed when clearer, e.g. `devices/realme-narzo-70-turbo/README.md`.
- Keep one `README.md` per device.
- Do not create fake/unverified device entries.
- Realme-only; no non-Realme device pages.

Examples:

```text
devices/RMX####/README.md
devices/RE6066L1/README.md
devices/realme-narzo-70-turbo/README.md
```

---

## Realme-only index

- **Realme supported builds:** [devices/realme/README.md](realme/README.md)
- **Specific device:** **[Realme narzo 70 turbo](realme-narzo-70-turbo/README.md)**

### Realme narzo 70 turbo

- Device: Realme narzo 70 turbo.
- Codename in configs: `RE6066L1`; verify.
- Model/RMX shown in screenshot EXIF: `RMX5003`; verify.
- Complete guide: [devices/realme-narzo-70-turbo/README.md](realme-narzo-70-turbo/README.md).
- `Guide root`, ordered.
- **Play Protect off** during process.
- **Stellar** fork of Shizuku: [roro2239/Stellar releases](https://github.com/roro2239/Stellar/releases).
- **Canta** uninstall `STDSP core`.
- `assets/apk/Temproot.apk`.
- `assets/screenshots/` + `assets/videos/`.
- Android 15 `.conf` + Android 16 `.conf`.
- **Load correct kernel `.conf` in temp root app.**
- **Android 15 tested and working; Android 16 yet to test.**
- **Android 15 OTA/flash ZIP:** [1742_sign_RMX5003_11_C_OTA_1370_all_q86M9g_00011011.zip](https://download.c.realme.com/flash/Rollbackpack/RMX5003/1742_sign_RMX5003_11_C_OTA_1370_all_q86M9g_00011011.zip); **Android 16 OTA link will be updated.**
- **Separate reusable OTA guide:** [guides/ota-local-install/README.md](../guides/ota-local-install/README.md); factory reset after flash; verify `uname -r`.
- KernelSU Next + soft reboot.

---

## Copyable template

Copy [devices/_template/README.md](_template/README.md) or [templates/device/README.md](../templates/device/README.md).

No devices are marked repository `verified` yet. Realme-only source rows (`Tested`, `User Reported`, `Experimental`, `Unknown`) are in [Realme supported builds](realme/README.md); source status is not repository `verified`.

---

## Shared vs per-device

### Shared-only device

```md
# Realme <MODEL>

- Guide type: shared
- Status: shared
- Base guide: [Shared temporary-root guide](../../guides/temporary-root/README.md)
- Compatibility: [matrix row](../../docs/compatibility/README.md)
```

### Per-device guide

Keep shared base link; document only differences:

```md
# Realme <MODEL>

- Guide type: per-device
- Status: per-device
- Base guide: [Shared temporary-root guide](../../guides/temporary-root/README.md)

## Overrides
- Prerequisites: ...
- Artifacts: ...
- Device-specific steps: ...
- Verify: ...
- Revert: ...
```

---

## Required fields

- model + RMX + codename + region
- SoC
- Android + security patch + kernel + firmware
- bootloader + current root
- method: GhostLock / DirtyFrag / other Realme-only
- guide type: `shared` / `per-device`
- base guide link
- overrides (or “none”)
- status
- last verified + source
- safety warnings + disclaimer + post-root precautions + rollback

---

## Compatibility

Add a row in [docs/compatibility/README.md](../docs/compatibility/README.md). Status values are defined there.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
