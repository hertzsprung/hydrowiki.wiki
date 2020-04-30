Models of everywhere first introduced by [Beven, 2007](https://doi.org/10.5194/hess-11-460-2007)

"modelling becomes a learning process about places" --- [Beven and Alcock, 2012](https://doi.org/10.1111/j.1365-2427.2011.02592.x)

Three aspects: models of everywhere, models of everything, models at all times.

"everywhere" need not be local: model can be regional/national/global.

Model of everywhere must be at a fine enough resolution that stakeholders can relate to ([Beven et al., 2015](https://doi.org/10.1007/s11430-014-5003-4))

Models of everywhere require scale-dependent parameterisations ([McDonnell and Beven, 2014](https://doi.org/10.1002/2013WR015141))

Open science and open data are important, as is community involvement for improving model represenation of local areas.

## Models of everywhere revisited: A technological perspective, [Blair et al., 2019](https://doi.org/10.1016/j.envsoft.2019.104521)

Goes against the idea of having a general model for representing many places and multiple scales.  Generic models are "expensive to develop, difficult to maintain and to apply because of their data demands and need for parameter estimation or calibration" [Beven, 2007](https://doi.org/10.5194/hess-11-460-2007).

Natural Flood Management requires integrated catchment modelling to evaluate different interventions, significant uncertainties could be constrained by using all available information (including local information from stakeholders).

Models of everywhere need large compute capability: at a national scale, we would need many models running at different scales.

Separate models used to predict surface water flooding, reservoir breaches, and groundwater flooding.


### Detailed models
More detailed models exist in many places for: evaluating economics of proposed flood defences; risk assessment of proposed floodplain developments ; design, construction and maintenance of drainage systems.  These models often include man-made infrastructure (bridges, culverts, weirs, sluice gates) and river channel surveys.

Multiple model runs needed for uncertainty quantification and to study different scenarios/proposals.

EA have over 1500 detailed local models, £17 million per year in modelling and mapping ([EA 2010--2015 modelling strategy](https://www.gov.uk/government/uploads/system/uploads/attachment_data/file/292949/geho0310bsbt-e-e.pdf)).

Models should rerun frequently, such as when new data is ingested (unlike existing common practice where models are run infrequently).

Observation -> Learning (through modelling) -> Adaptation (of model parameters, structure, etc) -> Model Selection (hypothesis testing and model rejection)