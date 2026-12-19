# RT3S OpenGD77 Codeplug (DL9MSR)

Codeplug for a Retevis RT3S running the OpenGD77 firmware, for the Bremen / Oldenburg / Delmenhorst area (Germany).

- Radio firmware: OpenGD77 R20260504 (file `OpenMDUV380.zip`), tested on the RT3S
- `RT3S_OpenGD77.g77` – codeplug file for OpenGD77 CPS (built with CPS R2025.03.23.01)
- `csv/` – the same codeplug as CSV export (OpenGD77 CPS format, `;`-separated)

State: 2026-12-19, written to the radio and verified by read-back.
The APRS home position has been set to 0/0 in this public copy.

> [!IMPORTANT]
> **Before use, change the callsign and DMR ID to your own** (CPS: „DMR ID und Rufzeichen“). The codeplug contains DL9MSR's callsign and DMR ID.
>
> **Vor der Nutzung unbedingt Rufzeichen und DMR-ID auf die eigenen ändern** (CPS: „DMR ID und Rufzeichen“). Im Codeplug stehen Rufzeichen und DMR-ID von DL9MSR.

## Repeaters

| Channel | RX / TX (MHz) | Mode | Notes |
|---|---|---|---|
| DB0BNV DMR / TS1 / Refl 4003 | 438.5125 / 430.9125 | DMR, CC1 | DMR-plus; TS1 TG 1/20/262, TS2 reflector 4003 via TG9 |
| DB0OL DMR / Refl 4003 | 438.375 / 430.775 | DMR, CC1 | DMR-plus; TS2 reflector 4003 (Elbe-Weser) |
| DB0OZ DMR / Refl 4003 | 438.325 / 430.725 | DMR, CC1 | DMR-plus; TS2 reflector 4003 |
| DB0DEL DMR | 439.925 / 430.525 | DMR, CC2 | BrandMeister |
| DB0XN DMR | 438.550 / 430.950 | DMR, CC1 | BrandMeister |
| DB0OZ FM 70cm | 438.825 / 431.225 | FM | |
| DB0WU FM 2m | 145.625 / 145.025 | FM | |
| DB0HFT FM 70cm | 438.875 / 431.275 | FM | TX CTCSS 74.4 |
| DB0OL FM 70cm | 438.650 / 431.050 | FM | TX CTCSS 123.0 |
| DB0OLD FM 2m | 145.6125 / 145.0125 | FM, 12.5 kHz | Oldenburg city repeater, TX CTCSS 123.0 |
| DB0DEL FM 70cm | 439.000 / 431.400 | FM | TX CTCSS 123.0 |
| DB0XN FM 70cm | 438.950 / 431.350 | FM | TX CTCSS 67.0 |
| DB0XN FM 2m | 145.675 / 145.075 | FM | |
| DM0NEY FM 70cm | 439.100 / 431.500 | FM | CTCSS 123.0 |
| DB0NEY FM 2m | 145.650 / 145.050 | FM | CTCSS 123.0 |
| DB0BNV FM 70cm | 438.725 / 431.125 | FM | |

Plus DMR simplex channels (TG99) and FM simplex 145.500 / 145.550.

## Sources

Repeater data checked on 2026-12-19 against BrandMeister API, RadioID repeater API, DARC Distrikt Nordsee and local club pages, 12db.de, dd1go.de and RepeaterBook. Data can change – check before use. No warranty.
