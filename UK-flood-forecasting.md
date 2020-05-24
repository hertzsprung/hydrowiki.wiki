National-scale model outputs from the first [National Flood Risk Assessment](https://www.gov.uk/government/publications/flooding-in-england-national-assessment-of-flood-risk) (NaFRA):
* [Risk of Flooding from Rivers and Seas](https://data.gov.uk/dataset/bad20199-6d39-4aad-8564-26a46778fd94/risk-of-flooding-from-rivers-and-sea) (RoFRS)
* [Risk of Flooding from Surface Water](https://www.gov.uk/government/publications/flood-maps-for-surface-water-how-they-were-produced) (RoFSW)
* Risk of Flooding from Reservoirs
* Risk of Flooding from Groundwater

Also, Risk of Flooding from Multiple Sources (RoFMS)

Hydraulic modelling done by JBA Consulting using JFlow+.
 
EA tries to provide flood warnings with >= 2 hours lead time [JS: that's not much!]

Flood risk categories: low (1-in-200), moderate (1-in-200 to 1-in-75), significant (more than 1-in-75).  While 1-in-N year risk might remain unchanged, impact can increase due to climate change, with more severe events occurring more often.

## Risk of Flooding from Surface Water
* Maps of extent, depth, velocity, flow direction at maximum velocity, hazard rating
* Urban drainage capacity is largest modelling uncertainty (because data is sometimes unavailable)
* 2m LIDAR DEM available for all urban areas > 3km^2 in England and Wales
* Full SWE modelling permits more accurate velocity prediction [JS: more accurate than what? diffusive wave? evidence for this?]
* OS MasterMap provides Manning's n, buildings and roads (lowered by 125mm standard kerb height)

## National Flood Forecasting Centre
Collaboration between Environment Agency and Met Office.