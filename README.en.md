[Polski](README.md) | **English**

# VTX tables for FCbridge

A library of video transmitter (VTX) band and power tables
for the [FCbridge](https://github.com/OZtronic/fcbridge)
module. The FCbridge panel downloads the model index
(`index.json`) from here, and once you pick a model it loads
that model's table into the flight controller over MSP —
the same way the Betaflight configurator does it from a file.

Every table in this repository is **verified** before it is
added (rules below). A table that fails the checks never
enters the index — the firmware never guesses.

## Web app

No need to dig through the files: the same library works as a
web page —
**[oztronic.github.io/vtx-tables](https://oztronic.github.io/vtx-tables/)**.
Pick a model from the list (there is a search box), see the full
table and download the JSON file, ready to load in the
Betaflight configurator.

## Models in the index

**AKK**

- [AKK FX2 Dominator](https://oztronic.github.io/vtx-tables/model/akk-fx2-dominator.html) — SmartAudio · 5 bands · 40 channels · powers 250/500/1000/2000 mW
- [AKK FX3 Ultimate](https://oztronic.github.io/vtx-tables/model/akk-fx3-ultimate.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/400/600 mW
- [AKK Race Ranger 1.6W](https://oztronic.github.io/vtx-tables/model/akk-race-ranger.html) — SmartAudio · 5 bands · 40 channels · powers 200/400/800/1600 mW
- [AKK Ultra Long Range](https://oztronic.github.io/vtx-tables/model/akk-ultra-long-range.html) — SmartAudio · 5 bands · 40 channels · powers 250/500/1000/2000/3000 mW

**Axisflying**

- [Axisflying TERK 5.8G 3W VTX](https://oztronic.github.io/vtx-tables/model/axisflying-terk-5-8g-3w.html) — IRC Tramp · 7 bands · 56 channels · powers 25/400/600/1600/3000 mW

**B-CUBE**

- [B-CUBE VTX800](https://oztronic.github.io/vtx-tables/model/bcube-vtx800.html) — IRC Tramp · 5 bands · 40 channels · powers 25/200/400/800/1600 mW

**BetaFPV**

- [BetaFPV A02 VTX](https://oztronic.github.io/vtx-tables/model/betafpv-a02.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/500/800 mW

**DEC1**

- [DEC1 VTX D1 2.5W](https://oztronic.github.io/vtx-tables/model/dec1-vtx-d1.html) — SmartAudio · 8 bands · 64 channels · powers 25/500/1000/2500 mW

**Eachine**

- [Eachine TX805](https://oztronic.github.io/vtx-tables/model/eachine-tx805.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/600/800 mW
- [Eachine TX805S](https://oztronic.github.io/vtx-tables/model/eachine-tx805s.html) — SmartAudio · 5 bands · 40 channels · powers 25/500/1000/1600 mW

**Foxeer**

- [Foxeer Reaper 3.3G 4W](https://oztronic.github.io/vtx-tables/model/foxeer-reaper-3-3g-4w.html) — IRC Tramp · 5 bands · 40 channels · powers 250/500/1000/2000/4000 mW
- [Foxeer Reaper Extreme 3W V2](https://oztronic.github.io/vtx-tables/model/foxeer-reaper-extreme-3w-v2.html) — IRC Tramp · 8 bands · 64 channels · powers 25/200/500/1500/3000 mW
- [Foxeer Reaper Extreme V2 2.5W 5.8GHz](https://oztronic.github.io/vtx-tables/model/foxeer-reaper-extreme-v2.html) — IRC Tramp · 8 bands · 64 channels · powers 25/200/500/1500/2500 mW
- [Foxeer Reaper Infinity 4.9-6.0G 10W](https://oztronic.github.io/vtx-tables/model/foxeer-reaper-infinity.html) — IRC Tramp · 8 bands · 64 channels · powers 1000/2500/5000/7500/10000 mW
- [Foxeer Reaper Infinity 5W 5.8GHz 40CH](https://oztronic.github.io/vtx-tables/model/foxeer-reaper-infinity-5w.html) — IRC Tramp · 5 bands · 40 channels · powers 50/500/1000/2500/5000 mW
- [Foxeer Reaper Nano V2](https://oztronic.github.io/vtx-tables/model/foxeer-reaper-nano-v2.html) — IRC Tramp · 8 bands · 64 channels · powers 25/100/200/350 mW

**FT Systems**

- [FT VTX 1.2GHz 4W](https://oztronic.github.io/vtx-tables/model/ft-vtx-1-2g-4w.html) — IRC Tramp · 2 bands · 16 channels · powers 25/2000/4000 mW
- [FT VTX 3.3GHz 4W](https://oztronic.github.io/vtx-tables/model/ft-vtx-3-3g-4w.html) — IRC Tramp · 2 bands · 16 channels · powers 0/25/2000/4000 mW
- [FT VTX 4.8–7.2GHz 4W 176CH](https://oztronic.github.io/vtx-tables/model/ft-vtx-4-8-7-2g-4w.html) — IRC Tramp · 8 bands · 64 channels · powers 25/2000/4000 mW
- [FT VTX 5.8GHz 4W 96CH](https://oztronic.github.io/vtx-tables/model/ft-vtx-5-8g-4w-96ch.html) — IRC Tramp · 6 bands · 48 channels · powers 25/2000/4000 mW
- [FT VTX 7.2GHz 5W 64CH](https://oztronic.github.io/vtx-tables/model/ft-vtx-7-2g-5w.html) — IRC Tramp · 8 bands · 64 channels · powers 25/2500/5000 mW

**GEPRC**

- [GEPRC MATEN 1.2G 2W VTX](https://oztronic.github.io/vtx-tables/model/geprc-maten-1-2g-2w.html) — IRC Tramp · 1 bands · 8 channels · powers 25/400/800/2000 mW
- [GEPRC MATEN 1.2G 5W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-1-2g-5w-pro.html) — IRC Tramp · 2 bands · 16 channels · powers 25/400/800/5000 mW
- [GEPRC MATEN 3.3G 5W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-3-3g-5w-pro.html) — IRC Tramp · 6 bands · 48 channels · powers 25/200/1600/5000 mW
- [GEPRC MATEN 5.8G 10W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-10w-pro.html) — IRC Tramp · 8 bands · 64 channels · powers 25/2500/5000/10000 mW
- [GEPRC MATEN 5.8G 2.5W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-5-8g-2-5w-pro.html) — IRC Tramp · 8 bands · 64 channels · powers 25/200/600/1600/2500 mW
- [GEPRC MATEN 5.8G 3W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-5-8g-3w-pro.html) — IRC Tramp · 8 bands · 64 channels · powers 25/200/600/1600/MAX mW
- [GEPRC MATEN 5.8G 3W VTX PRO V2](https://oztronic.github.io/vtx-tables/model/geprc-maten-5-8g-3w-pro-v2.html) — IRC Tramp · 8 bands · 64 channels · powers 25/200/600/1600/MAX mW
- [GEPRC MATEN 5.8G 4W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-5-8g-4w-pro.html) — IRC Tramp · 8 bands · 64 channels · powers 25/200/1600/MAX mW
- [GEPRC MATEN 5.8G 5W VTX PRO](https://oztronic.github.io/vtx-tables/model/geprc-maten-5-8g-5w-pro.html) — IRC Tramp · 8 bands · 64 channels · powers 300/600/1600/3000/5000 mW

**Happymodel**

- [Happymodel OVX306](https://oztronic.github.io/vtx-tables/model/happymodel-ovx306.html) — SmartAudio · 6 bands · 48 channels · powers 0/RCE/25/100/400 mW

**HGLRC**

- [Zeus VTX 800mW](https://oztronic.github.io/vtx-tables/model/hglrc-zeus-vtx-800mw.html) — IRC Tramp · 5 bands · 40 channels · powers 25/100/200/400/800 mW

**iFlight**

- [iFlight BLITZ 5.8G 1.6W VTX](https://oztronic.github.io/vtx-tables/model/iflight-blitz-5-8g-1-6w.html) — IRC Tramp · 5 bands · 40 channels · powers 25/400/800/1600 mW
- [iFlight BLITZ Whoop 1.6W VTX](https://oztronic.github.io/vtx-tables/model/iflight-blitz-whoop-1-6w.html) — IRC Tramp · 6 bands · 48 channels · powers 25/400/800/1600 mW
- [iFlight BLITZ Whoop 5.8G 2.5W VTX](https://oztronic.github.io/vtx-tables/model/iflight-blitz-whoop-5-8g-2-5w.html) — IRC Tramp · 5 bands · 40 channels · powers 25/400/1000/2500 mW
- [iFlight Borg Race 5.8G 200mW](https://oztronic.github.io/vtx-tables/model/iflight-borg-race.html) — IRC Tramp · 2 bands · 16 channels · powers 25/100/200 mW
- [iFlight SucceX Force](https://oztronic.github.io/vtx-tables/model/iflight-succex-force.html) — IRC Tramp · 5 bands · 40 channels · powers 25/100/400/800 mW

**ImmersionRC**

- [ImmersionRC Tramp HV](https://oztronic.github.io/vtx-tables/model/immersionrc-tramp-hv.html) — IRC Tramp · 5 bands · 40 channels · powers 25/100/200/400/600 mW

**Jaribel**

- [Jaribel 4.9G VTX 1600](https://oztronic.github.io/vtx-tables/model/jaribel-4-9g-1600.html) — IRC Tramp · 1 bands · 8 channels · powers 25/400/800/1600 mW

**JHEMCU**

- [JHEMCU RuiBet Tran-3016W](https://oztronic.github.io/vtx-tables/model/jhemcu-tran-3016w.html) — IRC Tramp · 5 bands · 40 channels · powers 25/200/400/800/MAX mW
- [JHEMCU RuiBet VTX20-600](https://oztronic.github.io/vtx-tables/model/jhemcu-vtx20-600.html) — IRC Tramp · 5 bands · 40 channels · powers 25/100/200/400/600 mW
- [JHEMCU VTX16-400](https://oztronic.github.io/vtx-tables/model/jhemcu-vtx16-400.html) — IRC Tramp · 5 bands · 40 channels · powers 25/100/200/300/400 mW
- [JHEMCU VTX2W5 5.8G 2500mW](https://oztronic.github.io/vtx-tables/model/jhemcu-vtx2w5-2500mw.html) — IRC Tramp · 5 bands · 40 channels · powers 25/400/800/1500/2500 mW
- [JHEMCU VTX30-800](https://oztronic.github.io/vtx-tables/model/jhemcu-vtx30-800.html) — IRC Tramp · 5 bands · 40 channels · powers 25/100/200/400/800 mW

**Matek**

- [Matek VTX-1G3SE](https://oztronic.github.io/vtx-tables/model/matek-vtx-1g3se.html) — IRC Tramp · 2 bands · 16 channels · powers 25/200/800 mW

**Peak**

- [Peak THOR T35 3W](https://oztronic.github.io/vtx-tables/model/peak-thor-t35.html) — SmartAudio · 8 bands · 64 channels · powers 25/200/500/1000/3000 mW
- [Peak THOR T78 3W](https://oztronic.github.io/vtx-tables/model/peak-thor-t78.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/500/1000/3000 mW

**RDQ (RaceDayQuads)**

- [RDQ Mach 3](https://oztronic.github.io/vtx-tables/model/rdq-mach3.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/600/1000 mW

**RushFPV**

- [Rush Max Solo XBAND 4.9G](https://oztronic.github.io/vtx-tables/model/rush-max-solo-xband.html) — IRC Tramp · 1 bands · 8 channels · powers 25/500/1000/2500 mW
- [Rush Max Solo 5.8G](https://oztronic.github.io/vtx-tables/model/rush-max-solo-5-8g.html) — SmartAudio · 6 bands · 48 channels · powers 25/500/1000/2500 mW
- [Rush Tank II Ultimate](https://oztronic.github.io/vtx-tables/model/rush-tank-ii-ultimate.html) — SmartAudio · 6 bands · 48 channels · powers 25/200/500/800 mW
- [Rush Tank Mini](https://oztronic.github.io/vtx-tables/model/rush-tank-mini.html) — SmartAudio · 6 bands · 48 channels · powers 25/200/500/800 mW
- [Rush Tank Plus](https://oztronic.github.io/vtx-tables/model/rush-tank-plus.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/500/800 mW
- [Rush Tank Solo](https://oztronic.github.io/vtx-tables/model/rush-tank-solo.html) — SmartAudio · 6 bands · 48 channels · powers 25/400/800/MAX mW
- [Rush Tank Ultimate Mini](https://oztronic.github.io/vtx-tables/model/rush-tank-ultimate-mini.html) — SmartAudio · 6 bands · 48 channels · powers 25/200/500/800 mW
- [Rush Tiny Tank](https://oztronic.github.io/vtx-tables/model/rush-tiny-tank.html) — SmartAudio · 5 bands · 40 channels · powers 25/100/200/350 mW
- [RushFPV 5.8/4.9GHz Dual-Band 2.5W](https://oztronic.github.io/vtx-tables/model/rush-dual-band-2-5w.html) — IRC Tramp · 7 bands · 56 channels · powers 25/200/1000/2500 mW
- [RushFPV 1.3GHz 4W VTX V2](https://oztronic.github.io/vtx-tables/model/rush-1-3g-4w-v2.html) — IRC Tramp · 2 bands · 16 channels · powers 25/200/1000/4000 mW
- [RushFPV 3.3GHz 2W VTX (BAND-A)](https://oztronic.github.io/vtx-tables/model/rush-3-3g-2w.html) — IRC Tramp · 1 bands · 8 channels · powers 25/200/1000/2000 mW
- [RushFPV 3.3GHz 4W VTX](https://oztronic.github.io/vtx-tables/model/rush-3-3g-4w.html) — IRC Tramp · 2 bands · 16 channels · powers 25/200/1000/4000 mW

**Skyzone**

- [Skyzone VT1225](https://oztronic.github.io/vtx-tables/model/skyzone-vt1225.html) — IRC Tramp · 2 bands · 16 channels · powers 25/800/1600/2500 mW

**SpeedyBee**

- [SpeedyBee TX1600 Ultra](https://oztronic.github.io/vtx-tables/model/speedybee-tx1600-ultra.html) — IRC Tramp · 6 bands · 48 channels · powers 25/200/800/MAX mW
- [SpeedyBee TX800](https://oztronic.github.io/vtx-tables/model/speedybee-tx800.html) — IRC Tramp · 5 bands · 40 channels · powers 25/200/400/800 mW

**T-Motor**

- [T-Motor FT200](https://oztronic.github.io/vtx-tables/model/t-motor-ft200.html) — SmartAudio · 5 bands · 40 channels · powers 25/50/200/500 mW

**TBS Team Blacksheep**

- [TBS Unify EVO (rewizja producenta v1.1)](https://oztronic.github.io/vtx-tables/model/tbs-unify-evo-v11.html) — SmartAudio · 6 bands · 48 channels · powers 25/100/500/800 mW
- [TBS Unify EVO (starsza rewizja)](https://oztronic.github.io/vtx-tables/model/tbs-unify-evo.html) — SmartAudio · 5 bands · 40 channels · powers 25/100/400/800 mW
- [TBS Unify Pro 5G8 HV](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro-5g8-hv.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/500/800 mW
- [TBS Unify Pro 5G8 HV Race 2](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro-5g8-hv-race2.html) — SmartAudio · 5 bands · 40 channels · powers 25/100/400 mW
- [TBS Unify Pro 5G8 V3](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro-5g8-v3.html) — SmartAudio · 5 bands · 40 channels · powers 25/200/500/800 mW
- [TBS Unify Pro32 DP](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-dp.html) — SmartAudio · 6 bands · 48 channels · powers 10/25/100/200/400/500/999/3k mW
- [TBS Unify Pro32 HV (rewizja producenta v1.1)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-hv-v11.html) — SmartAudio · 6 bands · 48 channels · powers 25/100/400/1000 mW
- [TBS Unify Pro32 HV (starsza rewizja)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-hv.html) — SmartAudio · 5 bands · 40 channels · powers 25/100/400/1000 mW
- [TBS Unify Pro32 Nano 5G8 (rewizja producenta v1.1)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-nano-v11.html) — SmartAudio · 6 bands · 48 channels · powers 25/100/400/MAX mW
- [TBS Unify Pro32 Nano 5G8 (starsza rewizja)](https://oztronic.github.io/vtx-tables/model/tbs-unify-pro32-nano.html) — SmartAudio · 5 bands · 40 channels · powers 25/100/400 mW


All tables verified on 2026-12-28.
Update 2027-01-01: 14 models added, each verified against two
independent sources (the vtx-tables.vercel.app table cross-checked
with the manufacturer’s file, manual or product page).
Update 2027-01-01 (market round): 17 models added, each verified against
two independent sources (the manufacturer’s file, manual or product
page cross-checked with an independent publication of the table).

## How verification works

A table enters the index only after passing these checks:

- valid JSON in the Betaflight format (`vtx_table`:
  `bands_list`, `powerlevels_list`),
- every frequency within 5300–6000 MHz,
- bands A/B/E/F/R matching the canonical frequency grids
  (reference point: the official JHEMCU manufacturer table),
- power levels increasing, each within 1–5000 mW.

Tables that fail are **not fixed by hand** — they are
rejected back to the source. Example from the first
verification round: the whole Rush Tank family had a typo
in the source (band B, channel 5: 5999 MHz instead of the
canonical 5809 MHz), so the Rush models entered the index
only later, after verification from clean sources (the
manufacturer's manual and the official Betaflight preset).

Format note: in SmartAudio tables the `value` field is the
level index (SA 2.0) or dBm (SA 2.1) — the real power in mW
is in the `label`. In IRC Tramp tables `value` = mW.

## Regional variants (FCC / LBT)

Some transmitters come in two versions:

- **FCC** — the American version: all channels and power
  levels unlocked.
- **LBT** — the European version: the transmitter first
  checks whether the channel is free and only then
  transmits; some channels and power levels may be blocked
  by regulation.

The index can hold separate variant files per model
(`file_fcc`, `file_lbt`); the panel then shows a region
choice. The panel choice **does not change your
transmitter** — the table must match the version you
actually have in the quad.

At launch, every model in the index has a single global
variant. Regional variants will be added only after full
verification from a clean source: the -fcc/-eu files found
online had, among other things, zeroed channels that should
be unlocked in the FCC version — such tables are rejected
just like faulty ones.

## Your model is missing?

Report it in
[Issues](https://github.com/OZtronic/vtx-tables/issues)
or as a comment on the
[FPV-TAXI](https://www.youtube.com/@FPV-TAXI) channel —
we will add the model after verifying its table from two
independent sources. Until then, load the table manually
in Betaflight.

## License

© 2026 OZtronic. The tables come from the sources listed
with each model (manufacturer repositories and the
betaflight-vtx-tables project) and are collected here
solely as configuration data for FCbridge users.
