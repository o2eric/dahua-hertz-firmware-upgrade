# Dahua IPC-HX1XXX-Hertz — firmware upgrade (NVR web UI)

[PL](README.pl.md) | EN

Tested 2026-12-17: NVR `DHI-NVR4108-8P-4KS2-L`, camera `IPC-HFW1431S-0280B-S4`,
platform `DH_IPC-HX1XXX-Hertz` MultiLang PN (`LITE265-S4`),
`2.820.0000000.2.R` → `2.820.0000000.65.R`.

Stepwise path only:

```text
2.820.0000000.2.R → .4.R → .44.R → .49.R → .50.R → .60.R → .62.R → .65.R
```

Direct `.2.R → .65.R`: UI reported success; version after reboot unchanged.

No firmware hosted — links and checksums only.

## Sources

| Source | Content |
|---|---|
| [files.dahua.support — `LITE265-S4`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/) | latest `.65.R` |
| [files.dahua.support — `LITE265-S4/Stare`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/) | `.4.R` … `.62.R` + release notes |
| [randomcpu — model `lite265-s4`](https://dahua.randomcpu.com/model/lite265-s4/) | per-version pages: MD5/SHA-256, archive.org copy |
| [randomcpu — `ipc-hfw1431s`](https://dahua.randomcpu.com/device/ipc-hfw1431s/) / [`ipc-hfw1431s-a-s4`](https://dahua.randomcpu.com/device/ipc-hfw1431s-a-s4/) | model ↔ firmware |
| [Release notes — Hertz `.4.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Hertz_V2.820.0000000.4.R.210825_%20Release%20Notes.pdf) · [platform](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S5/DH_Hertz%20Platform_Release%20Notes.pdf) · [`.49.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Mole%26Hertz_V2.820.0000000.49.R.220815_%20Release%20Notes.pdf) | PDF |

Platform: use only `...Hertz...` files (`...Molec...` in the same folder = other models).

## Files

Prefix `DH_IPC-HX1XXX-Hertz_MultiLang_PN_`. Checksums match `dahua.randomcpu.com`.

| Step | Version | File | MiB | MD5 | SHA-256 |
|---:|---|---|---:|---|---|
| 1 | `2.820.0000000.4.R` | `...V2.820.0000000.4.R.210825.bin` | 26.1 | `9368f5c0982717d5c1071684bffa460b` | `4611ec72139c23ddf2151059fb3b3d83a356b0533034f94e6fff064f406290d0` |
| 2 | `2.820.0000000.44.R` | `...V2.820.0000000.44.R.220322.bin` | 27.4 | `56c4f89b5879949c2a4039df05807e07` | `bb330f2ca95daa0e976c88f8dfcc256a1e44788785be608922b3b4c7ef8f92b7` |
| 3 | `2.820.0000000.49.R` | `...V2.820.0000000.49.R.220815.bin` | 26.8 | `458aa5a8a67f0989568f87b60384c256` | `87446db8a0c24d86fd599d3944bdd4c0255b061a28b7ea2c848a59e493f7a257` |
| 4 | `2.820.0000000.50.R` | `...V2.820.0000000.50.R.220919.bin` | 27.5 | `e3db8ecc50fb4a3355d94c644b6edffb` | `7595dbeda0f2a8e402ffcd8623a9683bf0d5635d4d40f8190660706bd4bcef31` |
| 5 | `2.820.0000000.60.R` | `...V2.820.0000000.60.R.231021.bin` | 28.0 | `61d7769fbad3cc4bef0fa745cd173f46` | `931468808dc4f9659ab9bcf79f49906bac31f6dd58d85f0c8646b86988ff95ed` |
| 6 | `2.820.0000000.62.R` | `...V2.820.0000000.62.R.240531.bin` | 28.9 | `8a66c548a86e0d061fbe45f15fe3359b` | `193ad1a6789aaf64de6ede915bec4c33dff2dcb59af57593633f323b15830001` |
| 7 | `2.820.0000000.65.R` | `...V2.820.0000000.65.R.250121.bin` | 29.1 | `531c32a595d4cf862c6f5d6e12ae6e46` | `ebc20442149c0868a3f07ef9e1d11021fd38b0462c8f0ffa6db59e0b3f03605d` |

- step 7: `https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin`
- steps 1–6: `https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/<file>`
- verify: `sha256sum <file>` · `Get-FileHash -Algorithm SHA256 <file>`

## Procedure (IPO)

Repeat STAGE 0–4 for each file in table order.

### STAGE 0 — FETCH
- **INPUT:** row from Files
- **PROCESS:** download `.bin`; verify MD5/SHA-256; name contains `Hertz`
- **OUTPUT:** verified `.bin`

### STAGE 1 — RECORDING OFF
- **INPUT:** channel (UI 1-based 1/3/5/7; CGI 0-based 0/2/4/6)
- **PROCESS:** `getConfig RecordMode` → `RecordMode[ch].Mode=0`; `setConfig&RecordMode[ch].Mode=2`; read back
- **OUTPUT:** `Mode=2`

### STAGE 2 — UPLOAD
- **INPUT:** verified `.bin`, channel
- **PROCESS:** UI `SETTING → CAMERA → Update` (`#/index/ConfigIPC/RemoteDevice/remoteupgrade`); Refresh; tick channel (several channels may share one file); select `.bin`; File Update; wait: Downloading → % → Update succeeded → camera reboot
- **OUTPUT:** UI "Update succeeded" (not proof)

### STAGE 3 — VERIFY
- **INPUT:** camera after reboot
- **PROCESS:** Refresh → System version, or CGI `getConfig RemoteDevice` → `NETCAMERA_INFO_<ch>.Version`; compare with expected
- **OUTPUT:** expected version → next file; old version → step failed → next file in table

### STAGE 4 — RECORDING ON
- **INPUT:** channel
- **PROCESS:** `setConfig&RecordMode[ch].Mode=0`; read back
- **OUTPUT:** `Mode=0`

## Notes

- UI success ≠ persisted firmware — verify version (STAGE 3).
- Recording on → UI warning; turn off first (STAGE 1).
- Failed logins → account lock (`RmLock`, ~30 min): do not retry.
- Reboot: row shows no version for a few minutes — wait.
- Lite series: no AI (IVS/SMD).
