# ITMY — 74-City Iran EnergyPlus Weather (EPW) Climate Dataset

Curated open-access archive (`epw.zip`) of **EnergyPlus Weather (`.epw`)** climatic files covering **74 synoptic stations across Iran**, originally sourced from the **Iran Road, Housing and Urban Development Research Center (BHRC)**.

Designed for reliable worldwide access by researchers, architects, and building energy modelers using **EnergyPlus**, **Ladybug Tools / Honeybee**, **DesignBuilder**, **IES VE**, and **OpenStudio**—including international users who cannot directly access the BHRC portal.

---

> ### Searchable 74-City Climate Directory & Online EPW Analyzer (Free & Private)
> - **[Browse All 74 Iranian EPW Stations (EN + فارسی Search, WMO, GHI, HDD/CDD, CSV Export) →](https://hamedsangin.cv/tools/iran-epw/)**
> - **[Launch Online EPW Weather File Analyzer (Drop Any `.epw` in Browser) →](https://hamedsangin.cv/tools/epw-analyzer/)**
> *(Zero install · 100% client-side · Monthly Temperature, GHI/DNI Solar, 16-Sector Wind Rose & ASHRAE 55)*

---

## Featured City EPW Profiles & 12-Month Climate Data

Inspect verified 12-month dry-bulb temperature envelopes, solar irradiation (GHI/DNI), Heating/Cooling Degree Days (HDD18 / CDD22), and passive building design profiles directly in your browser:

| City (EN / فارسی) | WMO ID | Mean Temp | Annual GHI | HDD18 / CDD22 | Full 12-Month EPW Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Mashhad** (مشهد) | `40745` | 15.6 °C | 1,760 kWh/m² | 2,124 / 683 | [Mashhad EPW & Climate Data →](https://hamedsangin.cv/epw/mashhad/) |
| **Tehran** (تهران) | `40754` | 18.4 °C | 1,812 kWh/m² | 1,611 / 1,071 | [Tehran EPW & Climate Data →](https://hamedsangin.cv/epw/tehran/) |
| **Isfahan / Esfahan** (اصفهان) | `40800` | 17.5 °C | 1,983 kWh/m² | 1,794 / 968 | [Isfahan EPW & Climate Data →](https://hamedsangin.cv/epw/isfahan/) |
| **Shiraz** (شیراز) | `40848` | 18.6 °C | 2,027 kWh/m² | 1,529 / 1,080 | [Shiraz EPW & Climate Data →](https://hamedsangin.cv/epw/shiraz/) |
| **Tabriz** (تبریز) | `40706` | 13.1 °C | 1,666 kWh/m² | 2,741 / 478 | [Tabriz EPW & Climate Data →](https://hamedsangin.cv/epw/tabriz/) |
| **Yazd** (یزد) | `40821` | 20.1 °C | 2,009 kWh/m² | 1,428 / 1,408 | [Yazd EPW & Climate Data →](https://hamedsangin.cv/epw/yazd/) |
| **Ahvaz** (اهواز) | `40811` | 26.5 °C | 1,894 kWh/m² | 474 / 2,574 | [Ahvaz EPW & Climate Data →](https://hamedsangin.cv/epw/ahvaz/) |
| **Rasht** (رشت) | `40719` | 16.1 °C | 1,395 kWh/m² | 1,653 / 414 | [Rasht EPW & Climate Data →](https://hamedsangin.cv/epw/rasht/) |
| **Bandar Abbas** (بندرعباس) | `40875` | 27.3 °C | 1,992 kWh/m² | 141 / 2,327 | [Bandar Abbas EPW & Climate Data →](https://hamedsangin.cv/epw/bandar-abbas/) |
| **Kerman** (کرمان) | `40841` | 17.1 °C | 2,004 kWh/m² | 1,733 / 807 | [Kerman EPW & Climate Data →](https://hamedsangin.cv/epw/kerman/) |
| **Kermanshah** (کرمانشاه) | `40766` | 15.9 °C | 1,872 kWh/m² | 2,118 / 851 | [Kermanshah EPW & Climate Data →](https://hamedsangin.cv/epw/kermanshah/) |
| **Kish Island** (جزیره کیش) | `40882` | 27.5 °C | 2,139 kWh/m² | 13 / 2,207 | [Kish Island EPW & Climate Data →](https://hamedsangin.cv/epw/kish/) |
| **Hamadan / Hamedan** (همدان) | `40768` | 11.5 °C | 1,861 kWh/m² | 3,245 / 483 | [Hamadan EPW & Climate Data →](https://hamedsangin.cv/epw/hamedan/) |
| **Sanandaj** (سنندج) | `40747` | 14.6 °C | 1,852 kWh/m² | 2,472 / 755 | [Sanandaj EPW & Climate Data →](https://hamedsangin.cv/epw/sanandaj/) |

Looking for European / Alpine reference profiles? Also see **[Bolzano / Bozen EPW (WMO 160200)](https://hamedsangin.cv/epw/bolzano/)**, **[Turin / Torino EPW (WMO 160590)](https://hamedsangin.cv/epw/turin/)**, and the **[Full City EPW Hub](https://hamedsangin.cv/epw/)**.

---

## Quick Start

1. Download [`epw.zip`](https://github.com/hamedsangin/ITMY/raw/main/epw.zip) from this repository and extract the `.epw` weather files for your target Iranian cities.
2. **Option A — Browser Analysis:** Drag and drop any extracted `.epw` file into the free [**Online EPW Weather File Analyzer**](https://hamedsangin.cv/tools/epw-analyzer/) for instant charts and monthly climate tables.
3. **Option B — Rhino / Grasshopper Workflow:** Use the companion [**BPSimulation Weather File Tools**](https://www.food4rhino.com/en/app/bpsimulation-weather-file-tools) plugin on Food4Rhino to look up Iranian provinces/cities and download EPW files directly inside Grasshopper.
4. **Option C — Building Energy Simulation:** Load the `.epw` file directly into EnergyPlus, Ladybug Tools, Honeybee, DesignBuilder, or OpenStudio.

## Related Open Building Science Web Tools & Research

- **All Free Building Science Web Tools:** [hamedsangin.cv/tools/](https://hamedsangin.cv/tools/)
  - [EPW Weather File Analyzer](https://hamedsangin.cv/tools/epw-analyzer/)
  - [74-City Iran EPW Climate Directory (ITMY)](https://hamedsangin.cv/tools/iran-epw/)
  - [Daylight Factor, WWR & Light Shelf Calculator](https://hamedsangin.cv/tools/daylight-wwr/)
  - [Urban Heat Island (UHI) → PV Efficiency Calculator](https://hamedsangin.cv/tools/uhi-pv-estimator/)
  - [Climate-Responsive PCM Envelope Advisor](https://hamedsangin.cv/tools/pcm-selector/)
- **Grasshopper Plugins on Food4Rhino:** [BPSimulation Weather File Tools](https://www.food4rhino.com/en/app/bpsimulation-weather-file-tools) · [ChameleonPCM](https://www.food4rhino.com/en/app/chameleonpcm)
- **Curator & Author:** [Hamed Sangin — Academic Portfolio & CV](https://hamedsangin.cv/) · [نسخه فارسی (حامد سنگین)](https://hamedsangin.cv/fa/)

## Data Source & Attribution

Original meteorological datasets were compiled by the **Building and Housing Research Center (BHRC)**, Iran. This repository mirrors and packages the standardized `.epw` files to support open, reproducible building performance simulation and climate research.
