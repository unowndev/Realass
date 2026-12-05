<a id="readme-top"></a>

# Shared Temporary-Root Guide

Device-agnostic safe workflow for **temporary rooting Realme devices**. Use this base for every method; add per-device overrides only where needed.

Back to [root README](../../README.md) · [Guides](../README.md) · [Compatibility](../../docs/compatibility/README.md) · [Safety](../../docs/safety/README.md).

---

## Shared vs per-device

### Use shared guide only when

- exact model + firmware + patch + kernel match a `shared` compatibility row;
- method has no Realme-specific differences;
- verification + rollback are identical.

### Use per-device override when

- prerequisites differ;
- upstream artifact source differs;
- commands differ;
- verification differs;
- rollback differs;
- known incompatible patches exist;
- device has `per-device` status.

Keep per-device README short: link to this shared guide; document only differences.

---

## Prerequisites

- [ ] Own/authorized device.
- [ ] Backup complete.
- [ ] Exact model + RMX + codename + region recorded.
- [ ] Exact Android + security patch + kernel + firmware recorded.
- [ ] SoC recorded.
- [ ] Bootloader state recorded.
- [ ] Current root state recorded.
- [ ] Compatibility row checked; status not `unknown`/`untested`/`not-supported`.
- [ ] Method selected: GhostLock / DirtyFrag / other Realme-only upstream.
- [ ] Method page + upstream source read.
- [ ] No untrusted binaries.
- [ ] Rollback understood.
- [ ] Battery sufficient / stable USB if applicable.

---

## Workflow

### 1. Identify device

Record:

```text
Realme model:
RMX / model number:
Codename:
Region / SKU:
SoC:
Android version:
Security patch:
Kernel version + build:
Firmware / OTA build:
Bootloader:
Current root:
```

### 2. Check compatibility

Open [Compatibility](../../docs/compatibility/README.md). If no exact match, status = `unknown`. Do not proceed assuming shared guide works.

### 3. Read safety

Read [Safety](../../docs/safety/README.md). Confirm temporary + rollback + no untrusted binaries.

### 4. Select method

Open method guide:

- [GhostLock](../ghostlock/README.md)
- [DirtyFrag](../dirtyfrag/README.md)

Follow upstream source. Do not paste invented commands. If method page lacks verified steps, mark `unknown` and stop.

### 5. Apply per-device overrides

If `devices/<MODEL>/README.md` exists, apply only its listed differences.

### 6. Verify temporary root

Use method-specific verification. Generic checks:

```sh
su -c id
```

Expected root indicator includes `uid=0`. Some devices/methods use app-based verification instead of shell. Follow upstream.

Do not assume root if verification is ambiguous.

### 7. After root + revert

**Once root is achieved, safety does not end.** Verify root; verify temporary; stop root-using apps/scripts; no untrusted apps/scripts/modules; no secrets; no sensitive apps while rooted unless necessary; no auto updates; no OTA; no permanent changes; no restart/shutdown at unsafe points. KernelSU Next + modules: after all modules installed, do not restart/shut down; **always soft reboot**; if rebooted/shut down, re-run temp root app, recheck Stellar/Shizuku, reload correct `.conf`, verify, open KernelSU Next, soft reboot.

**Revert:** stop root-using apps/scripts; reboot/soft reboot or documented rollback; verify root gone; confirm no persistent package/partition/system change; re-enable appropriate security. **Every failure:** restart; reconfigure Stellar; re-open temp root app; reload correct `.conf`; retry only after checks.

### 8. Record result

Add/update compatibility row with status + date + source + caveats.

---

## Verification checklist

- [ ] Exact config matched.
- [ ] Shared guide + per-device overrides applied.
- [ ] No untrusted artifacts.
- [ ] Temporary root verified.
- [ ] No persistent partition change.
- [ ] Revert performed.
- [ ] Root absence verified after revert.
- [ ] Source recorded.

---

## Safety warnings and disclaimer

Read [Safety](../../docs/safety/README.md). **WARNING / DISCLAIMER:** use at own risk; no guarantee; no warranty; no responsibility; no liability; no indemnity; no legal shield; not authorization; not legal/security/medical advice; only owned/authorized Realme; stop if `unknown`/`not-supported`/`not-temporary`/mismatch; no untrusted binaries/apps/scripts/modules/OTA/secrets; exact match; no edit/swap `.conf`; verify revert; no one should put a case on me; no contributor/maintainer warranty/indemnity; nothing transfers responsibility; not guarantee no legal claim; consult qualified legal counsel.

---

## Revert checklist

- [ ] Stop root-using apps/scripts.
- [ ] Follow method-specific rollback.
- [ ] Reboot or restore documented artifact.
- [ ] Verify `su` unavailable or root check fails.
- [ ] Verify no persistent root package.
- [ ] Verify no partition/system modification.
- [ ] Update compatibility notes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
