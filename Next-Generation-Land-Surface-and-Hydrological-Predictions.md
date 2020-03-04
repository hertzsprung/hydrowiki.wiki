* 11 September 2019, Royal Society, London
* [Meeting webpage](https://hydro-jules.org/next-generation-land-surface-and-hydrological-predictions-1)
* [EventBrite webpage](https://www.eventbrite.co.uk/e/next-generation-land-surface-and-hydrological-predictions-tickets-62038907041)
* [Hydro-JULES project plan](https://www.hydro-jules.org/sites/default/files/Hydro-JULES%20Implementation%20Plan.pdf)
* [Hydro-JULES 2018 inaugural meeting](https://hydro-jules.org/inaugural-open-meeting)

# Research highlights
* Two-way coupling between atmosphere and land is not operational at ECMWF, but two-way coupling is important to represent evapotranspiration and interception which affects availability of surface water and atmospheric moisture
* Human influences on the water cycle are as important as natural processes.  These are important for domestic water use (reservoirs and dams), hydroelectricity, farming and irrigation.  A CEH national "abstraction" dataset is being released soon.

# About Hydro-JULES
* Follows from Joint UK Land Environment Simulator (JULES)
* Five-year NERC project began in 2018, collaboration between CEH, BGS and NCAS

## Topics
* Need to close simulated energy, water and carbon cycles
* How do systems respond to climate change, data-sparsity, non-stationary conditions
* Can observations and modelling improve understanding of flash flooding resulting from strong convection
* How does land-use affect permeability, soil properties, and hence runoff/river flow/flooding
* Coupled approach for quantifying risk of fluvial/pluvial/coastal/groundwater flooding
* Biogeochemical and nutrient cycles
* Can DA of soil moisture/stream flow/novel data sources improve predictions?
* Can hydrology model uncertainties be attributed to particular hydrological processes so we can focus future research there?
* How is the Earth system sensitive to changes in hydrology?
* flood inundation modelling over large domains
* human interventions on water cycle
* remote sensing and DA
* impacts of climate change on evapotranspiration and soil moisture

## Hydrological processes
* Groundwater (lateral? heterogeneous?)
* Soil hydraulics (macropore flow? spatial properties?)
* Evaporation (soil, vegetation, canopy)
* Inundation (fluvial/pluvial/coastal/groundwater)
* Human influences (structures, irrigation, water extraction/abstraction)

## [Professor Simon Dadson](https://www.ceh.ac.uk/staff/simon-dadson), CEH, Hydro-JULES programme lead

* Hydro-JULES is creating the tools needed to answer scientific questions (those questions will not necessarily be answered by the Hydro-JULES project itself)
* Hydro-JULES is targetting 0.5 degree global, 1km over UK
* Convection-resolving numerical weather prediction models are getting better at forecasting high-intensity rainfall, hence we should be able to improve fluvial/flash flood forecasting
* UQ provides i) which model aspects need improving (those with the biggest uncertainties) ii) where to take more/better observations iii) knowledge of output uncertainties themselves (for decision making)
* human fluxes (reservoirs, water extraction/abstraction/irrigation) are as big as natural fluxes (rainfall, streamflow)
* Simon wants Hydro-JULES to be extremely flexible, so that cross-cutting changes to model structure are easy -- I'm skeptical about too much flexibility
* need to close energy, water, carbon budgets by conserving quantities across coupled models
* research does not need to become operational to be useful: we need research models to improve understanding of hydro processes and to develop sub-grid parametrisations

## A unified approach to process-based hydrological modelling: Challenges, pitfalls, and community engagement
Martyn Clark, University of Saskatchewan, Canada, Editor-in-Chief of Water Resources Research
* hydrology is predominantely dependent on (sometimes unknown) terrain
* increased horizontal resolution doesn't often improve accuracy (this surprises me!)
* models should be agile: should be free to choose equations, numerics, parametrisations
* "shantytown syndrome": as models evolve, their code architecture degrades, which can make models less flexible over time
* model proliferation: everybody has their own model 
* "horrendogram" (TODO: attach photo) -- analogy to NWP dynamic core and parametrisations
* model parsimony? what is this?
* "faith-based modelling" -- choice of equations, numerics, parameters, often lack scientific justification
* two modelling camps: i) assume we know nothing (parameter-based, bucket-style rainfall-runoff, calibrate to observations) ii) assume we know everything (process-based)
* "we need stronger scientific basis for model development and improvement"
* Martyn Clark thinks that we are not lacking theory of hydro processes
* need to capture hot spots and hot moments in our models (adaptivity seems relevant here)
* what degree of model simplification is acceptable?
* are we unnecessarily constraining the agility of complex process-based models? 
Papers mentioned:
* Eric Wood, hyperresolution global land surface modelling (I think 'hyperresolution' in the context of hydrology is ~30m, but can check this paper to be sure)
* Freeze & Harlan: process; parameters; computing
* Cloke & Beven 2012 WRR

## Evaporation modelling
Emma Robinson, CEH

* two-way interaction: rainfall is atmosphere-to-land, evapotranspiration is land-to-atmosphere
* evaporation also affects surface water availability
* interception is water landing on trees, quickly evaporates again and never reaches the ground
* Emma extended JULES with a 2-layer evaporation scheme which improves accuracy compared to MODIS satellite observations (with 1-layer scheme, evaporation was too strong)

## Using data assimilation to improve soil moisture prediction in the JULES land surface model
Ewan Pinnington, University of Reading

* 4Dvar requires derivative which is often unavailable
* it can be more consistent to back out brightness temperatures from your model, then do DA with satellite brightness temperatures directly
* https://github.com/pyearthsci

## Conceptualising groundwater flow systems at a national (British mainland) scale
Brighid O'Dochartaigh, BGS

* groundwater affects droughts and floods
* groundwater recharge is important
* 3D UK groundwater model has been developed, will be coupled to other models

## Global river routing and flood inundation modelling: Recent advances and future perspective
Dai Yamazaki, University of Tokyo

* CaMa-Flood indundation model
* fairly coarse mesh with subgrid topography representation
* MERIT DEM is a much-improved version of raw SRTM
* MERIT Hydro is better than HydroSHEDS?
* combine DEM with alternative datasets e.g. OpenStreetMap
* difficult to untangle satellite errors: in terrain elevation and observed water depths

## Towards the representation of human processes in land surface models for predicting future water resources
Jan Polcher, French National Centre for Scientific Research

* Evaporation from reservoirs reduces water availability and delays discharge into ocean
* hydroeconomics: fresh water is a resource with a price: human needs (domestic, hydroelectric); ecological price
* water availability important for farming and irrigation: water comes from upstream (to avoid pumping), want to minimise distance

## Addressing the problem of epistemic uncertainty in large scale hydrologic modelling
Thorsten Wagener, Bristol University

* epistemic uncertainty: knowledge gaps
* cannot always fill these gaps

## Earth system models for global hydrological forecasting
Hannah Cloke, University of Reading <br/>
Cinzia Mazzetti, ECMWF

* ECMWF GloFAS model is operational, but going to replace LISFLOOD (which is not lisflood-fp) with CaMa-Flood
* initially one-way coupled: atmosphere-to-land only
* two-way coupling should be studied: how important is evaporation?
* HTESSEL is ECMWF's land surface model, introduced to IFS in 2007
* Multiscale parameter regionalisation is some sort of statistical validation method

## Towards improved hydrological predictions within regional atmosphere-land-ocean coupled systems
Huw Lewis, Met Office

* global NWP -> regional NWP -> hydrology -> inundation -> hazard impacts -> responses (physical defences, water management techniques)
* coupling models can potentially improve consistency (conservation/balance of quantities) and potentially improve accuracy
* but should these models be cleaved apart in the first place?
* example: water salinity affected by fresh water from land into ocean
* Met Office UKESM uses OASIS coupler with Unified Model (atmosphere); JULES (land surface); NEMO (ocean); WAVEWATCH III (wave model)

## National hydrological modelling with DECIPHeR
Jim Freer, Bristol University

* DECIPHeR is a UK hydrology model, uses HRUs of variable size
* to get an accurate simulation (especially in south east England), you must account for human interventions on water, not just natural flows
* 1-hour 1km UK rainfall data product now available
* https://github.com/uob-hydrology
* Hydrological Response Units
* water abstraction is a big sink term: 45% lost by the time water leaves the Thames(?)

## Using the North Atlantic oscillation to improve UK winter streamflow forecasts
Katie Smith, CEH

* Seasonal streamflow receives less attention than floods and droughts, but information is needed for reservoir management, agriculture and recreation (boating etc)
* Continuous Ranked Probability (Skill) Score (CRPS and CRPSS) are statistical validation methods

## Chris Keylock poster
Chris Keylock, Loughborough University

* wavelet-based method for synthetic DEM generation based on original DEM -- useful for UQ
* guarantees same fourier power spectra
* number of channels and basis can vary, or you can choose to converge on original channel/basin stats
