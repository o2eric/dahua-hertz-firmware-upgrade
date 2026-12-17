# Dahua IPC-HX1XXX-Hertz — aktualizacja firmware (UI NVR)

PL | [EN](README.md)

Testowane 2026-12-17: NVR `DHI-NVR4108-8P-4KS2-L`, kamera `IPC-HFW1431S-0280B-S4`,
platforma `DH_IPC-HX1XXX-Hertz` MultiLang PN (`LITE265-S4`),
`2.820.0000000.2.R` → `2.820.0000000.65.R`.

Ścieżka tylko krokowa:

```text
2.820.0000000.2.R → .4.R → .44.R → .49.R → .50.R → .60.R → .62.R → .65.R
```

Bezpośredni skok `.2.R → .65.R`: UI pokazał sukces; wersja po restarcie bez zmian.

Plików firmware nie hostuję — tylko linki i sumy kontrolne.

## Źródła

| Źródło | Treść |
|---|---|
| [files.dahua.support — `LITE265-S4`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/) | najnowsza `.65.R` |
| [files.dahua.support — `LITE265-S4/Stare`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/) | `.4.R` … `.62.R` + release notes |
| [randomcpu — model `lite265-s4`](https://dahua.randomcpu.com/model/lite265-s4/) | strony wersji: MD5/SHA-256, kopia archive.org |
| [randomcpu — `ipc-hfw1431s`](https://dahua.randomcpu.com/device/ipc-hfw1431s/) / [`ipc-hfw1431s-a-s4`](https://dahua.randomcpu.com/device/ipc-hfw1431s-a-s4/) | model ↔ firmware |
| [Release notes — Hertz `.4.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Hertz_V2.820.0000000.4.R.210825_%20Release%20Notes.pdf) · [platforma](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S5/DH_Hertz%20Platform_Release%20Notes.pdf) · [`.49.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Mole%26Hertz_V2.820.0000000.49.R.220815_%20Release%20Notes.pdf) | PDF |

Platforma: brać tylko pliki `...Hertz...` (`...Molec...` w tym samym katalogu = inne modele).

## Pliki

Prefiks `DH_IPC-HX1XXX-Hertz_MultiLang_PN_`. Sumy zgodne z `dahua.randomcpu.com`.

| Krok | Wersja | Plik | MiB | MD5 | SHA-256 |
|---:|---|---|---:|---|---|
| 1 | `2.820.0000000.4.R` | `...V2.820.0000000.4.R.210825.bin` | 26.1 | `9368f5c0982717d5c1071684bffa460b` | `4611ec72139c23ddf2151059fb3b3d83a356b0533034f94e6fff064f406290d0` |
| 2 | `2.820.0000000.44.R` | `...V2.820.0000000.44.R.220322.bin` | 27.4 | `56c4f89b5879949c2a4039df05807e07` | `bb330f2ca95daa0e976c88f8dfcc256a1e44788785be608922b3b4c7ef8f92b7` |
| 3 | `2.820.0000000.49.R` | `...V2.820.0000000.49.R.220815.bin` | 26.8 | `458aa5a8a67f0989568f87b60384c256` | `87446db8a0c24d86fd599d3944bdd4c0255b061a28b7ea2c848a59e493f7a257` |
| 4 | `2.820.0000000.50.R` | `...V2.820.0000000.50.R.220919.bin` | 27.5 | `e3db8ecc50fb4a3355d94c644b6edffb` | `7595dbeda0f2a8e402ffcd8623a9683bf0d5635d4d40f8190660706bd4bcef31` |
| 5 | `2.820.0000000.60.R` | `...V2.820.0000000.60.R.231021.bin` | 28.0 | `61d7769fbad3cc4bef0fa745cd173f46` | `931468808dc4f9659ab9bcf79f49906bac31f6dd58d85f0c8646b86988ff95ed` |
| 6 | `2.820.0000000.62.R` | `...V2.820.0000000.62.R.240531.bin` | 28.9 | `8a66c548a86e0d061fbe45f15fe3359b` | `193ad1a6789aaf64de6ede915bec4c33dff2dcb59af57593633f323b15830001` |
| 7 | `2.820.0000000.65.R` | `...V2.820.0000000.65.R.250121.bin` | 29.1 | `531c32a595d4cf862c6f5d6e12ae6e46` | `ebc20442149c0868a3f07ef9e1d11021fd38b0462c8f0ffa6db59e0b3f03605d` |

- krok 7: `https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin`
- kroki 1–6: `https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/<plik>`
- weryfikacja: `sha256sum <plik>` · `Get-FileHash -Algorithm SHA256 <plik>`

## Procedura (IPO)

Powtarzaj STAGE 0–4 dla każdego pliku w kolejności z tabeli.

### STAGE 0 — POBIERANIE
- **INPUT:** wiersz z tabeli Pliki
- **PROCESS:** pobierz `.bin`; sprawdź MD5/SHA-256; nazwa zawiera `Hertz`
- **OUTPUT:** zweryfikowany `.bin`

### STAGE 1 — NAGRYWANIE OFF
- **INPUT:** kanał (UI 1-based 1/3/5/7; CGI 0-based 0/2/4/6)
- **PROCESS:** `getConfig RecordMode` → `RecordMode[ch].Mode=0`; `setConfig&RecordMode[ch].Mode=2`; odczyt kontrolny
- **OUTPUT:** `Mode=2`

### STAGE 2 — WGRANIE
- **INPUT:** zweryfikowany `.bin`, kanał
- **PROCESS:** UI `USTAWIENIE → KAMERA → Aktualizacja` (`#/index/ConfigIPC/RemoteDevice/remoteupgrade`); Odśwież; zaznacz kanał (kilka kanałów może dostać jeden plik); wybierz `.bin`; Plik aktualiz.; czekaj: Pobieranie → % → Aktualizacja powiodła się → restart kamery
- **OUTPUT:** UI „Aktualizacja powiodła się." (to nie dowód)

### STAGE 3 — WERYFIKACJA
- **INPUT:** kamera po restarcie
- **PROCESS:** Odśwież → Wersja systemu lub CGI `getConfig RemoteDevice` → `NETCAMERA_INFO_<ch>.Version`; porównaj z oczekiwaną
- **OUTPUT:** oczekiwana wersja → następny plik; stara wersja → krok nieudany → następny plik z tabeli

### STAGE 4 — NAGRYWANIE ON
- **INPUT:** kanał
- **PROCESS:** `setConfig&RecordMode[ch].Mode=0`; odczyt kontrolny
- **OUTPUT:** `Mode=0`

## Uwagi

- Sukces w UI ≠ utrwalony firmware — sprawdzaj wersję (STAGE 3).
- Nagrywanie włączone → ostrzeżenie UI; wyłącz najpierw (STAGE 1).
- Nieudane logowania → blokada konta (`RmLock`, ~30 min): nie ponawiać.
- Restart: wiersz bez wersji przez kilka minut — odczekać.
- Lite: brak AI (IVS/SMD).
