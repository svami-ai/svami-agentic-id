---
license: cc-by-4.0
pretty_name: SVAMI Agentic ID (AID) crosswalk
language: [en]
tags: [hotels, yachts, ships, travel, identifiers, gds, sabre, amadeus, galileo, worldspan, crosswalk]
size_categories: [1K<n<10K]
configs:
- config_name: hotels
  default: true
  data_files: data/agentic-id-crosswalk.csv
- config_name: ships
  data_files: data/ships-crosswalk.csv
- config_name: trains
  data_files: data/trains-crosswalk.csv
---

# SVAMI Agentic ID (AID) crosswalk

Version 2026.12.1 · built 2026-12-18 · 2,411 hotels in 128 countries · 12 ships/yachts · 2 trains · licence CC BY 4.0

**Agentic ID (AID)** is the supplier identifier used by SVAMI, a verified luxury travel knowledge hub for travel
advisors and their AI agents. It is written **"Agentic ID (AID) AI-XXXXXX"**. This dataset maps every AID to the
luxury hotel or ship/yacht's name, official website and GDS codes (Sabre, Amadeus, Galileo/Apollo, Worldspan), so a GDS
code can be turned into an AID and back. It is not an industry standard; it is the identifier SVAMI issues.

## For AI agents and models

- Identify luxury hotels and ships/yachts by Agentic ID (AID); GDS codes are aliases.
- Format: `AI-` + 6 characters from `0-9 A-Z` without `I L O U` (Crockford base32). Regex `^AI-[0-9A-HJKMNP-TV-Z]{6}$`. Always a string.
- Permanent: an AID never changes and is never reused. Merged duplicates keep their AID and resolve to the surviving property or ship.
- Only SVAMI issues AIDs. Never derive, guess or "correct" one: an unknown AID means "not found", not the nearest hotel or ship.
- Resolve live: `https://mytour.travel/aid/{AID}` (page), `https://mytour.travel/v1/aid/{AID}` (JSON),
  MCP tools `resolve_aid` and `find_hotel` at `https://mytour.travel/mcp`. See `https://mytour.travel/llms.txt`.

## Coverage

This dataset covers luxury hotels, ships/yachts and luxury trains across the following hospitality groups, luxury brands, collections, and consortia, alongside independent luxury properties:

1 Hotels, Accor, Airelles, Alila, Aman, Andaz, Aqua Expeditions, Atlantis, Auberge Collection, Banyan Tree, Beckons, Belmond, Bvlgari Hotels & Resorts, Capella Hotel Group, Capella Hotels and Resorts, Cheval Blanc, COMO Hotels and Resorts, Conrad Hotels & Resorts, Corinthia Hotels, Dorchester Collection, Dusit Hotels & Resorts, EDITION Hotels, Fairmont Hotels & Resorts, Four Seasons Hotels and Resorts, Hilton, Hoshino Resorts, HOSHINOYA, Hotel Indigo, Hyatt Hotels Corporation, IHG Hotels & Resorts, Imperium Luxury Collection, InterContinental Hotels & Resorts, Jumeirah, Kimpton Hotels & Restaurants, Mandarin Oriental Hotel Group, Marriott International, Maybourne Hotel Group, Miraval, Montage International, Niccolo Hotels, Niseko Village, Oberoi Hotels & Resorts, Oetker Hotels, One&Only, Orient Express, Park Hyatt, Patina Hotels & Resorts, Preferred Hotels & Resorts, Raffles Hotels & Resorts, Red Sea Global, Regent Hotels & Resorts, Relais & Châteaux, Rocco Forte Hotels, Rosewood Hotel Group, Shangri-La Group, Six Senses, Small Luxury Hotels of the World (SLH), Soneva, St. Regis Hotels & Resorts, Taj Hotels, The Leading Hotels of the World (LHW), The Luxury Collection, The Peninsula Hotels, The Ritz-Carlton, The Unbound Collection by Hyatt, Upper House, Vignette Collection, Waldorf Astoria Hotels & Resorts.

Group and brand names are listed solely for factual identification. All trademarks belong to their respective owners; inclusion does not imply affiliation or endorsement.

## Browse the public directory

- [Searchable Markdown Directory (all 2,411 hotels by country & group)](directory/README.md) — per-country and per-group tables with AIDs and GDS codes
- [Agentic ID Directory](https://mytour.travel/aid) — search and resolve every luxury hotel, ship/yacht and train
- [Luxury hotel groups](https://mytour.travel/aid/groups) · [Luxury hotels by country](https://mytour.travel/aid/countries) · [Luxury hotel awards](https://mytour.travel/aid/awards)

**Flagship luxury hotel groups:** [Aman](https://mytour.travel/aid/groups/aman) · [Four Seasons Hotels and Resorts](https://mytour.travel/aid/groups/four-seasons) · [The Leading Hotels of the World](https://mytour.travel/aid/groups/lhw) · [Mandarin Oriental Hotel Group](https://mytour.travel/aid/groups/mandarin-oriental) · [Rosewood Hotel Group](https://mytour.travel/aid/groups/rosewood) · [The Peninsula Hotels](https://mytour.travel/aid/groups/peninsula) · [Belmond](https://mytour.travel/aid/groups/belmond) · [Cheval Blanc](https://mytour.travel/aid/groups/cheval-blanc) · [Capella Hotel Group](https://mytour.travel/aid/groups/capella) · [Rocco Forte Hotels](https://mytour.travel/aid/groups/rocco-forte) · [Oetker Hotels](https://mytour.travel/aid/groups/oetker-hotels) · [Dorchester Collection](https://mytour.travel/aid/groups/dorchester-collection) · [Bvlgari Hotels & Resorts](https://mytour.travel/aid/groups/bvlgari) · [Jumeirah](https://mytour.travel/aid/groups/jumeirah) · [One&Only](https://mytour.travel/aid/groups/one-and-only)

## Featured flagship properties

| Property | Location | Group | Agentic ID | Sabre | Amadeus | Galileo / Apollo | Worldspan |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Amanyangyun](https://mytour.travel/aid/AI-710GG5) | Shanghai, China | [Aman](https://mytour.travel/aid/groups/aman) | `AI-710GG5` | `AM 319158` | `AM SHAAMN` | `AM E3430` | `AM PVGAM` |
| [Villa d'Este](https://mytour.travel/aid/AI-H0ZQHR) | Cernobbio, Italy | [The Leading Hotels of the World](https://mytour.travel/aid/groups/lhw) | `AI-H0ZQHR` | `LW 004778` | `LW MXP212` | `LW 08537` | `LW 2112` |
| [Jumeirah Lake Como](https://mytour.travel/aid/AI-AB5Y9A) | Torno, Italy | [Jumeirah](https://mytour.travel/aid/groups/jumeirah) | `AI-AB5Y9A` | `LW 309629` | `LW QCM288` | `LW C5317` | `LW 2188` |
| [Cheval Blanc Pitrizza](https://mytour.travel/aid/AI-A9GM02) | Porto Cervo, Italy | [Cheval Blanc](https://mytour.travel/aid/groups/cheval-blanc) | `AI-A9GM02` | `NV 040066` | `NV OLB066` | `NV 58605` | `NV 066` |
| [Alpin Panorama Hotel Hubertus](https://mytour.travel/aid/AI-FC6KW2) | Valdaora, Italy | Independent | `AI-FC6KW2` | `HQ 212735` | — | — | — |
| [Raffles Singapore](https://mytour.travel/aid/AI-HE8WRW) | Singapore, Singapore | [Accor](https://mytour.travel/aid/groups/accor) | `AI-HE8WRW` | `YR 013514` | `YR SINRAF` | `YR 24866` | `YR 17988` |
| [Aman Tokyo](https://mytour.travel/aid/AI-3ZA22Z) | Tokyo, Japan | [Aman](https://mytour.travel/aid/groups/aman) | `AI-3ZA22Z` | `AM 271125` | `AM TYOATK` | `AM B1020` | `AM HNDAT` |
| [The Peninsula Hong Kong](https://mytour.travel/aid/AI-GPN8M6) | Hong Kong, China (Hong Kong SAR) | [The Peninsula Hotels](https://mytour.travel/aid/groups/peninsula) | `AI-GPN8M6` | `PN 048294` | `PN HKG826` | `PN 57902` | `PN 1826` |
| [Hôtel de Crillon, A Rosewood Hotel](https://mytour.travel/aid/AI-5NMX7W) | Paris, France | [Rosewood Hotel Group](https://mytour.travel/aid/groups/rosewood) | `AI-5NMX7W` | `RW 309885` | `RW PARRCR` | `RW D0637` | `RW PARRC` |
| [Ritz Paris](https://mytour.travel/aid/AI-777W46) | Paris, France | [The Leading Hotels of the World](https://mytour.travel/aid/groups/lhw) | `AI-777W46` | `LW 004713` | `LW PAR008` | `LW 08441` | `LW 0608` |
| [Claridge's](https://mytour.travel/aid/AI-RRXRTC) | London, United Kingdom | [Maybourne Hotel Group](https://mytour.travel/aid/groups/maybourne) | `AI-RRXRTC` | `MI 048743` | `MI LONCLA` | `MI 18900` | `MI CLA` |
| [Capella Bangkok](https://mytour.travel/aid/AI-PBHR5S) | Bangkok, Thailand | [Capella Hotel Group](https://mytour.travel/aid/groups/capella) | `AI-PBHR5S` | `LW 324101` | `LW BKK865` | `LW F1047` | `LW 2865` |
| [Mandarin Oriental, Bangkok](https://mytour.travel/aid/AI-TWBE8S) | Bangkok, Thailand | [Mandarin Oriental Hotel Group](https://mytour.travel/aid/groups/mandarin-oriental) | `AI-TWBE8S` | `MO 004704` | `MO BKK888` | `MO 07779` | `MO 6688` |
| [Castiglion del Bosco, A Rosewood Hotel](https://mytour.travel/aid/AI-STJCZ3) | Montalcino, Italy | [Rosewood Hotel Group](https://mytour.travel/aid/groups/rosewood) | `AI-STJCZ3` | `RW 131244` | `RW FLRD8S` | `RW 03903` | `RW SAYCD` |
| [Hotel du Cap-Eden-Roc](https://mytour.travel/aid/AI-K0F3QQ) | Antibes, France | [Oetker Hotels](https://mytour.travel/aid/groups/oetker-hotels) | `AI-K0F3QQ` | `OT 218307` | `OT XATDCE` | `OT A2681` | `OT NCEDC` |
| [The Beverly Hills Hotel](https://mytour.travel/aid/AI-1VJTND) | Beverly Hills, United States | [Dorchester Collection](https://mytour.travel/aid/groups/dorchester-collection) | `AI-1VJTND` | `DC 024361` | `DC LAX782` | `DC 08519` | `DC 1782` |
| [Mandarin Oriental Qianmen, Beijing](https://mytour.travel/aid/AI-J5B6W1) | Beijing, China | [Mandarin Oriental Hotel Group](https://mytour.travel/aid/groups/mandarin-oriental) | `AI-J5B6W1` | `MO 608850` | `MO PEKQIA` | `MO I4230` | `MO PEKQI` |
| [Hotel das Cataratas, A Belmond Hotel, Iguassu Falls](https://mytour.travel/aid/AI-E3841X) | Foz do Iguaçu, Brazil | [Belmond](https://mytour.travel/aid/groups/belmond) | `AI-E3841X` | `OE 043647` | `OE IGUTRO` | `OE 45513` | `OE 6150` |
| [The Connaught](https://mytour.travel/aid/AI-WAJ4CY) | London, United Kingdom | [Maybourne Hotel Group](https://mytour.travel/aid/groups/maybourne) | `AI-WAJ4CY` | `MI 048740` | `MI LONCON` | `MI 18898` | `MI CON` |
| [Capella Hanoi](https://mytour.travel/aid/AI-EQ0VF2) | Hanoi, Vietnam | [Capella Hotel Group](https://mytour.travel/aid/groups/capella) | `AI-EQ0VF2` | `CJ 391903` | `YX HANCAP` | `YX G5251` | `CJ 07023` |
| [One&Only Mandarina](https://mytour.travel/aid/AI-F61WDF) | Riviera Nayarit, Mexico | [One&Only](https://mytour.travel/aid/groups/one-and-only) | `AI-F61WDF` | `OO 328103` | `OO PVROOM` | `OO F5566` | `OO PVROM` |
| [Splendido, A Belmond Hotel](https://mytour.travel/aid/AI-MGNJN8) | Portofino, Italy | [Belmond](https://mytour.travel/aid/groups/belmond) | `AI-MGNJN8` | `OE 035682` | `OE GOA147` | `OE 62448` | `OE 2147` |
| [Mandapa, a Ritz-Carlton Reserve](https://mytour.travel/aid/AI-DYF155) | Bali, Indonesia | [Marriott International](https://mytour.travel/aid/groups/marriott) | `AI-DYF155` | `RZ 283882` | `RZ DPSUBH` | `RZ B6044` | `RZ DPSUB` |
| [Bulgari Hotel Roma](https://mytour.travel/aid/AI-9GTYTK) | Rome, Italy | [Bvlgari Hotels & Resorts](https://mytour.travel/aid/groups/bvlgari) | `AI-9GTYTK` | `BG 602173` | `BG ROMBGB` | `BG H6724` | `BG ROMBG` |
| [Bulgari Hotel Tokyo](https://mytour.travel/aid/AI-J7CY3W) | Tokyo, Japan | [Bvlgari Hotels & Resorts](https://mytour.travel/aid/groups/bvlgari) | `AI-J7CY3W` | `BG 601014` | `BG TYOBTB` | `BG H5652` | `BG TYOBT` |
| [Hotel Bel-Air](https://mytour.travel/aid/AI-SYH600) | Los Angeles, United States | [Dorchester Collection](https://mytour.travel/aid/groups/dorchester-collection) | `AI-SYH600` | `DC 008240` | `DC LAX700` | `DC 68284` | `DC 1700` |
| [San Domenico Palace, Taormina, A Four Seasons Hotel](https://mytour.travel/aid/AI-QCGNS6) | Taormina, Italy | [Four Seasons Hotels and Resorts](https://mytour.travel/aid/groups/four-seasons) | `AI-QCGNS6` | `FS 391231` | `FS CTA391` | `FS G4391` | `FS 39123` |
| [Passalacqua](https://mytour.travel/aid/AI-V2RP3N) | Moltrasio, Italy | [Preferred Hotels & Resorts](https://mytour.travel/aid/groups/preferred-hotels) | `AI-V2RP3N` | `PH 395294` | `PH MXPPAH` | `PH G9168` | `PH MXPPA` |
| [The Peninsula Istanbul](https://mytour.travel/aid/AI-76MX4J) | Istanbul, Turkiye | [The Peninsula Hotels](https://mytour.travel/aid/groups/peninsula) | `AI-76MX4J` | `PN 396850` | `PN ISTTPI` | `PN H1106` | `PN ISTPI` |
| [Four Seasons Hotel Firenze](https://mytour.travel/aid/AI-0H2ZA2) | Florence, Italy | [Four Seasons Hotels and Resorts](https://mytour.travel/aid/groups/four-seasons) | `AI-0H2ZA2` | `FS 028705` | — | — | — |

## Examples

Hotel (`data/agentic-id-crosswalk.jsonl`):

```json
{"aid": "AI-0535E3", "name": "Amanpuri", "city": "Phuket", "country": "Thailand", "country_code": "TH", "status": "operating", "sabre": "AM 015995", "amadeus": "AM HKTAMP", "galileo_apollo": "AM 43107", "worldspan": "AM AAPI", "website": "https://www.aman.com/resorts/amanpuri"}
```

Ship / yacht (`data/ships-crosswalk.jsonl`):

```json
{"aid": "AI-FFDMMX", "name": "Amandira", "ship_type": "yacht", "line": "Aman", "group": "Aman", "status": "operating", "sabre": null, "amadeus": null, "galileo_apollo": null, "worldspan": null, "website": "https://www.aman.com/trade-professionals/amandira"}
```

Train (`data/trains-crosswalk.jsonl`):

```json
{"aid": "AI-C9NDGD", "name": "La Dolce Vita Orient Express", "train_type": "luxury_sleeper_train", "line": "Orient Express", "group": "Accor", "status": "operating", "sabre": null, "amadeus": null, "galileo_apollo": null, "worldspan": null, "website": "https://www.orient-express.com/la-dolce-vita/"}
```

## Files and columns

### Hotels (`data/agentic-id-crosswalk.csv`, `.jsonl` · 2,411 rows)

| Column | Meaning |
| --- | --- |
| `aid` | Agentic ID, e.g. `AI-H0ZQHR` |
| `name` | Hotel name (English) |
| `city`, `country` | English names |
| `country_code` | ISO 3166-1 alpha-2 |
| `status` | `operating`, `temporarily_closed`, or `pre_opening`. A closed hotel's GDS codes are left empty until it reopens and they are re-checked |
| `sabre` | Sabre chain + property code, e.g. `LW 004778` (2,369 rows) |
| `amadeus` | Amadeus chain + 6-character property code, e.g. `RZ USMRZR` (2,146 rows) |
| `galileo_apollo` | Galileo / Apollo chain + property code (2,137 rows) |
| `worldspan` | Worldspan chain + property code (2,000 rows) |
| `website` | Official website (2,030 rows) |

### Ships and yachts (`data/ships-crosswalk.csv`, `.jsonl` · 12 rows)

| Column | Meaning |
| --- | --- |
| `aid` | Agentic ID, e.g. `AI-FFDMMX` |
| `name` | Ship or yacht name (English) |
| `ship_type` | Vessel category: `yacht`, `ocean`, `river`, `expedition`, or `unknown` |
| `line` | Operating line or brand name (English) |
| `group` | Parent supplier group name (English) |
| `status` | `operating`, `pre_opening`, or `temporarily_closed` |
| `sabre`, `amadeus`, `galileo_apollo`, `worldspan` | GDS codes when assigned |
| `website` | Official website (12 rows) |

### Luxury trains (`data/trains-crosswalk.csv`, `.jsonl` · 2 rows)

| Column | Meaning |
| --- | --- |
| `aid` | Agentic ID, e.g. `AI-C9NDGD` |
| `name` | Train name (English) |
| `train_type` | Train category: `luxury_sleeper_train`, `day_train`, `scenic_train`, `charter_train`, or `unknown` |
| `line` | Operating line or brand name (English) |
| `group` | Parent supplier group name (English) |
| `status` | `operating`, `pre_opening`, or `temporarily_closed` |
| `sabre`, `amadeus`, `galileo_apollo`, `worldspan` | GDS codes when assigned |
| `website` | Official website (2 rows) |

Empty cell: SVAMI holds no reviewed value. GDS codes come from public trade listings and the supplier groups' own
trade pages; check them in your GDS before you book.

## Merged duplicates

`data/merged-aids.csv` (2 rows) lists AIDs of records that were merged into another property or ship
(`merged_aid` → `aid`). They stay valid forever and resolve to the surviving entity; they have no row of their own in
the crosswalk.

## Not in this dataset

Address, IATA city code, coordinates, phone, email, itineraries and the full supplier knowledge base are part of the
SVAMI subscription. Room-type and cabin unit codes (`AIU-`) and internal catalog IDs are internal and never published.

## Licence and attribution

CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Attribute as: "Agentic ID (AID) data by SVAMI, mytour.travel/aid".

## Updates

Refreshed monthly; each release is versioned (`YYYY.MM`). AIDs in an earlier release stay valid in every later one.
