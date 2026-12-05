<a id="readme-top"></a>

# Realme narzo 70 turbo — temporary root guide

**Realme-only. Specific device. Separate README.**

This page rewrites the pasted `Guide root` text into a safe, ordered checklist for **Realme narzo 70 turbo**. It links every file uploaded for this device and tells you exactly which **kernel configuration `.conf`** to load in the temp root app for **Android 15** vs **Android 16**.

> **Do not guess. Do not change temp-root app settings. Do not swap config files.** Match exact device, Android version, firmware, kernel release, app version, and screenshots/video. If anything differs, stop and verify before running.

Back to [Devices](../README.md) · [Realme-only index](../realme/README.md) · [Shared temporary-root guide](../../guides/temporary-root/README.md) · [GhostLock guide](../../guides/ghostlock/README.md) · [Safety](../../docs/safety/README.md) · [Compatibility](../../docs/compatibility/README.md).

---

## Table of contents

- [Scope and exact target](#scope-and-exact-target)
- [OTA / local install / upgrade-downgrade](#ota-local-install-upgrade-downgrade)
- [Files in this repository](#files-in-this-repository)
- [Configuration-file selection](#configuration-file-selection)
- [Guide root](#guide-root)
- [Temp root app configuration files](#temp-root-app-configuration-files)
- [KernelSU Next, modules, and soft reboot](#kernelsu-next-modules-and-soft-reboot)
- [Failure recovery](#failure-recovery)
- [Screenshots](#screenshots)
- [Video](#video)
- [Required apps and sources](#required-apps-and-sources)
- [Provenance](#provenance)
- [Safety and rollback](#safety-and-rollback)

---

## Scope and exact target

### Device

| Field | Value |
|---|---|
| **Device** | Realme narzo 70 turbo |
| **Model / RMX** | `RMX5003` — shown in screenshot EXIF as `Android RMX5003_15.0.0.1000(EX01)`; **verify on your device** |
| **Codename** | `RE6066L1` — shown in both `.conf` files under `devices { RE6066L1 { ... } }`; **verify with your device/firmware** |
| **Realme-only scope** | No non-Realme device guide is included |
| **Guide title** | `Guide root` |
| **Temp root app** | `Temproot.apk` uploaded in this repository |
| **Kernel manager** | KernelSU Next |
| **Privilege broker** | [Stellar](https://github.com/roro2239/Stellar/releases) (fork of Shizuku) |
| **Config format** | `schema_version = 3` kernel `.conf` files |
| **Android 15** | Tested and working |
| **Android 16** | Yet to test |
| **OTA / local install** | Android 15 OTA linked; Android 16 OTA link will be updated |

### Verify before running

Run on the device, or via ADB:

```sh
uname -r
```

And verify Android/firmware/build in **Settings → About phone**. Do not rely only on “Android 15” or “Android 16”; the **exact kernel string must match**.

Screenshot EXIF in the uploaded images records Android 15 firmware `RMX5003_15.0.0.1000(EX01)`. That does **not** prove your device matches the required kernel. The actual selector is `uname -r`.

---

## OTA / local install / upgrade-downgrade

**Now you can upgrade or downgrade Realme Narzo 70 Turbo with this guide.** This OTA/local-install section is **separate from temporary rooting**. Flash OTA first, factory-reset, verify `uname -r`, then follow `Guide root`.

**Full reusable separate markdown:** **[Realme OTA / local install / upgrade-downgrade guide](../../guides/ota-local-install/README.md)**. Reusable for other Realme devices with matching OTA links + kernel checks.

> **Read carefully.** Back up important data before anything. Use this responsibly. Do not proceed if model/firmware/kernel does not match. Do not combine OTA flashing and temp root in one unverified run.

### Android version status

| Android | Status | Temp-root `.conf` | OTA / flash package |
|---|---|---|---|
| **Android 15** | **Tested and working.** | <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf" download="6.1.128-android14-11-o-g9f6b860b6402.conf">6.1.128-android14-11-o-g9f6b860b6402.conf</a> | **Download Android 15 OTA:** [1742_sign_RMX5003_11_C_OTA_1370_all_q86M9g_00011011.zip](https://download.c.realme.com/flash/Rollbackpack/RMX5003/1742_sign_RMX5003_11_C_OTA_1370_all_q86M9g_00011011.zip) |
| **Android 16** | **Yet to test.** | <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf" download="6.1.157-android14-11-o-ge61260c00360.conf">6.1.157-android14-11-o-ge61260c00360.conf</a> | **OTA link will be updated.** No Android 16 OTA link supplied yet; do not invent one. |

- **Android 15 tested and working; Android 16 yet to test.**
- Android 15 kernel `6.1.128-android14-11-o-g9f6b860b6402`; Android 16 kernel `6.1.157-android14-11-o-ge61260c00360`.
- OTA ZIP is not temp-root `.conf`.
- Verify exact `uname -r`; factory reset after flash; then temp root if desired.
- See [full OTA/local-install/downgrade instructions](../../guides/ota-local-install/README.md#instructions-read-carefully).

---

## Files in this repository

All uploaded **file contents are preserved**. Files are organized under `assets/` and renamed for clarity; nothing is deleted. The video is available as **original** `assets/videos/temproot-app-configuration-original.mp4` plus **ffmpeg re-encoded playable** `assets/videos/temproot-app-configuration.mp4`.

### App + media

| File | Link | What it is |
|---|---|---|
| **Temproot.apk** | <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/apk/Temproot.apk" download="Temproot.apk" type="application/vnd.android.package-archive">Download `Temproot.apk`</a> | Temp root app APK. Direct raw download; Android still asks you to confirm install. |
| **Video** | [Watch `temproot-app-configuration.mp4`](../../assets/videos/temproot-app-configuration.mp4) | `Configuration in temproot app` — exact app configuration / taps. |
| **Screenshot 1** | [Open screenshot 1](../../assets/screenshots/01-temproot-app-method-selection.jpg) | **Temp-root app method selection**. |
| **Screenshot 2** | [Open screenshot 2](../../assets/screenshots/02-temproot-app-shizuku-permission-stellar.jpg) | **Permission given to temp-root app to give Shizuku permission in Stellar**. |
| **Screenshot 3** | [Open screenshot 3](../../assets/screenshots/03-kernelsu-softroot-guide.jpg) | `Kernelsu softroot guide` — KernelSU / soft-reboot screenshot. |

### Kernel configuration files

| Android version | File | Link | Required exact kernel `release` |
|---|---|---|---|
| **Android 15** | `6.1.128-android14-11-o-g9f6b860b6402.conf` | <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf" download="6.1.128-android14-11-o-g9f6b860b6402.conf">Download Android 15 `.conf`</a> | `6.1.128-android14-11-o-g9f6b860b6402` |
| **Android 16** | `6.1.157-android14-11-o-ge61260c00360.conf` | <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf" download="6.1.157-android14-11-o-ge61260c00360.conf">Download Android 16 `.conf`</a> | `6.1.157-android14-11-o-ge61260c00360` |

**Config files are direct-download links**, not just viewable text. Individual `.conf` files use `download` + raw URLs. **Android 15-only `.zip`:** <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/android-15-6.1.128-android14-11-o-g9f6b860b6402-conf.zip" download="android-15-6.1.128-android14-11-o-g9f6b860b6402-conf.zip">android-15-6.1.128-android14-11-o-g9f6b860b6402-conf.zip</a>. All kernel configs are also zipped: <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/realme-narzo-70-turbo-kernel-configs.zip" download="realme-narzo-70-turbo-kernel-configs.zip">realme-narzo-70-turbo-kernel-configs.zip</a>. Extract `.conf` before loading; temp root app needs `.conf`, not `.zip`. Local Android 15 zip: `assets/kernel-configs/android-15-6.1.128-android14-11-o-g9f6b860b6402-conf.zip`. Local combined zip: `assets/kernel-configs/realme-narzo-70-turbo-kernel-configs.zip`.

Both configs are `schema_version = 3`, use `ghostlock.syscall = "multicast_waiter"`, `carrier = "compat"`, `multicast_waiter.compat.futex_abi = "time64"`, `buffer_size = 260`, `waiter_off = 168`, `devices.RE6066L1.phys.load = "0x40000000"`, `devices.RE6066L1.phys.offset = "0x40000000"`, and `kernel.dirtyfrag = "unknown"`. They are **not interchangeable**.

Full GitHub links, if needed:

- Android 15 config: <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf" download="6.1.128-android14-11-o-g9f6b860b6402.conf">download</a> · <https://github.com/unowndev/Realass/blob/main/assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf>
- Android 16 config: <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf" download="6.1.157-android14-11-o-ge61260c00360.conf">download</a> · <https://github.com/unowndev/Realass/blob/main/assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf>
- `Temproot.apk`: <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/apk/Temproot.apk" download="Temproot.apk" type="application/vnd.android.package-archive">raw download</a> · <https://github.com/unowndev/Realass/blob/main/assets/apk/Temproot.apk>
- Video: <https://github.com/unowndev/Realass/blob/main/assets/videos/temproot-app-configuration.mp4>
- Screenshot 1: <https://github.com/unowndev/Realass/blob/main/assets/screenshots/01-temproot-app-method-selection.jpg>
- Screenshot 2: <https://github.com/unowndev/Realass/blob/main/assets/screenshots/02-temproot-app-shizuku-permission-stellar.jpg>
- Screenshot 3: <https://github.com/unowndev/Realass/blob/main/assets/screenshots/03-kernelsu-softroot-guide.jpg>

---

## Configuration-file selection

**This is the temp-root app requirement: load the correct kernel configuration file.** Do not just install `Temproot.apk`; after matching screenshots/video, **load the `.conf` in the app**.

1. Check `uname -r`.
2. Pick **exactly one** config:
   - **Android 15** + `uname -r` = `6.1.128-android14-11-o-g9f6b860b6402` → load `6.1.128-android14-11-o-g9f6b860b6402.conf`.
   - **Android 16** + `uname -r` = `6.1.157-android14-11-o-ge61260c00360` → load `6.1.157-android14-11-o-ge61260c00360.conf`.
3. The `release = ...` line inside the `.conf` must match `uname -r`.
4. The `devices.RE6066L1` block must match your codename.
5. Do **not** load both. Do **not** rename. Do **not** edit. Do **not** use Android 15 config on Android 16 or vice versa.
6. If `uname -r`, Android version, firmware, or `RE6066L1` does not match, **do not run**; verify device-specific compatibility first.

### Android 15

- **Android 15 tested and working.**
- Android/firmware example in screenshots: `RMX5003_15.0.0.1000(EX01)`.
- OTA/flash package: [1742_sign_RMX5003_11_C_OTA_1370_all_q86M9g_00011011.zip](https://download.c.realme.com/flash/Rollbackpack/RMX5003/1742_sign_RMX5003_11_C_OTA_1370_all_q86M9g_00011011.zip).
- Kernel: `6.1.128-android14-11-o-g9f6b860b6402`.
- Config: <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf" download="6.1.128-android14-11-o-g9f6b860b6402.conf">6.1.128-android14-11-o-g9f6b860b6402.conf</a>.
- `release = "6.1.128-android14-11-o-g9f6b860b6402"`.

### Android 16

- **Android 16 yet to test.**
- OTA link will be updated; no Android 16 OTA/rollback ZIP link supplied yet.
- Kernel: `6.1.157-android14-11-o-ge61260c00360`.
- Config: <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf" download="6.1.157-android14-11-o-ge61260c00360.conf">6.1.157-android14-11-o-ge61260c00360.conf</a>.
- `release = "6.1.157-android14-11-o-ge61260c00360"`.

---

## Guide root

Follow **in order**. Do not skip. Do not change temp-root app settings.

### 1. Reset the device

- **Reset the device.**
- Prefer a clean known-good state before starting.
- Back up anything important first.
- If flashing OTA first, see [OTA / local install / upgrade-downgrade](#ota-local-install-upgrade-downgrade); **factory reset is mandatory after flash**, then verify `uname -r`.
- **Android 15 tested and working; Android 16 yet to test.**

### 2. Disable Play Protect

- **Turn off Play Protect during this process.**
- It **might ask you to turn on accept or decline every time you install an APK**.
- **Never accept it.**
- **You should always decline it.**

### 3. Turn off auto updates

Turn off auto updates completely for this process:

- **Auto download**
- **Auto update overnight**
- Any Realme/Android auto-update toggle you have

Do not let the device update or replace firmware between matching `uname -r`, choosing `.conf`, running temp root, installing modules, and soft rebooting.

### 4. Turn on developer mode + configure Stellar

- Turn on **Developer mode**.
- Install and configure **[Stellar](https://github.com/roro2239/Stellar/releases)** — **fork of Shizuku**.
- **Stellar must be turned on before opening the temp root app.**
- Grant Stellar all required permissions.
- Re-check Stellar after every restart, failure, or retry.

### 5. Enable required Developer options

In **Developer options**, turn on all of these:

- **USB debugging**
- **Wireless debugging** — **always allow on this network**
- **Disable ADB authorization timeout**
- **Disable permission monitoring**
- **Disable child process restrictions**

### 6. Install Canta + uninstall STDSP core

- Install **Canta**.
- Use **Canta** to **uninstall `STDSP core`**.  
  *(Name preserved from pasted guide; verify exact package/app label before removing. Do not remove unrelated apps.)*
- Do not accept any APK-install prompt. **Decline** if asked.

### 7. Install temp root app

- **One-click direct APK download:** <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/apk/Temproot.apk" download="Temproot.apk" type="application/vnd.android.package-archive"><strong><code>Temproot.apk</code></strong></a>.
- Fallback: <a href="https://github.com/unowndev/Realass/raw/main/assets/apk/Temproot.apk" download="Temproot.apk"><code>Temproot.apk</code> raw download</a> · [GitHub file page](https://github.com/unowndev/Realass/blob/main/assets/apk/Temproot.apk).
- Android installs are **not silent**: Android may ask you to allow this source and confirm `Install`; grant no extra protection/security changes. `Play Protect` is off during this process.
- Do not accept any install prompt that would change protection; **always decline** if asked.
- **Stellar must be turned on before opening temp root app.**

### 8. Configure temp root app exactly + load configuration

- Open `Temproot.apk`.
- **Configure it exactly shown in the image and video.**
- **Don’t change anything.**
- **Load the correct kernel configuration file**:
  - Android 15 → <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf" download="6.1.128-android14-11-o-g9f6b860b6402.conf">6.1.128-android14-11-o-g9f6b860b6402.conf</a>
  - Android 16 → <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf" download="6.1.157-android14-11-o-ge61260c00360.conf">6.1.157-android14-11-o-ge61260c00360.conf</a>
- Confirm `release` matches `uname -r`.
- Confirm `RE6066L1`.
- Follow embedded screenshots/video exactly for app-specific taps. Do not invent button names. If the label differs, match the visible screenshot/video; if still unclear, stop and verify.

See [Temp root app configuration files](#temp-root-app-configuration-files), [screenshots](#screenshots), and [video](#video).

### 9. Install KernelSU Next

- Install **KernelSU Next**.
- Official project: [KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- Official releases: [KernelSU-Next releases](https://github.com/KernelSU-Next/KernelSU-Next/releases)
- Provided release link: [KernelSU_Next_v3.4.2_33355-release.apk](https://github.com/KernelSU-Next/KernelSU-Next/releases/download/v3.4.2/KernelSU_Next_v3.4.2_33355-release.apk)  
  `v3.4.2`, build `33355`, release APK.
- Use the exact app version required by your guide/screenshot; do not assume another version is compatible.

### 10. Close background apps + restart device

- Close **all background apps**.
- **Restart your device.**  
  *(This is the normal restart before launching Stellar.)*
- After restart, verify auto-updates are still off.

### 11. Start Stellar + grant permission

- **Start Stellar.**
- Make sure it has permission.
- Confirm Stellar is running before opening temp root app.

### 12. Open root APK + run

- Open <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/apk/Temproot.apk" download="Temproot.apk" type="application/vnd.android.package-archive"><strong><code>Temproot.apk</code></strong></a>.
- Re-apply exactly shown configuration.
- Re-load the correct `.conf`.
- Run temp root.
- Verify root before installing modules.

### 13. Once root is achieved

- **Once root is achieved**, install required KernelSU Next modules as shown.
- **Once you install all the modules, do not restart or let the device shut down.**
- **Always soft reboot** to retain root.
- Do **not** normal-restart or power off after installing modules.

---

## Temp root app configuration files

Minimum correct order:

1. Match device: **Realme narzo 70 turbo**, `RMX5003` if applicable, `RE6066L1`.
2. Match Android version + firmware.
3. Match `uname -r`.
4. Start Stellar.
5. Open `Temproot.apk`.
6. **Configure exactly shown; don’t change anything.**
7. **Load correct `.conf`**:
   - Android 15: `6.1.128-android14-11-o-g9f6b860b6402.conf`
   - Android 16: `6.1.157-android14-11-o-ge61260c00360.conf`
8. Confirm `schema_version = 3`.
9. Confirm `release`.
10. Confirm `RE6066L1`.
11. Run once.
12. If success, install modules and **soft reboot** only.

### Do not

- Do not load both `.conf` files.
- Do not rename `.conf`.
- Do not edit `.conf`.
- Do not use Android 15 `.conf` on Android 16.
- Do not use Android 16 `.conf` on Android 15.
- Do not use a config from another Realme model.
- Do not proceed if kernel does not exactly match.
- Do not change anything not shown in screenshot/video.

---

## KernelSU Next, modules, and soft reboot

### Install KernelSU Next

- [KernelSU Next project](https://github.com/KernelSU-Next/KernelSU-Next)
- [KernelSU Next latest release](https://github.com/KernelSU-Next/KernelSU-Next/releases/latest)
- [Provided `KernelSU_Next_v3.4.2_33355-release.apk`](https://github.com/KernelSU-Next/KernelSU-Next/releases/download/v3.4.2/KernelSU_Next_v3.4.2_33355-release.apk)

### After root

- Verify temporary root before installing modules.
- Install modules exactly as guide shows.
- **Do not restart or shut down once you install all modules.**
- **Always soft reboot.**
- Open KernelSU Next after soft reboot to verify.

### If already rebooted or shut down

**Even if it gets rebooted or shut down, do not worry.**

1. Re-run temp root app.
2. Open KernelSU Next.
3. **Soft reboot.**

No normal restart/shutdown should be used as a substitute for soft reboot after modules are installed.

---

## Failure recovery

**Note: every failure, you must restart the device and configure Stellar again and open the temp root app and run again.**

On **every failure**:

1. Restart device.
2. Re-enable/verify Developer options:
   - USB debugging
   - Wireless debugging + always allow on this network
   - Disable ADB authorization timeout
   - Disable permission monitoring
   - Disable child process restrictions
3. Keep Play Protect off.
4. Keep auto updates off.
5. **Configure Stellar again.**
6. Confirm Stellar has permission and is running.
7. Open temp root app.
8. Re-apply exact temp-root app configuration.
9. Re-load correct `.conf` for current Android version + exact `uname -r`.
10. Run again.
11. If root succeeds but KernelSU/modules need recovery, use original rule: re-run temp root app, open KernelSU Next, **soft reboot**.

Do not retry repeatedly without restarting and reconfiguring Stellar.

---

## Screenshots

### Screenshot 1 — temp-root app method selection

[Open original](../../assets/screenshots/01-temproot-app-method-selection.jpg)

![Realme narzo 70 turbo temp-root app method selection](../../assets/screenshots/01-temproot-app-method-selection.jpg)

### Screenshot 2 — permission given to temp-root app to give Shizuku permission in Stellar

[Open original](../../assets/screenshots/02-temproot-app-shizuku-permission-stellar.jpg)

![Realme narzo 70 turbo permission given to temp-root app to give Shizuku permission in Stellar](../../assets/screenshots/02-temproot-app-shizuku-permission-stellar.jpg)

### Screenshot 3 — Kernelsu softroot guide

[Open original](../../assets/screenshots/03-kernelsu-softroot-guide.jpg)

![Realme narzo 70 turbo KernelSU soft reboot screenshot](../../assets/screenshots/03-kernelsu-softroot-guide.jpg)

---

## Video

### Configuration in temproot app

**Playable embedded video.** Re-encoded with `ffmpeg` to small H.264/AAC MP4, `yuv420p`, `+faststart`, reduced fps, for GitHub/README playback. If inline playback is unavailable, open raw MP4 or use GitHub video page. Original retained.

[Watch original video `temproot-app-configuration.mp4`](https://github.com/unowndev/Realass/blob/main/assets/videos/temproot-app-configuration.mp4) · [Raw MP4](https://raw.githubusercontent.com/unowndev/Realass/main/assets/videos/temproot-app-configuration.mp4) · [Local repo link](../../assets/videos/temproot-app-configuration.mp4)

<video controls preload="metadata" width="100%">
  <source src="https://raw.githubusercontent.com/unowndev/Realass/main/assets/videos/temproot-app-configuration.mp4" type="video/mp4">
  Your browser does not support embedded video. <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/videos/temproot-app-configuration.mp4">Open or download the raw MP4</a>.
</video>

Fallback: [open raw MP4](https://raw.githubusercontent.com/unowndev/Realass/main/assets/videos/temproot-app-configuration.mp4) or [local MP4](../../assets/videos/temproot-app-configuration.mp4). Original uploaded video retained: [original MP4](../../assets/videos/temproot-app-configuration-original.mp4) · [GitHub page](https://github.com/unowndev/Realass/blob/main/assets/videos/temproot-app-configuration-original.mp4).

---

## Required apps and sources

### Included in this repo

- <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/apk/Temproot.apk" download="Temproot.apk" type="application/vnd.android.package-archive">Temproot.apk</a>
- <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.128-android14-11-o-g9f6b860b6402.conf" download="6.1.128-android14-11-o-g9f6b860b6402.conf">Android 15 `.conf`</a>
- <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/6.1.157-android14-11-o-ge61260c00360.conf" download="6.1.157-android14-11-o-ge61260c00360.conf">Android 16 `.conf`</a>
- <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/android-15-6.1.128-android14-11-o-g9f6b860b6402-conf.zip" download="android-15-6.1.128-android14-11-o-g9f6b860b6402-conf.zip">Download Android 15 config `.zip`</a>
- <a href="https://raw.githubusercontent.com/unowndev/Realass/main/assets/kernel-configs/realme-narzo-70-turbo-kernel-configs.zip" download="realme-narzo-70-turbo-kernel-configs.zip">Download all kernel configs `.zip`</a>
- [Screenshot 1](../../assets/screenshots/01-temproot-app-method-selection.jpg)
- [Screenshot 2](../../assets/screenshots/02-temproot-app-shizuku-permission-stellar.jpg)
- [Screenshot 3](../../assets/screenshots/03-kernelsu-softroot-guide.jpg)
- [Configuration video](../../assets/videos/temproot-app-configuration.mp4)

### OTA / flash packages

- **Android 15 OTA/flash ZIP:** <https://download.c.realme.com/flash/Rollbackpack/RMX5003/1742_sign_RMX5003_11_C_OTA_1370_all_q86M9g_00011011.zip>
- **Android 16 OTA link:** will be updated.
- Android 15 tested and working; Android 16 yet to test.
- Local-install credits **@DevKat_007 {Billu Bhaiya}**; channel <https://t.me/realme_narzo_70_turbo_official>.

### External apps/projects

- **Stellar** — fork of Shizuku; install/configure before temp root. Releases/download: <https://github.com/roro2239/Stellar/releases>.
- **Shizuku upstream** — <https://shizuku.rikka.app/> · <https://github.com/RikkaApps/Shizuku>
- **Canta** — <https://github.com/samolego/Canta> · <https://samolego.github.io/Canta/app/> · <https://f-droid.org/en/packages/io.github.samolego.canta/> · <https://github.com/samolego/Canta/releases/latest/> · <https://play.google.com/store/apps/details?id=io.github.samolego.canta>
- **KernelSU Next** — <https://github.com/KernelSU-Next/KernelSU-Next> · <https://kernelsu-next.github.io/webpage/> · <https://github.com/KernelSU-Next/KernelSU-Next/releases> · <https://github.com/KernelSU-Next/KernelSU-Next/releases/latest>
- **KernelSU Next v3.4.2 (33355) release APK** — <https://github.com/KernelSU-Next/KernelSU-Next/releases/download/v3.4.2/KernelSU_Next_v3.4.2_33355-release.apk>
- **STDSP core** — app/package to uninstall with Canta; no separate source URL supplied.
- **Play Protect** — built-in Android/Google Play protection; turn off during this process; no separate app URL required.

### Local docs

- [Shared temporary-root guide](../../guides/temporary-root/README.md)
- [GhostLock guide](../../guides/ghostlock/README.md)
- [Safety](../../docs/safety/README.md)
- [Compatibility](../../docs/compatibility/README.md)
- [Status definitions](../../docs/compatibility/README.md#status-definitions)

---

## Provenance

Original pasted guide title: `Guide root`.

Original uploaded file **contents are not modified**; original video retained as `assets/videos/temproot-app-configuration-original.mp4`, and an **ffmpeg re-encoded playable copy** is `assets/videos/temproot-app-configuration.mp4`. Files are organized under `assets/` and renamed for clarity. Original GitHub commit history has been rewritten into a fresh single commit for this repository.

Original source labels before rewriting/renaming included:

- `App photo`
- `Configuration in temproot app`
- `Temp root app`
- `Android 15 conf file`
- `Android 16 conf file`
- `Kernelsu softroot guide`

Original pasted steps rewritten clearly; no extra app-specific taps invented. Where exact label is unknown, this guide says **follow screenshot/video** instead of guessing.

---

## Safety and rollback

> **WARNING / DISCLAIMER.** Use at your own risk. No guarantee; no warranty; no responsibility; no liability; no indemnity; no legal shield; not authorization; not legal/security/medical advice. Only owned/authorized Realme Narzo 70 Turbo. No one should put a case on me; no contributor/maintainer grants warranty/indemnity; nothing transfers responsibility; not guarantee no one can make a legal claim; consult qualified legal counsel.

- Only root a Realme narzo 70 turbo you own or are authorized to test.
- Back up data first; assume data loss, brick, bootloop, warranty loss, security exposure, factory reset data loss.
- Keep firmware/OTA and kernel unchanged during process.
- No auto updates.
- Stop if `unknown`, `untested`, `not-supported`, `not-temporary`, `Unknown`, `Experimental`, mismatch, or suspicious.
- Match `RMX5003`, `RE6066L1`, Android, firmware, `uname -r`, `.conf`, `release`, `schema_version`, app version.
- Decline every APK-install prompt; **never accept**.
- **Play Protect** off during this process only.
- Use trusted app sources. No untrusted binaries/apps/scripts/modules/firmware/OTA are added.
- **Stellar** fork of Shizuku; trusted `https://github.com/roro2239/Stellar/releases`; correct permission.
- KernelSU Next trusted source; no unknown modules.
- Do not edit/rename/swap kernel `.conf`.
- Do not use another model's `.conf`.
- Android 15 tested working; Android 16 yet to test; not guarantee.
- Root can increase security risk; do not run untrusted apps/scripts while rooted; minimum root; no secrets; no sensitive apps while rooted unless necessary; no guarantee Play Integrity/banking/payment.
- No permanent changes; no `not-temporary`; no auto update; no OTA while rooted.
- **Once root achieved:** verify root + temporary + no persistent changes + appropriate security; stop root-using apps; no untrusted apps/modules; no restart/shutdown at unsafe points.
- On any failure: restart, reconfigure Stellar, re-open temp root app, re-load correct `.conf`, retry only after checks; no blind retry.
- After modules: **soft reboot only**; do not restart/shut down.
- If already rebooted/shut down: re-run temp root app, recheck Stellar, reload `.conf`, verify, open KernelSU Next, **soft reboot**.
- Verify revert; no persistent package/partition/system change; re-enable appropriate security.
- **OTA/local-install separate:** backup; only trusted matching OTA; Android 15 OTA linked; Android 16 OTA pending; factory reset after flash; verify; no `not-temporary`. See [OTA guide](../../guides/ota-local-install/README.md).
- Follow [Safety](../../docs/safety/README.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>
