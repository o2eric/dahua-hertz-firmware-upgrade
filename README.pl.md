# Dahua IPC-HX1XXX-Hertz — aktualizacja firmware krok po kroku (przez UI NVR)

English version: [README.md](README.md)

Testowane **2026-12-17** na zestawie:

- NVR: `DHI-NVR4108-8P-4KS2-L`
- 4 × kamera: `IPC-HFW1431S-0280B-S4` (seria Lite, 4 MP)
- Platforma: `DH_IPC-HX1XXX-Hertz`, MultiLang PN, katalog firmware: `LITE265-S4`
- Wersja startowa: `2.820.0000000.2.R` (2021-07-06)
- Wersja docelowa: `2.820.0000000.65.R` (2025-01-21)

Ten poradnik **nie hostuje plików firmware** — podaje wyłącznie linki do źródeł
i sumy kontrolne do weryfikacji. Firmware to materiał Dahua; pobieraj go z linków poniżej.

## Najważniejsze ustalenie: nie skakać od razu na najnowszą wersję

Na tym zestawie **bezpośredni skok `.2.R → .65.R` nie zadziałał**: NVR pokazał
„Aktualizacja powiodła się.", kamera się zrestartowała, po czym wróciła na starą
wersję `.2.R`. Zadziałała **ścieżka krokowa** przez wszystkie pośrednie wersje:

```text
2.820.0000000.2.R → .4.R → .44.R → .49.R → .50.R → .60.R → .62.R → .65.R
```

Po każdym kroku sprawdzać wersję po restarcie kamery (nie ufać samemu komunikatowi
„powiodła się"). Przyczyny nie ustalono — to obserwacja z jednego zestawu.

## Źródła plików (tylko linki)

| Źródło | Co daje |
|---|---|
| [files.dahua.support — katalog `LITE265-S4`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/) | najnowsza wersja `.65.R` (Hertz, MultiLang PN) |
| [files.dahua.support — `LITE265-S4/Stare`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/) | wersje pośrednie `.4.R`, `.44.R`, `.49.R`, `.50.R`, `.60.R`, `.62.R` + wybrane release notes |
| [Dahua Firmware Finder — model `lite265-s4`](https://dahua.randomcpu.com/model/lite265-s4/) | strony wersji z MD5/SHA-256 i linkiem do kopii na archive.org |
| [Dahua Firmware Finder — `ipc-hfw1431s`](https://dahua.randomcpu.com/device/ipc-hfw1431s/) / [`ipc-hfw1431s-a-s4`](https://dahua.randomcpu.com/device/ipc-hfw1431s-a-s4/) | zgodność modeli z firmware |
| [Release notes — Hertz, wersja `.4.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Hertz_V2.820.0000000.4.R.210825_%20Release%20Notes.pdf) | PDF |
| [Release notes — Hertz, platforma](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S5/DH_Hertz%20Platform_Release%20Notes.pdf) | PDF |
| [Release notes — Mole & Hertz `.49.R`](https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/Stare/DH_Mole%26Hertz_V2.820.0000000.49.R.220815_%20Release%20Notes.pdf) | PDF |

> **Uwaga na platformę:** w katalogu `LITE265-S4` leżą obok pliki `...Hertz...` i `...Molec...`
> (inne modele, inne płyty). Brać wyłącznie pliki z **`Hertz`** w nazwie.
> Na stronie `dahua.randomcpu.com` każda wersja ma własną stronę z sumami kontrolnymi
> i linkiem „Permanent copy on the Internet Archive" (np. [kopia `.65.R`](https://archive.org/details/cctv-firmware-DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin-994bdc77)).

## Pliki — kolejność i sumy kontrolne

Wszystkie pliki: prefiks `DH_IPC-HX1XXX-Hertz_MultiLang_PN_`, rozmiar w MiB.
Sumy zweryfikowane na pobranych plikach i zgodne ze stronami `dahua.randomcpu.com`.

| Krok | Wersja | Data | Plik | MiB | MD5 | SHA-256 |
|---:|---|---|---|---:|---|---|
| 1 | `2.820.0000000.4.R` | 2021-08-25 | `...V2.820.0000000.4.R.210825.bin` | 26.1 | `9368f5c0982717d5c1071684bffa460b` | `4611ec72139c23ddf2151059fb3b3d83a356b0533034f94e6fff064f406290d0` |
| 2 | `2.820.0000000.44.R` | 2022-03-22 | `...V2.820.0000000.44.R.220322.bin` | 27.4 | `56c4f89b5879949c2a4039df05807e07` | `bb330f2ca95daa0e976c88f8dfcc256a1e44788785be608922b3b4c7ef8f92b7` |
| 3 | `2.820.0000000.49.R` | 2022-08-15 | `...V2.820.0000000.49.R.220815.bin` | 26.8 | `458aa5a8a67f0989568f87b60384c256` | `87446db8a0c24d86fd599d3944bdd4c0255b061a28b7ea2c848a59e493f7a257` |
| 4 | `2.820.0000000.50.R` | 2022-09-19 | `...V2.820.0000000.50.R.220919.bin` | 27.5 | `e3db8ecc50fb4a3355d94c644b6edffb` | `7595dbeda0f2a8e402ffcd8623a9683bf0d5635d4d40f8190660706bd4bcef31` |
| 5 | `2.820.0000000.60.R` | 2023-10-21 | `...V2.820.0000000.60.R.231021.bin` | 28.0 | `61d7769fbad3cc4bef0fa745cd173f46` | `931468808dc4f9659ab9bcf79f49906bac31f6dd58d85f0c8646b86988ff95ed` |
| 6 | `2.820.0000000.62.R` | 2024-05-31 | `...V2.820.0000000.62.R.240531.bin` | 28.9 | `8a66c548a86e0d061fbe45f15fe3359b` | `193ad1a6789aaf64de6ede915bec4c33dff2dcb59af57593633f323b15830001` |
| 7 | `2.820.0000000.65.R` | 2025-01-21 | `...V2.820.0000000.65.R.250121.bin` | 29.1 | `531c32a595d4cf862c6f5d6e12ae6e46` | `ebc20442149c0868a3f07ef9e1d11021fd38b0462c8f0ffa6db59e0b3f03605d` |

Linki do plików:

- krok 7 (`.65.R`): `https://files.dahua.support/Firmware/Kamery%20-IP-%20sta%C5%82opozycyjne/LITE265-S4/DH_IPC-HX1XXX-Hertz_MultiLang_PN_V2.820.0000000.65.R.250121.bin`
- kroki 1–6: ten sam prefiks + `Stare/` + nazwa pliku z tabeli
- strona każdej wersji z sumami: `https://dahua.randomcpu.com/firmware/<nazwa-pliku-małymi-literami-z-myślnikami>/`
  (np. `https://dahua.randomcpu.com/firmware/dh-ipc-hx1xxx-hertz-multilang-pn-v2.820.0000000.65.r.250121.bin/`)

Weryfikacja sum kontrolnych:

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

## Procedura — aktualizacja przez UI NVR

Kamery wiszą na portach PoE NVR (własna podsieć, np. `10.1.1.x`), więc z LAN
aktualizuje się je **przez interfejs NVR** (Remote Upgrade), nie przez UI kamery.

### Wymagania

- konto administratora NVR (web UI),
- przeglądarka z dostępem do NVR (HTTPS),
- plik `.bin` z tabeli powyżej (sprawdzony sumą kontrolną).

### Kroki (dla każdej kamery, dla każdego pliku w kolejności)

1. **Sprawdź model i wersję** kamery w UI NVR (zakładka „Aktual." / Remote Upgrade) —
   kolumny „Kanał", „Adres IP", „Wersja systemu", „Typ". Numery kanałów w UI są 1-based
   (1, 3, 5, 7), a w CGI/configu 0-based (0, 2, 4, 6).
2. **Wyłącz nagrywanie na kanale**, który aktualizujesz. UI ostrzega: „Trwa nagrywanie.
   Najpierw wyłącz funkcję nagrywania, aby zapobiec niepowodz. aktualizacji kamery internetowej.
   Kontynuuj?" — przy włączonym nagrywaniu nie kontynuuj, tylko je wyłącz:
   - w UI nagrywania albo
   - przez CGI (digest auth):

     ```text
     GET https://<NVR-IP>/cgi-bin/configManager.cgi?action=getConfig&name=RecordMode
     → table.RecordMode[0].Mode=0   (0 = auto, nagrywanie włączone)

     GET https://<NVR-IP>/cgi-bin/configManager.cgi?action=setConfig&RecordMode[0].Mode=2
     → 200 OK   (2 = nagrywanie wyłączone)
     ```

     Odczytaj ponownie i upewnij się, że `Mode=2`.
3. **Otwórz stronę Remote Upgrade**: `USTAWIENIE → KAMERA → Aktualizacja`
   (adres w UI: `https://<NVR-IP>/#/index/ConfigIPC/RemoteDevice/remoteupgrade`, zakładka „Aktual.").
4. Kliknij **„Odśwież"** (Refresh), zaznacz **checkbox kanału** (np. kanał 1 = Brama).
   Można zaznaczyć kilka kanałów naraz, żeby podać ten sam plik kilku kamerom —
   w teście szła paczka 3 kamer jednocześnie.
5. Wybierz plik `.bin` (pole „Ścieżka" + „Przeglądaj") i kliknij **„Plik aktualiz."** (File Update).
6. Poczekaj: kolumna stanu przechodzi przez **„Pobieranie"** → **%** → **„Aktualizacja powiodła się."**
   Kamera restartuje — przez kilka minut wiersz nie pokazuje wersji, potem wraca.
   Krok trwa ok. 2–3 min na kamerę.
7. **Sprawdź wersję po restarcie** — sam komunikat „powiodła się" nie dowodzi, że firmware
   się utrwalił:
   - w UI: kliknij „Odśwież" i odczytaj kolumnę „Wersja systemu",
   - lub przez CGI:

     ```text
     GET https://<NVR-IP>/cgi-bin/configManager.cgi?action=getConfig&name=RemoteDevice
     → NETCAMERA_INFO_0.Version=2.820.0000000.4.R,2021-08-25
       NETCAMERA_INFO_2.Version=...   (kanały 0,2,4,6)
     ```

   Jeśli wersja jest stara (jak po bezpośrednim skoku `.2.R → .65.R`), traktuj krok jako
   nieudany — przejdź do następnego pliku z tabeli po kolei.
8. **Przywróć nagrywanie**: `setConfig&RecordMode[0].Mode=0` i odczytaj kontrolnie.
9. Powtórz kroki 2–8 z następnym plikiem z tabeli, aż wszystkie kamery będą na `.65.R`.

### Po aktualizacji

- Sprawdź podgląd/strumienie i nagrywanie (pliki `[R]`/`[M]` w `find_recordings`).
- Ustawienia NVR (kanały, nazwy, detekcja) zostają — nie trzeba nic konfigurować od nowa.
- Seria Lite nie zyskuje funkcji AI (IVS/SMD) — to ograniczenie sprzętu, nie firmware.

## Napotkane problemy (i jak ich uniknąć)

| Objaw | Przyczyna / obejście |
|---|---|
| UI: „Aktualizacja powiodła się.", a po restarcie stara wersja | Bezpośredni skok przez wiele wersji nie utrwalił się. Iść krokami pośrednimi jak w tabeli. |
| Ostrzeżenie „Trwa nagrywanie..." przy „Plik aktualiz." | Wyłącz nagrywanie kanału (`RecordMode[ch].Mode=2`), potem przywróć `0`. |
| Konto zablokowane po nieudanych logowaniach (`RmLock`, ~30 min) | Nie ponawiać błędnych logowań; odczekać blokadę. |
| Sesja web UI wygasła w trakcie aktualizacji | Zalogować się ponownie dopiero po odczekaniu; stan sprawdzać przez CGI (`RemoteDevice`). |
| Kamera przez kilka minut bez wersji / offline | To restart po wgraniu — odczekać i odświeżyć; nie wyłączać zasilania. |

## Czego ten poradnik nie robi

- Nie hostuje plików `.bin` ani PDF-ów — tylko linki do źródeł i sumy kontrolne.
- Nie opisuje aktualizacji przez bezpośrednie połączenie z kamerą (u mnie kamery były
  tylko za PoE NVR) ani przez narzędzia producenta (ConfigTool itp.).
- Nie gwarantuje, że ścieżka krokowa zadziała na innym sprzęcie — sprawdź zgodność modelu
  i platformy (`Hertz`) na stronie `dahua.randomcpu.com` i w release notes.
