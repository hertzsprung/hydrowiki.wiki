"The quality of the resulting inundation map is highly dependent on the quality of the topographic data used to create the map" ([Bales and Wagner 2009](https://doi.org/10.1111/j.1753-318X.2009.01029.x))

# Incorporating channel bathymetry into DEMs
DEMs will measure the water surface level (or provide no data over water) [citation], but a flood model needs a DEM that is entirely dry.  [Merwade et al. 2008](https://doi.org/10.1016/j.envsoft.2008.03.005) tackles this issue.

# Removing bridges (hydro-conditioning)
"The road as represented by the DEM becomes, in effect, a dam through which flow cannot pass" ([Bales and Wagner 2009](https://doi.org/10.1111/j.1753-318X.2009.01029.x)).  This was tackled by [Merwade et al. 2008](https://doi.org/10.1061/(ASCE)1084-0699(2008)13:7(608)).