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

| Model (nazwa z obudowy) | Protokół | Pasma | Moce | Źródło |
|---|---|---|---|---|
| JHEMCU RuiBet VTX20-600 | IRC Tramp | A/B/E/F/R (40 kanałów) | 25/100/200/400/600 mW | oficjalne repo producenta jhemcu/FC-ESC-Firmware |
| TBS Unify Pro32 HV | SmartAudio | A/B/E/F/R (40 kanałów) | 25/100/400/1000 mW | Jackjan4/betaflight-vtx-tables |
| TBS Unify Pro32 Nano 5G8 | SmartAudio | A/B/E/F/R (40 kanałów) | 25/100/400 mW | Jackjan4/betaflight-vtx-tables |
| TBS Unify EVO | SmartAudio | A/B/E/F/R (40 kanałów) | 25/100/400/800 mW | Jackjan4/betaflight-vtx-tables |
| TBS Unify Pro 5G8 HV Race 2 | SmartAudio | A/B/E/F/R (40 kanałów) | 25/100/400 mW | Jackjan4/betaflight-vtx-tables |
| AKK FX3 Ultimate | SmartAudio | A/B/E/F/R (40 kanałów) | 25/200/400/600 mW | Jackjan4/betaflight-vtx-tables |
| Eachine TX805 | SmartAudio | A/B/E/F/R (40 kanałów) | 25/200/600/800 mW | Jackjan4/betaflight-vtx-tables |
| Eachine TX805S | SmartAudio | A/B/E/F/R (40 kanałów) | 25/500/1000/1600 mW | Jackjan4/betaflight-vtx-tables |
| T-Motor FT200 | SmartAudio | A/B/E/F/R (40 kanałów) | 25/50/200/500 mW | Jackjan4/betaflight-vtx-tables |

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
więc żaden model Rush nie jest na razie w indeksie.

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
