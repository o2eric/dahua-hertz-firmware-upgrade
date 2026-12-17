# Dahua IPC-HX1XXX-Hertz — firmware upgrade step by step (via NVR web UI)

Polish version: [README.pl.md](README.pl.md) · [Polish gist](https://gist.github.com/o2eric/456938f155a37e7d32a4d979e23fe2e3)

Tested **2026-12-17** on:

- NVR: `DHI-NVR4108-8P-4KS2-L`
- 4 × camera: `IPC-HFW1431S-0280B-S4` (Lite series, 4 MP)
- Platform: `DH_IPC-HX1XXX-Hertz`, MultiLang PN, firmware folder: `LITE265-S4`
- Starting version: `2.820.0000000.2.R` (2021-07-06)
- Target version: `2.820.0000000.65.R` (2025-01-21)

This guide **does not host firmware files** — it only provides links to sources
and checksums for verification. Firmware is Dahua's material; download it from the links below.

> UI labels were observed in the Polish NVR web UI; English equivalents are given in
> parentheses/translations. Exact wording may vary between firmware versions.

## Key finding: do not jump straight to the latest version

On this setup the **direct jump `.2.R → .65.R` did not work**: the NVR reported
"Update succeeded", the camera rebooted and came back on the old `.2.R` version.
The **stepwise path** through all intermediate versions worked:

```text
2.820.0000000.2.R → .4.R → .44.R → .49.R → .50.R → .60.R → .62.R → .65.R
```

After every step verify the version after the camera reboot (do not trust the
"Update succeeded" message alone). Root cause unknown — observation from one setup.

## Sources (links only)

| Source | What it provides |
|---|---|
| [files.dahua.support — `LITE265-S4` folder](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/) | latest version `.65.R` (Hertz, MultiLang PN) |
| [files.dahua.support — `LITE265-S4/Stare`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/) | intermediate versions `.4.R`, `.44.R`, `.49.R`, `.50.R`, `.60.R`, `.62.R` + selected release notes |
| [Dahua Firmware Finder — model `lite265-s4`](https://dahua.randomcpu.com/model/lite265-s4/) | per-version pages with MD5/SHA-256 and Internet Archive copy links |
| [Dahua Firmware Finder — `ipc-hfw1431s`](https://dahua.randomcpu.com/device/ipc-hfw1431s/) / [`ipc-hfw1431s-a-s4`](https://dahua.randomcpu.com/device/ipc-hfw1431s-a-s4/) | model ↔ firmware compatibility |
| [Release notes — Hertz `.4.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Hertz_V2.820.0000000.4.R.210825_%20Release%20Notes.pdf) | PDF |
| [Release notes — Hertz platform](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S5/DH_Hertz%20Platform_Release%20Notes.pdf) | PDF |
| [Release notes — Mole & Hertz `.49.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Mole%26Hertz_V2.820.0000000.49.R.220815_%20Release%20Notes.pdf) | PDF |

> **Mind the platform:** the `LITE265-S4` folder also contains `...Molec...` files
> (other models, other boards) next to the `...Hertz...` ones. Use only files with
> **`Hertz`** in the name. On `dahua.randomcpu.com` every version has its own page with
> checksums and a "Permanent copy on the Internet Archive" link (e.g. [copy of `.65.R`](https://archive.org/details/cctv-firmware-DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin-994bdc77)).

## Files — order and checksums

All files: prefix `DH_IPC-HX1XXX-Hertz_MultiLang_PN_`, size in MiB.
Checksums computed on the downloaded files and matching the `dahua.randomcpu.com` pages.

| Step | Version | Date | File | MiB | MD5 | SHA-256 |
|---:|---|---|---|---:|---|---|
| 1 | `2.820.0000000.4.R` | 2021-08-25 | `...V2.820.0000000.4.R.210825.bin` | 26.1 | `9368f5c0982717d5c1071684bffa460b` | `4611ec72139c23ddf2151059fb3b3d83a356b0533034f94e6fff064f406290d0` |
| 2 | `2.820.0000000.44.R` | 2022-03-22 | `...V2.820.0000000.44.R.220322.bin` | 27.4 | `56c4f89b5879949c2a4039df05807e07` | `bb330f2ca95daa0e976c88f8dfcc256a1e44788785be608922b3b4c7ef8f92b7` |
| 3 | `2.820.0000000.49.R` | 2022-08-15 | `...V2.820.0000000.49.R.220815.bin` | 26.8 | `458aa5a8a67f0989568f87b60384c256` | `87446db8a0c24d86fd599d3944bdd4c0255b061a28b7ea2c848a59e493f7a257` |
| 4 | `2.820.0000000.50.R` | 2022-09-19 | `...V2.820.0000000.50.R.220919.bin` | 27.5 | `e3db8ecc50fb4a3355d94c644b6edffb` | `7595dbeda0f2a8e402ffcd8623a9683bf0d5635d4d40f8190660706bd4bcef31` |
| 5 | `2.820.0000000.60.R` | 2023-10-21 | `...V2.820.0000000.60.R.231021.bin` | 28.0 | `61d7769fbad3cc4bef0fa745cd173f46` | `931468808dc4f9659ab9bcf79f49906bac31f6dd58d85f0c8646b86988ff95ed` |
| 6 | `2.820.0000000.62.R` | 2024-05-31 | `...V2.820.0000000.62.R.240531.bin` | 28.9 | `8a66c548a86e0d061fbe45f15fe3359b` | `193ad1a6789aaf64de6ede915bec4c33dff2dcb59af57593633f323b15830001` |
| 7 | `2.820.0000000.65.R` | 2025-01-21 | `...V2.820.0000000.65.R.250121.bin` | 29.1 | `531c32a595d4cf862c6f5d6e12ae6e46` | `ebc20442149c0868a3f07ef9e1d11021fd38b0462c8f0ffa6db59e0b3f03605d` |

File links:

- step 7 (`.65.R`): `https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin`
- steps 1–6: the same prefix + `Stare/` + file name from the table
- per-version checksum page: `https://dahua.randomcpu.com/firmware/<file-name-lowercased-hyphenated>/`
  (e.g. `https://dahua.randomcpu.com/firmware/dh-ipc-hx1xxx-hertz-multilang-pn-v2.820.0000000.65.r.250121.bin/`)

Checksum verification:

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 .\DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin
# Windows cmd
certutil -hashfile DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin SHA256
```

```sh
# Linux
sha256sum DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin
md5sum   DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin
```

## Procedure — upgrade via the NVR web UI

The cameras are connected to the NVR's PoE ports (their own subnet, e.g. `10.1.1.x`),
so from the LAN they are upgraded **through the NVR interface** (Remote Upgrade),
not through the camera web UI.

### Requirements

- NVR administrator account (web UI),
- browser with access to the NVR (HTTPS),
- `.bin` file from the table above (checksum verified).

### Steps (for each camera, for each file in order)

1. **Check the camera model and version** in the NVR UI (the Update / Remote Upgrade tab) —
   columns Channel, IP address, System version, Type. Channel numbers in the UI are 1-based
   (1, 3, 5, 7); in CGI/config they are 0-based (0, 2, 4, 6).
2. **Disable recording on the channel** you are updating. The UI warns: "Recording in progress.
   First disable the recording function to prevent camera update failure. Continue?"
   — do not continue while recording is on; disable it:
   - in the recording UI, or
   - via CGI (digest auth):

     ```text
     GET https://<NVR-IP>/cgi-bin/configManager.cgi?action=getConfig&name=RecordMode
     → table.RecordMode[0].Mode=0   (0 = auto, recording on)

     GET https://<NVR-IP>/cgi-bin/configManager.cgi?action=setConfig&RecordMode[0].Mode=2
     → 200 OK   (2 = recording off)
     ```

     Read it back and make sure `Mode=2`.
3. **Open the Remote Upgrade page**: `SETTING → CAMERA → Update`
   (UI address: `https://<NVR-IP>/#/index/ConfigIPC/RemoteDevice/remoteupgrade`, tab "Update").
4. Click **"Refresh"** ("Odśwież"), tick the **channel checkbox** (e.g. channel 1).
   Several channels can be ticked at once to send the same file to multiple cameras —
   in my test a batch of 3 cameras worked.
5. Select the `.bin` file (Path field + "Browse") and click **"File Update"** ("Plik aktualiz.").
6. Wait: the state column goes through **"Downloading"** ("Pobieranie") → **%** → **"Update succeeded"**
   ("Aktualizacja powiodła się."). The camera reboots — for a few minutes the row shows no
   version, then it comes back. One step takes about 2–3 minutes per camera.
7. **Verify the version after the reboot** — the "succeeded" message alone does not prove
   the firmware persisted:
   - in the UI: click "Refresh" and read the "System version" column,
   - or via CGI:

     ```text
     GET https://<NVR-IP>/cgi-bin/configManager.cgi?action=getConfig&name=RemoteDevice
     → NETCAMERA_INFO_0.Version=2.820.0000000.4.R,2021-08-25
       NETCAMERA_INFO_2.Version=...   (channels 0, 2, 4, 6)
     ```

   If the version is still old (as after the direct `.2.R → .65.R` jump), treat the step
   as failed — proceed to the next file from the table.
8. **Restore recording**: `setConfig&RecordMode[0].Mode=0` and read it back.
9. Repeat steps 2–8 with the next file from the table until all cameras are on `.65.R`.

### After the upgrade

- Check the live view/streams and recording (`[R]`/`[M]` files in `find_recordings`).
- NVR settings (channels, names, motion detection) remain — nothing to reconfigure.
- The Lite series does not gain AI features (IVS/SMD) — hardware limitation, not firmware.

## Issues encountered (and how to avoid them)

| Symptom | Cause / workaround |
|---|---|
| UI: "Update succeeded", but the old version after reboot | A direct jump across many versions did not persist. Go through the intermediate steps as in the table. |
| Warning "Recording in progress..." when clicking "File Update" | Disable recording for the channel (`RecordMode[ch].Mode=2`), restore `0` afterwards. |
| Account locked after failed logins (`RmLock`, ~30 min) | Do not retry wrong logins; wait out the lockout. |
| Web UI session expired during the upgrade | Log in again after waiting; check state via CGI (`RemoteDevice`). |
| Camera shows no version / offline for a few minutes | That is the reboot after flashing — wait and refresh; do not cut power. |

## What this guide does not do

- It does not host `.bin` files or PDFs — links to sources and checksums only.
- It does not cover upgrading over a direct connection to the camera (in my setup the cameras
  were only reachable behind the NVR PoE) or with vendor tools (ConfigTool etc.).
- It does not guarantee the stepwise path works on other hardware — verify the model and
  platform (`Hertz`) on `dahua.randomcpu.com` and in the release notes.
