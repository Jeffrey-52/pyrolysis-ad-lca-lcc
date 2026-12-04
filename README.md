# LCA and LCC of a combined pyrolysis and anaerobic digestion plant

This is an extension of a cooperative design project at TUM Campus Straubing. I added a life cycle assessment (LCA) and a life cycle cost calculation (LCC) to a biogas plant with a pyrolysis unit.

## Files
- `LCA_LCC_Report_Pyrolysis_AD_final.pdf`: the report (24 pages). It covers GWP and LCC and was written before the extra impact categories below.
- `LCA_LCC_Pyrolysis_AD_final_v3.xlsx`: the Excel model. It has the inventory, the GWP check, the cost calculation, the NH3 and NOx calculation (sheet NH3_NOx_calc) and the impact results before and after (sheets Impacts_EF31 and Impacts_ReCiPe16).

## Method
- Functional unit: 1 t of feedstock.
- LCA in openLCA 2.5.0 with Agribalyse 3.2 and IPCC 2021 GWP100, checked against the Excel model.
- LCC in Excel: net cost per tonne and NPV over 20 years, with a spot-price case and an EEG case.

## Results for GWP and cost
- Base case: about 36 kg CO2e per t of feedstock.
- With heat sold: about -5 kg CO2e per t.
- Cost at the 2025 spot price: about EUR 17 per t. NPV is about -EUR 44 million.
- With an EEG tariff the NPV is positive. This is an upper bound because the EEG cap is not modelled.

## Other impact categories
The same openLCA model was run with EF 3.1 (25 categories) and ReCiPe 2016 Midpoint (H) (18 categories). The first run only had the CH4 and N2O that the plant emits. In the second run I added 0.89 kg NH3 (digestate storage and spreading) and 0.067 kg NOx (CHP engine) per tonne.

| EF 3.1 category | Before | After NH3 and NOx |
|---|---|---|
| Climate change (kg CO2e) | 36.46 | 36.46 |
| Acidification (mol H+ eq) | 2.23 | 4.97 |
| Eutrophication, terrestrial (mol N eq) | 10.15 | 22.42 |
| Eutrophication, marine (kg N eq) | 1.05 | 1.16 |
| Particulate matter (disease incidence) | 1.4E-5 | 3.3E-5 |
| Photochemical ozone formation (kg NMVOC eq) | 0.279 | 0.346 |

ReCiPe gives the same pattern. Terrestrial acidification goes from 1.42 to 3.19 kg SO2 eq, fine particulate matter from 0.20 to 0.42 kg PM2.5 eq, and ozone formation rises by about 25%. Marine eutrophication stays at 0.26 kg N eq in ReCiPe, because that category only counts nitrogen emitted to water.

ReCiPe and EF 3.1 give different GWP (45.9 and 36.5 kg CO2e) because they use different factors and treat land use differently. The IPCC AR6 value from the main model is the headline figure. More than half of the EF climate result (20 of 36.5 kg CO2e) comes from land use in the crop background data, not from the plant.

## Limits
This is a screening study. Several inputs are my own assumptions. They are listed in section 9 of the report and in the sheet NH3_NOx_calc.
- NH3 is an estimate. It uses 70% ammoniacal N in the digestate and a 20% field loss. Published field losses range from about 7% (incorporated within hours) to 41% (average of digestate trials), and one study measured only 43% ammoniacal N in liquid digestate. NH3 could therefore be anywhere from about 0.55 to 1.75 kg per t, and acidification from about 3.9 to 7.6 mol H+ eq.
- NOx uses 0.10 g per m3 of exhaust (the limit for new biogas engines in Germany) and an exhaust volume that I calculated myself. At the old limit of 0.5 g per m3, NOx would be about 0.33 kg per t.
- Plant construction, pyrolysis unit emissions and biochar carbon storage are not included.
- Fossil resource use is very low (EF 0.22 MJ per t). I have not verified it and do not rely on it.

## Author
Jeffrey Saju, M.Sc. Biomass Technology, TUM Campus Straubing
