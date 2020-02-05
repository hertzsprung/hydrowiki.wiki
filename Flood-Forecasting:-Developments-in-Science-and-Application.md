Workshop organised by the British Hydrological Society, 1 October 2019.

## Summary
Emphasis on:
* End-to-end forecasting, from NWP rainfall to impact
* Greater spatial coverage
* Longer lead times
* Probabilistic forecasting and data assimilation
* Long-duration floods (simulating drainage becomes important)
* Multi-source and concurrent flooding
* Surface water flash flood forecasting hard: convective rainfall hard to forecast, short lag between peak rainfall and peak river flow, steep valleys

Recent developments:
* EA is unifying flood modelling across England, using Delft-FEWS and Flood Modeller
* Incident Management Forecasting System going live Spring 2020
* Surface water forecast going live Summer 2020
* Is EA using G2G or PDM or both?  Conflicting information amongst talks.

## Talks
### [Developments in flood forecasting science](http://www.hydrology.org.uk/dms-files.php?id=1433&action=doc), Hannah Cloke, University of Reading

* "biggest challenge ... is communicating the uncertainties around the location and timing of flood events." -- Linda Speight
* end-to-end flood forecasting (from NWP onwards)
* need to balance model resolution, data, process understanding, and uncertainty in hyperresolution hydrology/hydraulic modelling ([Beven et al. 2015](https://doi.org/10.1007/s11430-014-5003-4))
* [[FFIR project|Flooding from intense rainfall]] ran from 2013--2019, includes [UK flood chronology dataset](http://ceg-fepsys.ncl.ac.uk/outputs/) 
* ECMWF European and Global Flood Awareness Systems, [[EFAS]] and [[GLoFAS]] (can't simulate dam control/breaks as of 2019)
* Ensemble flood forecating: a review ([Cloke and Pappenberger 2009](https://doi.org/10.1016/j.jhydrol.2009.06.005))
* Land surface scheme in NWP model has trouble with peak river flows driven by snow melt ([Zsoter et al. 2019](https://doi.org/10.1175/JHM-D-18-0086.1))
* [[SHEAR project|Science for humanitarian emergencies and resilience]] 5-year NERC/Department for International Development
* [[IMPREX]] and [[HEPEX]]

### [Flood Forecasting Centre – 10 years of operations, learning and a view to the future](http://www.hydrology.org.uk/dms-files.php?id=1434&action=doc), Charlie Pilling, Flood Forecasting Centre
* Flood warning level 'barcode' (green/orange/yellow/red), worst in 2014
* Flood forecasting centre is 50/50 collaboration between Met Office and Environment Agency
* Went operational 2009, five-day forecasts of all natural flooding, info for emergency responders in England and Wales
* R&D into *multi-source and concurrent flooding*, integrated modelling systems, probabilistic forecasts
* long-duration floods impact health and safety
* surface water flooding hazard impact model (SWFHIM)
  * in conjunction with [[Natural hazards partnership]]
  * driven by convective rainfall
  * *going operational summer 2020*
  * probabilistic, spatially and temporally varying risk summaries
  * combines inputs from MOGREPS rainfall into G2G with impact library (inundation maps, national receptor database, national population database) to produce real-time risk forecast (on life, transport, infrastructure, transport), leading to [[Flood Guidance Statement]]
* future plans: longer lead times (and tailored to event severity), rapid response with rapid data assimilation, impact verification, hazard impact modelling
* currently, "forecaster-led judgement based on disparate, incomplete and sometimes contradictory information"

### [Tackling uncertainty in flood forecasting](http://www.hydrology.org.uk/dms-files.php?id=1435&action=doc), Leonore Boelee, HR Wallingford
* Uncertainty methods can be classed as:
  * ensemble: likely spread given known uncertainties in parameters/ICs/BCs
  * statistical: how likely is the forecast accurate given past performance? (only applicable at gauged points, considers total uncertainty only) 
  * combined
* where to spend your compute budget? model/IC/rainfall uncertainties change over lead time ([Van Steenbergen and Willems 2015](https://doi.org/10.1111/jfr3.12093))
* "Using statistical methods to validate, adjust and reduce ensemble spread will become more mainstream"
* Estimation of uncertainty in flood forecasts—A comparison of methods, [Boelee et al. 2018](https://doi.org/10.1111/jfr3.12516)
* Flood forecasting and decision making in the new millennium. Where are we?, [Todini et al. 2017](https://doi.org/10.1007/s11269-017-1693-7)
* A nonparametric data-based approach for probabilistic flood forecasting
in support of uncertainty communication, [Van Steenbergen et al. 2012](https://doi.org/10.1016/j.envsoft.2012.01.013)
* Uncertainty decomposition and reduction in river flood forecasting: Belgian case study, [Van Steenbergen and Willems 2015](https://doi.org/10.1111/jfr3.12093)

### [A	global perspective on developments in operational flood	forecasting systems, with emphasis on the management of uncertainties](http://www.hydrology.org.uk/dms-files.php?id=1436&action=doc), Jan Verkade, Deltares
* Forecast -> decision -> response (traditionally lots of effort to improve forecasts, less effort to improve decision making)
* Towards forecasting impact: the consequences of hazards, informs decision making, more popular with NGOs
* Nowcasting: Lagrangian extropolation from radar observations of precipitation, nowcasting convective precipitation, drive hydrodynamic models from nowcasting weather model output ([Foresti et al. 2016](https://doi.org/10.5194/hess-20-505-2016))
* Reservoir optimisation: tension between high water levels needed for hydropower, low water levels desired for flood protection
* Black box models means AI/ML, which have no explicit physics, might be more useful where human control is involved (reservoirs, weirs, pumps)
* Past forecasts not routinely verified in operational use, except by hydropower companies
* Although mandates often from national/regional authorities, continental ([[EFAS]]) and global scale ([[GLoFAS]], [[E-Hype]], [[GLOFFIS]]) are emerging
* psychology aspects:
  * False alerts/crying wolf, not clear whether this means people ignore forecast warnings
  * veteran weather forecasters make prediction on observation data alone, then check their prediction against computer model
  * decision making under uncertainty, [deepuncertainty.org](https://www.deepuncertainty.org) at Delft

### [Establishing the national flood forecasting and warning service in Ireland](http://www.hydrology.org.uk/dms-files.php?id=1437&action=doc)], Matthew Roberts, Met Éireann
* Flood forecasting division is quite new, running operational trials in 2019 to evaluate four hydrological models
* Also lot of effort on coastal modelling

### [The feasibility of future flood warning systems on the Isle of Man](http://www.hydrology.org.uk/dms-files.php?id=1438&action=doc), Gemma Toher, Lancaster University
* Flash floods prevalant: lag times of 1hr--3hrs from peak rainfall to peak river flow
* "It’s not possible to accurately forecast flooding in some areas such as parts of north Cornwall, where steep valleys mean that rivers can rise so rapidly after heavy rain that, with current technology, there’s not enough time to issue warnings" EA, 2005
* Choice of rainfall-runoff mode: process-based/conceptual/empirical ([ANN](https://en.wikipedia.org/wiki/Artificial_neural_network))/data-based mechanistic
* Data-based mechanistic model ([Leedal et al. 2013](https://doi.org/10.5194/hess-17-177-2013), [Romanowicz et al. 2006](https://doi.org/10.1029/2005WR004373)), [PC IHACRES](https://www.ceh.ac.uk/services/pc-ihacres))

### [Flood forecasting and warning developments in Scotland](http://www.hydrology.org.uk/dms-files.php?id=1439&action=doc), Pascal Lardet, SEPA
* [Flood warning development framework 2017--2021](https://www.sepa.org.uk/media/219818/sepa-flood-warning-development-framework-2017-2021.pdf)

### [Flood forecasting development in Wales](http://www.hydrology.org.uk/dms-files.php?id=1440&action=doc), Samantha Mitchell, Natural Resources Wales
* As of 2019, around 90 separate models (including [[Flood Modeller]]) covering 102 locations across 26 Welsh catchments; also 87 coastal locations covered using near-shore wave and overtopping models
* Operational flood forecasts is cloud-hosted Deltares [[Delft-FEWS]], provided by [Method4](https://www.method4.co.uk/en/work/flood-forecast-web-service/)
* Future plans: use ensemble met data and feed into hydro models, longer lead times, understand impacts
* "The challenge is not building well calibrated models – the challenge is whether to trust the rainfall forecasts" (again, ensemble forecast should help)

### [Consolidating, standardising and simplifying England's flood forecasting system](http://www.hydrology.org.uk/dms-files.php?id=1441&action=doc), Paul Wass, JBA Consulting; [Improving the flood forecasting capability and service in	England](http://www.hydrology.org.uk/dms-files.php?id=1445&action=doc), Neil Ryan, Environment Agency
* EA vision: probabilistic forecasts, flood extents, greater (national?) coverage
* Difficult because: 7 [[Delft-FEWS]] systems configured separately, hardware too old to run ensembles, various river and rainfall-runoff models
* Want to consolidate into one cloud-hosted Delft-FEWS system, built on [[Probability Distributed Model]] (rainfall-runoff model) and [[Flood Modeller]] -- called Incident Management Forecasting System (IMFS), due to go live Spring 2020
* Forecasts generally get more detailed (like hydraulic indundation maps) with shorter lead times as confidence increases (would be good to increase confidence and be more detailed at longer lead times!)
* Probabilistic modelling enables: forecast confidence measure (from ensemble spread); automatic flood alerts based on most probable (median) outcome

### [Forecasting everywhere: recent developments in national scale flood and impact forecasting](http://www.hydrology.org.uk/dms-files.php?id=1442&action=doc), Steven Cole, CEH
* Move from lumped to distributed model means fewer parameters and less calibration, spatial datasets, gridded rainfall estimates, better for ungauged sites
* CEH G2G distributed hydrological model, 1km grid, 15min, uses terrain/soil/geology/land-cover data, probabilistic, runs nationally and locally; used operationally, informs [[Flood Guidance Statement]]s
* local and national model verification used to measure performance and inform future model investment, provides evidence for model unification
* high-resolution (~1km) NWP rainfall forecast helps with flood forecast ([Roberts et al. 2009]( https://doi.org/10.1002/met.94), part of a special issue on flood forecasting)
* *rapid response catchments* are small, ungauged, hard to forecast

### [Providing flood forecasts and impacts online – our approach and	user feedback](http://www.hydrology.org.uk/dms-files.php?id=1443&action=doc), Faye Burrows, Environment Agency/gov.uk
* moving away from EA website to gov.uk website
* river time-series (observations, then dotted line for forecast)
* local impacts (list of water levels and corresponding impact on roads, railway stations, etc)
* https://flood-alpha.aws.defra.cloud/ ; username pilot; password forecast1

### [Cost-effective flood forecasting	for community-based early warning systems](http://www.hydrology.org.uk/dms-files.php?id=1444&action=doc), Paul Smith, Lancaster University
* [RiverTrack](http://www.rivertrack.org) hyper-local river monitoring (with smart meter-style river level monitors)
in Scotland