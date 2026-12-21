# Airport-GHG-Inventory

# Coral Coast International Airport | 2025 GHG Inventory

An Excel case study by **Randolph O. Ibe** that answers two questions: Where do an airport operator’s greenhouse gas emissions come from, and which sources warrant a closer look?

**Coral Coast International Airport is fictional.** The 2025 activity data and emission factors are illustrative. This project demonstrates inventory design, calculation, reconciliation and reporting. It is not an actual airport footprint, an accreditation claim or a complete Scope 3 inventory.

## Results at a glance

| 2025 result | Value |
| --- | ---: |
| Operator Scope 1 | 519.69 tCO₂e |
| Operator Scope 2, location-based | 7,518.86 tCO₂e |
| **Operator Scope 1 + location-based Scope 2** | **8,038.55 tCO₂e** |
| Scope 3 sources covered by the exercise, reported separately | 77,967.71 tCO₂e |
| Operator Scope 1 + 2 intensity | 1.59 kg CO₂e per passenger movement |
| Onsite solar share of operator electricity use | 20.58% |

- **Grid electricity dominates the operator’s Scope 1 and 2 total.** Grid use is the first place to investigate, starting with meter allocation and the suitability of the grid emission factor.
- **Aircraft landing and takeoff and auxiliary power unit (APU) use are the largest modeled Scope 3 source group.** This estimate covers only the supplied activities, not full flights.
- **Rental cars account for 23% of passenger movements but 30.65% of estimated ground-access emissions.** The difference is driven in part by longer assumed rental-car trips. Trip distance and vehicle occupancy are priorities for validation with real survey data.

## How to navigate the workbook

Open `Coral_Coast_GHG_Inventory_2025_Portfolio.xlsx` in desktop Excel and start on `Start_Here`.

1. **Results:** `Summary`, `Scope_Chart`, `Access_Chart`, `Energy_Chart` and `KPI_Cards` show the annual inventory, passenger access, and monthly electricity and Scope 2 results.
2. **Boundary, calculations and checks:** `Inventory_Setup` and `Boundary_Log` explain what was included and why. `Calc_Workspace` traces activity records to emission factors and results. `Checks` documents completeness counts and reconciliations.
3. **Inputs and references:** Source tabs contain the synthetic activity records. `Factors`, `GWP_Conversions`, `Data_Dictionary` and `Methods_Sources` document units, coefficients and assumptions. `QA_Challenges` is a separate practice dataset and does not feed the inventory.

## Method and quality checks

- **Boundary:** The operator uses an operational-control approach. Scope 1 covers fuel burned in operator-controlled assets and refrigerant losses. Location-based Scope 2 uses grid imports allocated to the operator after subtracting tenant submeter use. Generator fuel is counted in Scope 1, not again in Scope 2. Self-consumed solar is tracked in the electricity mix.
- **Scope 3 coverage:** The exercise includes purchased water, offsite waste and wastewater treatment, employee commuting, business travel, tenant activities, independent ground handling, passenger ground access and partial aircraft operations. Airport-specific category mappings are documented as exercise choices.
- **Calculation:** Activity records are matched by record ID. Gas-specific factors use the workbook’s IPCC AR5 100-year global warming potentials. Factors already expressed in CO₂e are applied directly. Emissions are reported in tonnes of CO₂ equivalent (tCO₂e).
- **Verification:** The reviewed workbook’s 383 emissions calculation rows matched an independent recalculation from the synthetic inputs and workbook factors. Checks include grid-meter allocation, numeric-result counts and reconciliation of the reported total for covered Scope 3 sources to the underlying calculation rows. These checks verify the exercise results, not the completeness of a real airport inventory.

## Supplementary analysis: modeled Scope 2 impact of onsite solar

| Scenario | Operator grid imports | Location-based Scope 2 |
| --- | ---: | ---: |
| With solar (inventory) | 11,567,483 kWh | 7,518.86 tCO₂e |
| Without solar (modeled) | 14,637,428 kWh | 9,514.33 tCO₂e |

The no-solar scenario assumes the grid supplies all 3,069,945 kWh of self-consumed solar instead, with electricity demand and onsite generator output unchanged. Both cases use the same illustrative grid factor of 0.65 kg CO₂e/kWh. The difference is about **1,995 tCO₂e (21% lower than the no-solar scenario)**. This is a modeled comparison, not a measured reduction or a credit to subtract from the inventory.

## Limits

No market-based Scope 2 result was calculated. The inventory does not quantify full-flight aircraft emissions, upstream energy or fuel emissions, or contrail effects. Ground-access estimates omit empty vehicle repositioning and companion-only return trips. The intensity denominator counts passenger movements (arrivals and departures), not unique travelers. The results should not be used as operating benchmarks or claims of measured emissions reductions.
