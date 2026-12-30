# Australia EV & Petrol Cost Benchmarks (FY2026–27)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25784334.svg)](https://doi.org/10.5281/zenodo.25784334)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-059669.svg)](./LICENSE)
[![Dataset Release](https://img.shields.io/badge/Release-v2026.12.1-0f766e.svg)](https://github.com/Lance-Klx/australia-ev-cost-benchmarks-fy2026-27/releases)
[![Live Calculator](https://img.shields.io/badge/Interactive_Calculator-carcostiq.com-0f4c5c.svg)](https://www.carcostiq.com)

Open, citation-ready Australian benchmark dataset covering **all 8 states and territories** (FY2026–27 electricity tariffs, petrol & diesel prices, and ATO PCG 2024/2 `5.47c/km` EV home-charging math) plus **25 representative 2026 EV, PHEV, hybrid, petrol, and diesel vehicles** (public OEM pricing & ADR 81/02 Green Vehicle Guide consumption).

Maintained by **[CarCostIQ](https://www.carcostiq.com)** — an independent, no-signup Australian 5-year Total Cost of Ownership (TCO) and EV novated lease calculator covering **65 local vehicles** across all 8 states.

![FY2026-27 Australian 8-State 5-Year Energy Cost Benchmark — EV vs Hybrid vs Petrol](./charts/au_8_state_ev_vs_petrol_5yr_fy2026_27.png)
*High-resolution chart (`charts/au_8_state_ev_vs_petrol_5yr_fy2026_27.png`) is free to republish in articles, reports, and dashboards under CC BY 4.0 with attribution to CarCostIQ.*

> **Interactive tools using this data:**
> - **Full 65-model 5-Year EV vs Hybrid vs Petrol Calculator:** https://www.carcostiq.com
> - **EV Novated Lease Calculator & Broker Quote APR Auditor (2027):** https://www.carcostiq.com/novated-lease-calculator-australia
> - **2027 EV FBT $75,000 Cap & 31 March Deadline Calculator:** https://www.carcostiq.com/ev-fbt-exemption-2027-australia
> - **Free RFBA Risk Check (HECS, MLS, Childcare & Div 293):** https://www.carcostiq.com/rfba-hecs-childcare-calculator-australia
> - **23 Head-to-Head Australian Car Comparisons (incl. EV vs EV):** https://www.carcostiq.com/compare
> - **ATO 5.47c/km Home Charging Shortcut Guide (8 States):** https://www.carcostiq.com/learn/ato-ev-home-charging-rate-australia-2026-27
> - **27 FBT-Exempt EVs Under $91,661 LCT (FY2026–27):** https://www.carcostiq.com/learn/fbt-exempt-ev-list-australia-2026-27

---

## Files in This Repository

| File | Rows / Type | Description |
| --- | ---: | --- |
| [`data/au_8_states_energy_fuel_benchmarks_fy2026_27.csv`](./data/au_8_states_energy_fuel_benchmarks_fy2026_27.csv) | 8 rows | FY2026–27 home electricity (c/kWh), public DC benchmark (60c/kWh), petrol & diesel (c/L), ATO 5.47c/km shortcut delta, and illustrative 15,000 km/yr energy spend per state |
| [`data/au_25_representative_vehicles_public_specs_2026.csv`](./data/au_25_representative_vehicles_public_specs_2026.csv) | 25 rows | Representative 2026 AU vehicles across all 5 powertrains (10 EVs, 4 PHEVs, 5 Hybrids, 3 Petrol, 3 Diesel) with public pricing basis, GVG consumption, and FY2026–27 FBT exemption status |
| [`charts/au_8_state_ev_vs_petrol_5yr_fy2026_27.png`](./charts/au_8_state_ev_vs_petrol_5yr_fy2026_27.png) | PNG | Publication-ready 8-state 5-year (75,000 km) EV vs Hybrid vs Petrol energy comparison graphic |
| [`datapackage.json`](./datapackage.json) | Schema | Frictionless Data Package metadata and field schema for automated Python/R/AI ingestion |
| [`CITATION.cff`](./CITATION.cff) | Citation | Standard Citation File Format metadata (enables GitHub's *Cite this repository* button) |

---

## FY2026–27 8-State Energy & ATO 5.47c/km Summary

*Illustrative annual energy comparison assumes **15,000 km/yr**, 100% standard flat home grid tariff for a **15.4 kWh/100 km EV** (Tesla Model Y RWD rated reference) versus a **7.4 L/100 km petrol SUV** (Mazda CX-5 Pure rated reference). Off-peak EV plans or rooftop solar (~10c/kWh) drop EV energy cost to ~1.54c/km ($231/yr).*

| State / Territory | Home Power (c/kWh) | Petrol (c/L) | Diesel (c/L) | EV Flat Home (c/km) | vs ATO 5.47c/km Shortcut | EV Energy (15k km/yr) | Petrol SUV (15k km/yr) | Annual Energy Gap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **NSW** (New South Wales) | 33.1c | 199.8c | 253.3c | 5.10c/km | +0.37c/km | $765 | $2,218 | **$1,453** |
| **VIC** (Victoria) | 27.4c | 196.1c | 253.0c | 4.22c/km | +1.25c/km | $633 | $2,177 | **$1,544** |
| **QLD** (Queensland) | 28.0c | 202.2c | 255.6c | 4.31c/km | +1.16c/km | $647 | $2,244 | **$1,597** |
| **SA** (South Australia) | 41.9c | 190.2c | 244.7c | 6.45c/km | -0.98c/km | $968 | $2,111 | **$1,143** |
| **WA** (Western Australia) | 33.3c | 193.3c | 246.6c | 5.13c/km | +0.34c/km | $769 | $2,146 | **$1,377** |
| **TAS** (Tasmania) | 28.0c | 205.3c | 253.4c | 4.31c/km | +1.16c/km | $647 | $2,279 | **$1,632** |
| **NT** (Northern Territory) | 31.7c | 230.9c | 262.2c | 4.88c/km | +0.59c/km | $732 | $2,563 | **$1,831** |
| **ACT** (Australian Capital Territory) | 37.0c | 219.7c | 270.8c | 5.70c/km | -0.23c/km | $855 | $2,439 | **$1,584** |

### Key Findings (FY2026–27)
1. **ATO 5.47c/km beats flat grid tariffs in 6 of 8 jurisdictions:** From 1 April 2026, ATO PCG 2024/2 lifts the EV home-charging shortcut rate from 4.20c/km to **5.47c/km** ($820.50/yr pre-tax at 15,000 km). For a 15.4 kWh/100 km EV, flat home tariffs are cheaper than 5.47c/km in VIC, QLD, TAS, NT, NSW, and WA — only flat-tariff **SA (6.45c/km)** and **ACT (5.70c/km)** sit above the shortcut rate.
2. **Cheapest EV state vs most expensive:** **Victoria (27.4c/kWh)** and **Queensland / Tasmania (28.0c/kWh)** deliver the lowest flat home charging costs; **Northern Territory (230.9c/L petrol)** and **ACT (219.7c/L petrol)** deliver the largest annual fuel-switching savings.
3. **PHEV FBT rules:** Plug-in hybrids (PHEVs) lost Australia's federal FBT novated-lease exemption permanently on **1 April 2025**. Only zero-emissions battery EVs priced below the FY2026–27 LCT threshold (**$91,661**) qualify for full FBT exemption today.
4. **Upcoming 1 April 2027 EV FBT transition ($75,000 split):** Following Treasury's Electric Car Discount final report (5 May 2026), Australia's announced phased transition retains full 100% FBT exemption until **31 March 2027** (with existing leases grandfathered); from **1 April 2027 to 31 March 2029**, full exemption applies to eligible EVs at or below **$75,000** while eligible EVs above **$75,000 up to the LCT threshold** shift to a **25% FBT discount**; from **1 April 2029**, all eligible EVs below LCT move to a 25% discount (verify final enacted Treasury/ATO legislation before signing).

---

## Quick Start (Python / Direct CSV)

Load the CSV benchmarks directly from GitHub Raw without cloning:

```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/Lance-Klx/australia-ev-cost-benchmarks-fy2026-27/main/data"
states = pd.read_csv(f"{BASE}/au_8_states_energy_fuel_benchmarks_fy2026_27.csv")
vehicles = pd.read_csv(f"{BASE}/au_25_representative_vehicles_public_specs_2026.csv")

print(states[["state_code", "home_electricity_cents_per_kwh", "ato_shortcut_vs_flat_home_cents_per_km"]])
```

---

## Column Dictionary

- **`home_electricity_cents_per_kwh`**: Regulated flat/standing residential benchmark tariff (c/kWh) for each jurisdiction in FY2026–27.
- **`ev_home_cost_cents_per_km_at_15_4kwh`**: Flat home electricity cost per km for a 15.4 kWh/100 km EV (`home_electricity_cents_per_kwh × 15.4 / 100`).
- **`ato_shortcut_vs_flat_home_cents_per_km`**: `5.47 − ev_home_cost_cents_per_km_at_15_4kwh`. Positive values mean the ATO PCG 2024/2 shortcut rate exceeds the state's flat home grid rate.
- **`price_basis`**: `MSRP_ex_ORC` = Manufacturer's List Price before state stamp duty, registration, and dealer delivery; `Driveaway` = national drive-away price including on-road costs.
- **`fuel_l_per_100km_ice_or_depleted`**: Official ADR 81/02 combined fuel consumption (L/100 km) for petrol, hybrid, and diesel models; depleted-battery hybrid fuel rate for PHEVs.
- **`fbt_exempt_fy2026_27`**: `true` only for zero-emissions battery EVs priced below Australia's FY2026–27 LCT threshold ($91,661). All PHEVs are `false` (exemption ended 1 April 2025).

---

## Sources, Updates & Related Open Tools

- **Electricity tariffs:** Australian Energy Regulator (AER) Default Market Offer (NSW, QLD, SA), Essential Services Commission Victorian Default Offer (VIC), and state regulated standing-offer benchmarks (WA Synergy, TAS Aurora, NT Jacana, ACT ActewAGL) for FY2026–27.
- **Petrol & diesel prices:** Australian Institute of Petroleum (AIP) weekly capital-city terminal/retail benchmark snapshots (late 2026).
- **Vehicle prices & consumption:** Australian OEM published Manufacturer's List Price (MLP, excluding on-road costs) or national drive-away price where noted, paired with official ADR 81/02 energy/fuel consumption from the Australian Government Green Vehicle Guide.
- **Full TCO & tax methodology:** https://www.carcostiq.com/methodology
- **Spotted a price or tariff update?** Open a [GitHub Issue](https://github.com/Lance-Klx/australia-ev-cost-benchmarks-fy2026-27/issues) with the official OEM or state regulator link so we can verify and include it in the next scheduled release (`v2027.04` / `v2027.07`).
- **Home solar & battery pairing (high-tariff states like SA & ACT):** Households modelling rooftop solar and home battery payback alongside EV charging can also use CarCostIQ's sister calculator **[SolarCostIQ](https://www.solarcostiq.com/ev-and-home-battery-australia)**.

*Disclaimer: Factual public benchmarks and illustrative arithmetic only (ASIC RG 244). Not personal financial, credit, or tax advice.*

---

## Citation & License

This dataset is released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE)**. Use GitHub's **Cite this repository** button (via [`CITATION.cff`](./CITATION.cff)) or credit:

```text
Source: CarCostIQ Australia EV & Petrol Cost Benchmarks (FY2026–27), https://www.carcostiq.com
```

Also archived on Zenodo (permanent Concept DOI): https://doi.org/10.5281/zenodo.25784334

Also published on Kaggle: https://www.kaggle.com/datasets/lancekong/australia-ev-and-petrol-cost-benchmarks-fy2026-27

Also published on Hugging Face Datasets: https://huggingface.co/datasets/lanceKong/australia-ev-cost-benchmarks-fy2026-27
