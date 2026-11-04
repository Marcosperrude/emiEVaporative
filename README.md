## High-resolution inventory of evaporative VOC emissions from gasoline and ethanol in Brazil (base year 2023). Work to be presented at the CMAS South America conference.

## Context
Volatile organic compounds (VOCs) are key ozone precursors. In large Brazilian cities such as São Paulo, where the fleet runs largely on ethanol, evaporative emissions from fuel handling are a significant but poorly represented VOC source in national inventories. This work was developed at the Air Quality Control Laboratory (LCQAr, UFSC), in partnership with the Brazilian Ministry of the Environment and Climate Change (MMA), as part of the national high-resolution emissions inventory that feeds the CMAQ model.

## Method
1. **Emission factors:** reference factors for each evaporative emission type (e.g. storage tank loading, vehicle refuelling, spillage).
2. **Activity data:** fuel consumption per municipality, gasoline and ethanol separately.
3. **Emission estimate:** fuel volumes × emission factors, giving emissions per municipality and source type.
4. **Spatial allocation:** emissions assigned only to grid cells containing fuel stations, instead of uniform or population-based allocation.
5. **Temporal variation:** emissions modulated with vehicle-kilometres travelled (VKT) to follow traffic activity.
6. **Output:** gridded NetCDF files, ready to use as CMAQ input.
