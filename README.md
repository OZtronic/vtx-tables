**Polski** | [English](README.en.md)

# Tabele VTX dla FCbridge

Biblioteka tabel pasm i mocy nadajników wideo (VTX) dla modułu
[FCbridge](https://github.com/OZtronic/fcbridge). Panel FCbridge
pobiera stąd indeks modeli (`index.json`), a po wyborze modelu
wgrywa jego tabelę do kontrolera lotu protokołem MSP — tak samo,
jak robi to konfigurator Betaflight z pliku.

Każda tabela w tym repozytorium jest **zweryfikowana** przed
dodaniem (zasady niżej). Tabela, która nie przechodzi kontroli,
nie trafia do indeksu — firmware nigdy nie zgaduje.

## Aplikacja webowa

Nie musisz grzebać w plikach: ta sama baza działa jako strona —
**[oztronic.github.io/vtx-tables](https://oztronic.github.io/vtx-tables/)**.
Wybierasz model z listy (jest wyszukiwarka), widzisz całą tabelę
i pobierasz plik JSON gotowy do wgrania w konfiguratorze Betaflight.

## Modele w indeksie

**AKK**

- [AKK FX3 Ultimate](https://oztronic.github.io/vtx-tables/model/akk-fx3-ultimate.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/200/400/600 mW
- [AKK Race Ranger 1.6W](https://oztronic.github.io/vtx-tables/model/akk-race-ranger.html) — SmartAudio · 5 pasm · 40 kanałów · moce 200/400/800/1600 mW

**Eachine**

- [Eachine TX805](https://oztronic.github.io/vtx-tables/model/eachine-tx805.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/200/600/800 mW
- [Eachine TX805S](https://oztronic.github.io/vtx-tables/model/eachine-tx805s.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/500/1000/1600 mW

**Foxeer**

- [Foxeer Reaper Infinity 4.9-6.0G 10W](https://oztronic.github.io/vtx-tables/model/foxeer-reaper-infinity.html) — IRC Tramp · 8 pasm · 64 kanałów · moce 1000/2500/5000/7500/10000 mW

**FT Systems**

- [FT VTX 1.2GHz 4W](https://oztronic.github.io/vtx-tables/model/ft-vtx-1-2g-4w.html) — IRC Tramp · 2 pasm · 16 kanałów · moce 25/2000/4000 mW
- [FT VTX 4.8–7.2GHz 4W 176CH](https://oztronic.github.io/vtx-tables/model/ft-vtx-4-8-7-2g-4w.html) — IRC Tramp · 8 pasm · 64 kanałów · moce 25/2000/4000 mW
- [FT VTX 7.2GHz 5W 64CH](https://oztronic.github.io/vtx-tables/model/ft-vtx-7-2g-5w.html) — IRC Tramp · 8 pasm · 64 kanałów · moce 25/2500/5000 mW

**GEPRC**

- [GEPRC MATEN 1.2G 2W VTX](https://oztronic.github.io/vtx-tables/model/geprc-maten-1-2g-2w.html) — IRC Tramp · 1 pasm · 8 kanałów · moce 25/400/800/2000 mW
- [GEPRC MATEN 1.2G 5W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-1-2g-5w-pro.html) — IRC Tramp · 2 pasm · 16 kanałów · moce 25/400/800/5000 mW
- [GEPRC MATEN 3.3G 5W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-3-3g-5w-pro.html) — IRC Tramp · 6 pasm · 48 kanałów · moce 25/200/1600/5000 mW
- [GEPRC MATEN 5.8G 10W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-10w-pro.html) — IRC Tramp · 8 pasm · 64 kanałów · moce 25/2500/5000/10000 mW

**HGLRC**

- [Zeus VTX 800mW](https://oztronic.github.io/vtx-tables/model/hglrc-zeus-vtx-800mw.html) — IRC Tramp · 5 pasm · 40 kanałów · moce 25/100/200/400/800 mW

**iFlight**

- [iFlight Borg Race 5.8G 200mW](https://oztronic.github.io/vtx-tables/model/iflight-borg-race.html) — IRC Tramp · 2 pasm · 16 kanałów · moce 25/100/200 mW
- [iFlight SucceX Force](https://oztronic.github.io/vtx-tables/model/iflight-succex-force.html) — IRC Tramp · 5 pasm · 40 kanałów · moce 25/100/400/800 mW

**ImmersionRC**

- [ImmersionRC Tramp HV](https://oztronic.github.io/vtx-tables/model/immersionrc-tramp-hv.html) — IRC Tramp · 5 pasm · 40 kanałów · moce 25/100/200/400/600 mW

**JHEMCU**

- [JHEMCU RuiBet VTX20-600](https://oztronic.github.io/vtx-tables/model/jhemcu-vtx20-600.html) — IRC Tramp · 5 pasm · 40 kanałów · moce 25/100/200/400/600 mW
- [JHEMCU VTX16-400](https://oztronic.github.io/vtx-tables/model/jhemcu-vtx16-400.html) — IRC Tramp · 5 pasm · 40 kanałów · moce 25/100/200/300/400 mW
- [JHEMCU VTX30-800](https://oztronic.github.io/vtx-tables/model/jhemcu-vtx30-800.html) — IRC Tramp · 5 pasm · 40 kanałów · moce 25/100/200/400/800 mW

**Matek**

- [Matek VTX-1G3SE](https://oztronic.github.io/vtx-tables/model/matek-vtx-1g3se.html) — IRC Tramp · 2 pasm · 16 kanałów · moce 25/200/800 mW

**RDQ (RaceDayQuads)**

- [RDQ Mach 3](https://oztronic.github.io/vtx-tables/model/rdq-mach3.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/200/600/1000 mW

**RushFPV**

- [Rush Max Solo XBAND 4.9G](https://oztronic.github.io/vtx-tables/model/rush-max-solo-xband.html) — IRC Tramp · 1 pasm · 8 kanałów · moce 25/500/1000/2500 mW
- [Rush Tank Mini](https://oztronic.github.io/vtx-tables/model/rush-tank-mini.html) — SmartAudio · 6 pasm · 48 kanałów · moce 25/200/500/800 mW
- [Rush Tank Solo](https://oztronic.github.io/vtx-tables/model/rush-tank-solo.html) — SmartAudio · 6 pasm · 48 kanałów · moce 25/400/800/MAX mW
- [Rush Tank Ultimate Mini](https://oztronic.github.io/vtx-tables/model/rush-tank-ultimate-mini.html) — SmartAudio · 6 pasm · 48 kanałów · moce 25/200/500/800 mW
- [Rush Tiny Tank](https://oztronic.github.io/vtx-tables/model/rush-tiny-tank.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/100/200/350 mW
- [RushFPV 1.3GHz 4W VTX V2](https://oztronic.github.io/vtx-tables/model/rush-1-3g-4w-v2.html) — IRC Tramp · 2 pasm · 16 kanałów · moce 25/200/1000/4000 mW
- [RushFPV 3.3GHz 2W VTX (BAND-A)](https://oztronic.github.io/vtx-tables/model/rush-3-3g-2w.html) — IRC Tramp · 1 pasm · 8 kanałów · moce 25/200/1000/2000 mW
- [RushFPV 3.3GHz 4W VTX](https://oztronic.github.io/vtx-tables/model/rush-3-3g-4w.html) — IRC Tramp · 2 pasm · 16 kanałów · moce 25/200/1000/4000 mW

**Skyzone**

- [Skyzone VT1225](https://oztronic.github.io/vtx-tables/model/skyzone-vt1225.html) — IRC Tramp · 2 pasm · 16 kanałów · moce 25/800/1600/2500 mW

**SpeedyBee**

- [SpeedyBee TX1600 Ultra](https://oztronic.github.io/vtx-tables/model/speedybee-tx1600-ultra.html) — IRC Tramp · 6 pasm · 48 kanałów · moce 25/200/800/MAX mW
- [SpeedyBee TX800](https://oztronic.github.io/vtx-tables/model/speedybee-tx800.html) — IRC Tramp · 5 pasm · 40 kanałów · moce 25/200/400/800 mW

**T-Motor**

- [T-Motor FT200](https://oztronic.github.io/vtx-tables/model/t-motor-ft200.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/50/200/500 mW

**TBS Team Blacksheep**

- [TBS Unify EVO (rewizja producenta v1.1)](https://oztronic.github.io/vtx-tables/model/tbs-unify-evo-v11.html) — SmartAudio · 6 pasm · 48 kanałów · moce 25/100/500/800 mW
- [TBS Unify EVO (starsza rewizja)](https://oztronic.github.io/vtx-tables/model/tbs-unify-evo.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/100/400/800 mW
- [TBS Unify Pro 5G8 HV Race 2](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro-5g8-hv-race2.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/100/400 mW
- [TBS Unify Pro 5G8 V3](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro-5g8-v3.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/200/500/800 mW
- [TBS Unify Pro32 DP](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-dp.html) — SmartAudio · 6 pasm · 48 kanałów · moce 10/25/100/200/400/500/999/3k mW
- [TBS Unify Pro32 HV (rewizja producenta v1.1)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-hv-v11.html) — SmartAudio · 6 pasm · 48 kanałów · moce 25/100/400/1000 mW
- [TBS Unify Pro32 HV (starsza rewizja)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-hv.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/100/400/1000 mW
- [TBS Unify Pro32 Nano 5G8 (rewizja producenta v1.1)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-nano-v11.html) — SmartAudio · 6 pasm · 48 kanałów · moce 25/100/400/MAX mW
- [TBS Unify Pro32 Nano 5G8 (starsza rewizja)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-nano.html) — SmartAudio · 5 pasm · 40 kanałów · moce 25/100/400 mW


Wszystkie tabele zweryfikowano 2026-12-28.

## Jak wygląda weryfikacja

Tabela trafia do indeksu dopiero, gdy przejdzie kontrole:

- poprawny JSON w formacie Betaflight (`vtx_table`:
  `bands_list`, `powerlevels_list`),
- każda częstotliwość w zakresie 5300–6000 MHz,
- pasma A/B/E/F/R zgodne co do zestawu częstotliwości
  z siatkami kanonicznymi (punkt odniesienia: oficjalna
  tabela producenta JHEMCU),
- moce rosnące, każda w zakresie 1–5000 mW.

Tabel niespełniających zasad **nie poprawiamy ręcznie** —
odrzucamy je z powrotem do źródła. Przykład z pierwszej
weryfikacji: cała rodzina Rush Tank miała w źródle literówkę
(pasmo B, kanał 5: 5999 MHz zamiast kanonicznych 5809 MHz),
więc modele Rush weszły do indeksu dopiero później,
po weryfikacji z czystych źródeł (manual producenta
i oficjalny preset Betaflight).

Uwaga o formacie: w tabelach SmartAudio pole `value` to
indeks poziomu (SA 2.0) albo dBm (SA 2.1) — właściwa moc
w mW jest w etykiecie `label`. W tabelach IRC Tramp
`value` = mW.

## Warianty regionalne (FCC / LBT)

Część nadajników występuje w dwóch wersjach:

- **FCC** — wersja amerykańska: wszystkie kanały i moce
  odblokowane.
- **LBT** — wersja europejska: nadajnik najpierw sprawdza,
  czy kanał jest wolny, i dopiero nadaje; część kanałów
  i mocy może być zablokowana przepisami.

Indeks może trzymać dla modelu osobne pliki wariantów
(`file_fcc`, `file_lbt`); panel pokazuje wtedy wybór regionu.
Wybór w panelu **nie zmienia nadajnika** — tabela musi
pasować do wersji, którą faktycznie masz w dronie.

Na start wszystkie modele w indeksie mają jeden, globalny
wariant. Warianty regionalne dojdą dopiero po pełnej
weryfikacji z czystego źródła: pliki -fcc/-eu pobrane
z internetu miały m.in. zera na kanałach, które w wersji
FCC powinny być odblokowane — takie tabele odrzucamy tak
samo, jak błędne.

## Brakuje Twojego modelu?

Zgłoś go w [Issues](https://github.com/OZtronic/vtx-tables/issues)
albo komentarzem na kanale
[FPV-TAXI](https://www.youtube.com/@FPV-TAXI) — dopiszemy
model po weryfikacji tabeli z dwóch niezależnych źródeł.
Do tego czasu tabelę wgraj ręcznie w Betaflight.

## Licencja

© 2026 OZtronic. Tabele pochodzą ze źródeł podanych przy
każdym modelu (repozytoria producentów i projekt
betaflight-vtx-tables) i są tu zebrane wyłącznie jako dane
konfiguracyjne dla użytkowników FCbridge.
