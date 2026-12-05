<a id="readme-top"></a>

# Safety, warnings, and disclaimer

Read this before any temporary-root or OTA guide. Re-read after root is achieved. Apply at repository level, device level, and template level.

Back to [root README](../../README.md) · [Compatibility](../compatibility/README.md) · [Shared temporary-root guide](../../guides/temporary-root/README.md).

---

## General disclaimer / legal notice

> **WARNING / DISCLAIMER.** Use at your own risk. No guarantee. No warranty. No responsibility. Not authorization. Not legal advice. Not security advice. Not medical advice. Follow local law and manufacturer/upstream terms.

- **AS IS.** This repository and all generated templates, guides, links, assets, configs, OTA links, apps, scripts, and notes are provided **“AS IS” and “AS AVAILABLE”**, without warranties of any kind, express or implied, including merchantability, fitness for a particular purpose, title, non-infringement, accuracy, completeness, security, or availability.
- **No guarantee.** Nothing guarantees temporary root, root persistence, rollback, OTA success, no brick, no bootloop, no data loss, no warranty loss, no security exposure, no breakage, no Play Integrity result, no module compatibility, or no future liability. `Tested`, `User Reported`, `Experimental`, `Android 15 tested and working`, and `Android 16 yet to test` are evidence labels, not guarantees.
- **Your risk.** You assume all risk. You are responsible for your device, data, backups, choices, commands, apps, modules, OTA packages, root apps, KernelSU/Shizuku/Stellar settings, firmware, updates, recovery, and legal compliance.
- **No responsibility / no liability.** No repository owner, contributor, maintainer, editor, author, upstream linker, app contributor, device manufacturer, service provider, or other person is asserted liable or responsible for any claim, damage, loss, injury, data loss, security incident, warranty loss, legal issue, or other consequence arising from this repository or your actions. No indemnity or legal shield is granted. No one should rely on any disclaimer as a substitute for compliance, caution, insurance, or qualified legal advice.
- **No one should put a case on me.** No one is granted any claim against you from this repository; no contributor/maintainer offers warranty or indemnity. **However, no Markdown disclaimer can guarantee no one can make a legal claim or hold you liable; this is not legal advice. Consult qualified legal counsel before relying on any disclaimer.**
- **No authorization.** This repository does not grant permission to modify devices, access data, bypass security, flash firmware, root, unlock, debloat, install, or distribute anything. Only act on devices you own or are explicitly authorized to test.
- **No illegal/unethical use.** Do not use this repository for unauthorized access, data theft, privacy violation, sabotage, fraud, malware, surveillance, harassment, bypassing security on devices you do not control, or violating law, licenses, contracts, or manufacturer/upstream terms.
- **Not affiliated.** Not affiliated with Realme, Google, Android, KernelSU, KernelSU Next, Shizuku, Stellar, Canta, Magisk, OTA providers, or upstream projects. All trademarks belong to owners. Verify official sources.
- **Not a security boundary.** Root can read/write anything root can read/write. Temporary root is not a sandbox, anti-malware, privacy guarantee, or security control. Use only trusted apps/scripts/modules. No untrusted binaries.
- **Not legal/security/medical advice.** Consult qualified professionals. Follow device manufacturer terms, upstream licenses, local laws, and applicable regulations.
- **No hidden risk.** Stop if anything is `unknown`, `untested`, `not-supported`, `not-temporary`, `Unknown`, `Experimental`, mismatched, suspicious, or not exactly documented. `Unknown`/`not-supported` are not permission to proceed.

---

## Core safety precautions

1. **Authorization.** Only root/flash/debloat a device you own or are explicitly authorized to test. No shared/rented/borrowed/work/production device without permission.
2. **Stop if mismatch.** Match exact Realme model + RMX + codename + region + SoC + Android version + security patch + firmware/OTA build + `uname -r` + kernel + page size + app version + `.conf` `release`. `RE6066L1`, `RMX5003`, Android version, firmware, kernel, patch, app version, `.conf`, `schema_version`, `release`, `RE6066L1`, `CVE`, loader, manager, KernelSU, Stellar, Shizuku must match. Unknown = stop.
3. **Backup first.** Back up important data, apps, accounts, keys, photos, files, `/data`, persistent settings. Assume data loss. Factory reset removes data; local OTA still requires backup.
4. **No untrusted sources.** No untrusted APKs, apps, scripts, shell commands, kernels, modules, `.ko`, `boot.img`, `vbmeta`, `magisk` modules, firmware, OTA ZIPs, `.conf`, `Temproot.apk`, KernelSU Next, Stellar, Shizuku, Canta. Prefer official/upstream. Verify checksums/signatures/trust. Do not download unknown. `assets/apk/Temproot.apk` is user-uploaded; verify trust separately.
5. **No secrets.** Never share/publish keys, tokens, passwords, recovery keys, device IDs, IMEI, serial, personal data. Do not commit secrets.
6. **Minimum change.** No auto updates, no OTA during process, no firmware changes, no partition/system/vendor/boot changes, no permanent root, no bootloader unlocking, no `not-temporary`, no heavy lots, no unsupported downgrade. `Play Protect` off during this process only.
7. **Clean state.** Reset/factory reset where guide says; after OTA flash factory reset is mandatory; verify after reset; no old cached files.
8. **Stable environment.** Clean known-good state; battery; stable USB/Wireless debugging; no interruptions; no concurrent updates; no shutdown/restart at unsafe points. Follow `Play Protect`, `Stellar`, `Shizuku`, `KernelSU Next` warnings.
9. **Follow exactly.** Do not change temp-root app settings. Do not change `.conf`. Do not swap Android 15/16. Do not rename `.conf`. `Don't change anything`. If not shown, stop. No invented commands.
10. **OTA separate.** OTA/local install/upgrade/downgrade is separate from temp root. Factory reset after flash; verify; then temp root only after exact match. Android 15 OTA tested working; Android 16 OTA pending/yet to test. `Not flash in heavy lots`. `Use as backup plan`. `Factory reset mandatory`. `Responsible`.
11. **Revert.** Stop root-using apps/scripts. Follow rollback. Reboot or soft reboot as guide says. Verify root gone. Verify no persistent changes. Restore backup if needed. If root can't be removed, restore factory reset/recovery/official firmware only with trusted backups.
12. **Recovery plan.** Know recovery/fastboot/official firmware source before risky actions. But this repo does not provide untrusted recovery binaries. `No guarantee`.
13. **Report honestly.** `Unknown` until verified. `Tested`, `User Reported`, `Experimental`, `Android 15 tested working`, `Android 16 yet to test`, `OTA link pending` not guarantee.

---

## After root is achieved / post-root safety precautions

Once root is achieved, **safety does not end**.

### Immediate post-root checks

- [ ] **Verify root** safely: `su -c id`, `whoami`, app `uid=0`, or method-specific verification. Do not assume root if ambiguous.
- [ ] **Confirm temporary**, not permanent: no persistent package/partition/system change unless guide explicitly proves otherwise.
- [ ] **Check `uname -r`, Android, firmware, `RE6066L1`, `RMX5003`, `.conf`, `release`, `schema_version`.**
- [ ] **Check SELinux** remains appropriate/enforcing unless guide explicitly says otherwise; do not permanently disable security.
- [ ] **Stop root-using apps/scripts** not actively needed.
- [ ] **Close background apps** before restarting/soft rebooting.
- [ ] **No untrusted apps/scripts/modules** while rooted.
- [ ] **No secrets** while rooted.
- [ ] **No sensitive apps** while rooted unless necessary; understand root can access data. Prefer `KernelSU Next` app profiles / minimal root where available, but don't assume it blocks everything.
- [ ] **No banking/security/payment** unless you accept risk; no guarantee Play Integrity, SafetyNet, hardware attestation, banking, payment, enterprise, OTA, or app-store behavior.
- [ ] **No auto updates**; no OTA/update while rooted; no `Play Protect` changes during process.
- [ ] **No persistent modifications** unless explicitly documented + revertible. No `not-temporary`.
- [ ] **Back up before modules** and recovery.

### KernelSU Next + modules

- Install **KernelSU Next** only from trusted source; user-provided `v3.4.2 (33355)` link is not a guarantee for this device; verify.
- Install only necessary, trusted modules. No unknown `.ko`, scripts, `magisk` modules, `SuSFS`, `Zygisk`, `Tracepoint`, `Hybrid Mount`, etc. unless exactly documented + safe. No `not-temporary`.
- **Once you install all modules, do not restart or let device shut down.**
- **Always soft reboot** to retain temporary root.
- **Do not normal restart/shutdown/OTA after modules** as substitute for soft reboot.
- Open KernelSU Next after soft reboot to verify.
- If apps misbehave, remove untrusted module, stop root app, soft reboot/recover, restore backup.

### If rebooted or shut down anyway

**Even if it gets rebooted or shut down, do not worry.** Temporary root is lost; no panic. Verify safe state. Re-run:

1. Re-run temp root app after restart.
2. Re-check Stellar/Shizuku permission.
3. Re-load correct `.conf`.
4. Re-apply exactly; no changes.
5. Verify root.
6. Open KernelSU Next.
7. **Soft reboot.**
8. Verify root + no persistent unsafe changes.

### After you finish

- Stop root-using apps/scripts.
- Verify revert/soft reboot/reboot state.
- Verify no persistent package/partition/system change.
- Re-enable appropriate security; do not leave security disabled.
- Re-check `Play Protect`, auto updates policy, backups.
- Keep backup.
- Do not flash OTA/update immediately after root; return to clean state first if unsure.

---

## Every-failure recovery

**Every failure must restart and reconfigure before retry.** Stop; no repeated blind retry.

On every failure:

1. Stop root-using apps/scripts.
2. Do not accept APK/install prompts; always decline if asked. `Play Protect` off during process.
3. Restart device; no power loss.
4. Keep backup; no auto updates; no OTA.
5. Re-enable/verify Developer options:
   - USB debugging
   - Wireless debugging + always allow on this network
   - Disable ADB authorization timeout
   - Disable permission monitoring
   - Disable child process restrictions
6. Re-check `Play Protect`.
7. Re-check `uname -r`, Android, firmware, `RE6066L1`, `RMX5003`, app version.
8. **Configure Stellar again.**
9. Confirm Stellar has permission and is running.
10. Open temp root app.
11. Re-apply exactly shown; no changes.
12. Re-load correct `.conf`; no rename/edit/swap.
13. Verify `schema_version`, `release`, `RE6066L1`.
14. Run again.
15. If root succeeds but KernelSU/modules recovery needed: re-run temp root app, open KernelSU Next, **soft reboot**.
16. If unrecoverable, restore backup, factory reset, trusted official recovery/firmware; consult appropriate support/legal professionals. No untrusted binaries.

---

## What "temporary" must prove

A method/page must state:

1. **What changes** while rooted.
2. **What does not change** persistently.
3. **How root is granted.**
4. **How to verify root.**
5. **How to revert.**
6. **How to verify revert.**
7. **Known incompatible** Android/patch/kernel/firmware/Realme model/config.
8. **Source** for all claims.
9. **Safety/warnings/disclaimer** at repo + device + template level.

If rollback cannot be proven, mark `not-temporary`; not compatible here.

---

## OTA / local-install warnings

- Separate guide: `guides/ota-local-install/README.md`.
- `Now you can upgrade or downgrade Narzo 70 Turbo with this guide`, but use responsibly.
- Only trusted, model/firmware-specific OTA package. No invented Android 16 OTA. `Android 16 OTA link will be updated`. `Android 15 tested working; Android 16 yet to test`.
- `Read carefully`. `Internal Storage/Download`. `System Update` → 3 dots → `Local Install`. `Developer options`. `Version No`. `Choose file`. `Start process`. `Phone will restart`.
- `Take backup`. `Can downgrade/upgrade`. `Don't flash in heavy lots`. `Use as backup plan`. **Factory reset mandatory after flash.** `Battery` / 2-3 days / calibration. `Final notice`. `Credits @DevKat_007 {Billu Bhaiya}`. `t.me/realme_narzo_70_turbo_official`. No guarantee; no liability.
- OTA can brick/bootloop/data loss/warranty loss; official trusted source; no illegal downgrade.

---

## No exploit distribution

This repository uses **README-only documentation** plus organized assets under `assets/`. Do not add untrusted exploit binaries, firmware images, compiled payloads, APKs, kernels, `boot.img`, keys, secrets, or `.ko`. Link authoritative upstream. Record checksums where available. `assets/apk/Temproot.apk` is user-uploaded; verify trust. No untrusted binaries added. No exploit steps invented.

---

## Reusable disclaimer block

```md
> **WARNING / DISCLAIMER:** Use at your own risk. No guarantee; no warranty; no responsibility; no liability; no indemnity; no legal shield; not authorization; not legal/security/medical advice. Only owned/authorized Realme devices. Back up; stop if `unknown`/`not-supported`/`not-temporary`/mismatch; no untrusted binaries/apps/scripts/modules/OTA; exact model/firmware/kernel match; verify `uname -r`; load correct `.conf`; no edit/swap; Play Protect off only during process; factory reset after OTA; verify after root; temporary root only; no sensitive apps while rooted; minimum root; no secrets. After root: no auto updates; no unsafe restart; after modules always **soft reboot**; if rebooted/shut down re-run temp root app, open KernelSU Next, soft reboot; verify revert. Every failure restart, reconfigure Stellar, retry only after checks. No one should rely on any disclaimer; no contributor/maintainer grants warranty/indemnity; no one is named liable; not guarantee no case; consult qualified legal counsel. No one should put a case on me; nothing transfers responsibility. **Not legal advice.**
```

---

## Rollback template

```md
## Revert (temporary root removal)

- [ ] Stop any root-using apps/scripts.
- [ ] Remove temporary root artifact if required by upstream.
- [ ] Reboot device OR soft reboot OR documented rollback.
- [ ] Verify root is gone.
- [ ] Verify no persistent package/partition change.
- [ ] Restore backup if needed.
- [ ] Re-enable appropriate security.
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>
