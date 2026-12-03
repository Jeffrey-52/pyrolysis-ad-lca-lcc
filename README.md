# LCA and LCC of a Combined Pyrolysis and Anaerobic Digestion Plant

Extension of a cooperative design project at TUM Campus Straubing. I added a life cycle assessment (LCA) and a life cycle cost calculation (LCC) to a biogas plant with a pyrolysis unit.

## What is in this repo
- `LCA_LCC_Report_Pyrolysis_AD_final.pdf`: the full report (24 pages)
- `LCA_LCC_Pyrolysis_AD_final_v2.xlsx`: Excel model with the inventory, GWP check, cost calculation and the impact results (sheets Impacts_EF31 and Impacts_ReCiPe16)

## Method
- Functional unit: 1 t of feedstock
- LCA in openLCA 2.5.0 (Agribalyse 3.2, IPCC 2021 GWP100), checked against the Excel model
- LCC in Excel: net cost per tonne and NPV over 20 years, with spot-price and EEG cases

## Main results
- Base case: about 36 kg CO2e per t of feedstock
- With heat sold: about -5 kg CO2e per t
- Cost at 2025 spot price: about EUR 17 per t, NPV about -EUR 44 million
- With an EEG tariff the NPV is positive, but this is an upper bound (EEG cap not modelled)

## Impact categories (EF 3.1 and ReCiPe 2016)
Besides GWP, the same openLCA model was calculated with EF 3.1 (25 categories) and ReCiPe 2016 Midpoint (H) (18 categories), per 1 t of feedstock.
- EF 3.1: climate change 36.5 kg CO2e, acidification 2.23 mol H+ eq, marine eutrophication 1.05 kg N eq, particulate matter 1.4E-5 disease incidence, water use 17.3 m3 world eq
- ReCiPe 2016 (H): global warming 45.9 kg CO2e, terrestrial acidification 1.42 kg SO2 eq, fine particulate matter 0.20 kg PM2.5 eq, marine eutrophication 0.26 kg N eq, water consumption 1.2 m3
- ReCiPe and EF give different GWP because the methods use different factors and treat land use differently. The IPCC AR6 value of the main model is the headline figure.
- More than half of the EF climate result (20 of 36.5 kg CO2e) is land use from the crop background data, not from the plant itself.
- All results are in the sheets Impacts_EF31 and Impacts_ReCiPe16 of the Excel file.

## Limits
This is a screening-level study. Some inputs are my own assumptions (pyrolysis share, syngas heating value, own electricity use). They are listed in section 9 of the report.
- NH3 from digestate and NOx from the CHP are not modelled, so acidification, eutrophication and ozone formation are probably underestimated.
- Plant construction, pyrolysis unit emissions and biochar carbon storage are not included.
- Fossil resource use is very low (EF 0.22 MJ) and has not been verified yet, so I do not rely on it.

## Author
Jeffrey Saju, M.Sc. Biomass Technology, TUM Campus Straubing
