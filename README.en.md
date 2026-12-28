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

| Model (name from the case) | Protocol | Bands | Powers | Source |
|---|---|---|---|---|
| JHEMCU RuiBet VTX20-600 | IRC Tramp | A/B/E/F/R (40 channels) | 25/100/200/400/600 mW | official manufacturer repo jhemcu/FC-ESC-Firmware |
| TBS Unify Pro32 HV | SmartAudio | A/B/E/F/R (40 channels) | 25/100/400/1000 mW | Jackjan4/betaflight-vtx-tables |
| TBS Unify Pro32 Nano 5G8 | SmartAudio | A/B/E/F/R (40 channels) | 25/100/400 mW | Jackjan4/betaflight-vtx-tables |
| TBS Unify EVO | SmartAudio | A/B/E/F/R (40 channels) | 25/100/400/800 mW | Jackjan4/betaflight-vtx-tables |
| TBS Unify Pro 5G8 HV Race 2 | SmartAudio | A/B/E/F/R (40 channels) | 25/100/400 mW | Jackjan4/betaflight-vtx-tables |
| AKK FX3 Ultimate | SmartAudio | A/B/E/F/R (40 channels) | 25/200/400/600 mW | Jackjan4/betaflight-vtx-tables |
| Eachine TX805 | SmartAudio | A/B/E/F/R (40 channels) | 25/200/600/800 mW | Jackjan4/betaflight-vtx-tables |
| Eachine TX805S | SmartAudio | A/B/E/F/R (40 channels) | 25/500/1000/1600 mW | Jackjan4/betaflight-vtx-tables |
| T-Motor FT200 | SmartAudio | A/B/E/F/R (40 channels) | 25/50/200/500 mW | Jackjan4/betaflight-vtx-tables |

All tables verified on 2026-12-28.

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
canonical 5809 MHz), so no Rush model is in the index yet.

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
