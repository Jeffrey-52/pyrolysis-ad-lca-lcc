# LCA and LCC of a combined pyrolysis and anaerobic digestion plant

This is an extension of a cooperative design project at TUM Campus Straubing. I added a life cycle assessment (LCA) and a life cycle cost calculation (LCC) to a biogas plant with a pyrolysis unit.

## Files
- `LCA_LCC_Report_Pyrolysis_AD_v2.pdf`: the report (30 pages). It covers GWP, LCC, the extra impact categories below (section 7.4) and the open points (section 7.5).
- `LCA_LCC_Pyrolysis_AD_final_v4.xlsx`: the Excel model. It has the inventory, the GWP check, the cost calculation, the NH3 and NOx calculation (sheet NH3_NOx_calc) and the impact results before and after (sheets Impacts_EF31 and Impacts_ReCiPe16). The sheet Checks shows the open points and their effect.

## Method
- Functional unit: 1 t of feedstock.
- Boundary: crops from the farm gate, digestion, pyrolysis, CHP engine, grid electricity and direct emissions. Plant construction is left out.
- Manure and green waste carry no burden (cut-off). Exported electricity is credited as avoided grid power. Exported heat is credited only in a scenario.
- LCA in openLCA 2.5.0 with Agribalyse 3.2 Core and IPCC 2021 GWP100, checked against the Excel model (Excel 36.459, openLCA 36.463 kg CO2e per t).
- LCC in Excel: net cost per tonne and NPV over 20 years, with a spot-price case and an EEG case.

## Problems found in the design report
Seven points were wrong or inconsistent: the pyrolysis capacity (about 60 times the total feed), two fermenter volumes, two methane yields for crops, revenue and CAPEX that do not fit the plant size, two reactor types, and a gross heating value used with engine efficiencies. Section 2 of the report lists them.

## Results for GWP and cost
- Base case: +36.5 kg CO2e per t of feedstock. This is 119.3 kg of burden minus 82.9 kg for the exported electricity.
- With heat sold: -5.3 kg CO2e per t.
- Cost at the 2025 spot price: EUR 16.6 per t. NPV is about -EUR 44 million. The NPV is zero at EUR 0.158 per kWh.
- With an EEG tariff the NPV is positive (about +EUR 15 million). This is an upper bound because the EEG cap is not modelled.

## Other impact categories
The same openLCA model was run with EF 3.1 (16 main categories, 25 result lines with sub-categories) and ReCiPe 2016 Midpoint (H) (18 categories). The first run only had the CH4 and N2O that the plant emits. In the second run I added 0.89 kg NH3 (digestate storage and spreading) and 0.067 kg NOx (CHP engine) per tonne.

| EF 3.1 category | Before | After NH3 and NOx |
|---|---|---|
| Climate change (kg CO2e) | 36.46 | 36.46 |
| Acidification (mol H+ eq) | 2.23 | 4.97 |
| Eutrophication, terrestrial (mol N eq) | 10.15 | 22.42 |
| Eutrophication, marine (kg N eq) | 1.05 | 1.16 |
| Particulate matter (disease incidence) | 1.4E-5 | 3.3E-5 |
| Photochemical ozone formation (kg NMVOC eq) | 0.279 | 0.346 |

ReCiPe gives the same pattern. Terrestrial acidification goes from 1.42 to 3.19 kg SO2 eq, fine particulate matter from 0.20 to 0.42 kg PM2.5 eq, and ozone formation rises by about 25%. Marine eutrophication stays at 0.26 kg N eq in ReCiPe, because that category only counts nitrogen emitted to water.

ReCiPe and EF 3.1 give different GWP (45.9 and 36.5 kg CO2e) mainly because ReCiPe uses higher factors for methane and N2O. For the plant's own emissions this explains 5.8 of the 9.4 kg. The IPCC AR6 value from the main model is the headline figure. Land use in the crop data causes 20 kg CO2e, which is 17 % of the burden.

## Limits
This is a screening study. Several inputs are my own assumptions. They are listed in section 9 of the report and in the sheet NH3_NOx_calc.
- NH3 is an estimate. It uses 70% ammoniacal N in the digestate and a 20% field loss. The range of 0.55 to 1.75 kg per t stands for field losses of 12 to 41%, and acidification then goes from about 4.0 to 7.6 mol H+ eq. Digestate that is worked into the soil within hours loses about 7%, which gives 0.35 kg. One study measured only 43% ammoniacal N in liquid digestate.
- NOx uses 0.10 g per m3 of exhaust (the limit for new biogas engines in Germany) and an exhaust volume that I calculated myself. At the old limit of 0.5 g per m3, NOx would be about 0.33 kg per t.
- Plant construction, pyrolysis unit emissions and biochar carbon storage are not included.
- Agribalyse 3.2 Core has no ecoinvent background. Fertiliser, diesel and machinery are therefore missing from the crops, so the crop GWP is probably too low. This is also the most likely reason for the very low fossil resource use (EF 0.22 MJ per t), which should not be used.

## Open points and their effect
| Change | Result |
|---|---|
| Net instead of gross heating value of methane | +42.2 kg CO2e per t |
| Indirect N2O from ammonia included | +39.6 kg CO2e per t |
| Methane yield of wheat grain (about 320 m3/t) instead of 100 m3/t | +12.4 kg CO2e per t |
| CHP engine sized for biogas and pyrolysis products (7.9 instead of 6.6 MWel) | NPV -EUR 51 million, break-even EUR 0.169 per kWh |
| Biochar price of EUR 300 to 2,000 per t (base 400) | NPV from -EUR 49 to +32 million |

Each row changes one thing and keeps the rest of the base case.

## Author
Jeffrey Saju, M.Sc. Biomass Technology, TUM Campus Straubing
