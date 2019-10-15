"The quality of the resulting inundation map is highly dependent on the quality of the topographic data used to 
create the map" ([Bales and Wagner 2009](https://doi.org/10.1111/j.1753-318X.2009.01029.x))

Rural floodplains need 0.5m vertical accuracy and 10m mesh spacing, although river channels, embankments and levees need ~10cm vertical accuracy and 2m mesh spacing.  Urban floodplains need 0.05m vertical accuracy and 0.5m mesh spacing [Smith et al. 2006](http://fcerm.net/sites/default/files/resources/ur3-signed.pdf).

Buildings, vegetation, embankments, bridges, culverts and hedges all important, too [Mason et al. 2011](https://doi.org/10.1002/9781444324846.ch11) ([preprint](http://centaur.reading.ac.uk/1648/))

# Hydro-conditioning

"fill" sinks, "burn" streams, "wall" or "fence" ridges ([Djokic 2015](http://proceedings.esri.com/library/userconf/proc15/tech-workshops/tw_897-156.pdf))

## Incorporating channel bathymetry into DEMs
DEMs will measure the water surface level (or provide no data over water) [citation], but a flood model needs a DEM that is entirely dry.  [Merwade et al. 2008](https://doi.org/10.1016/j.envsoft.2008.03.005) tackles this issue.

## Hydro-conditioning
### Removing bridges
"The road as represented by the DEM becomes, in effect, a dam through which flow cannot pass" ([Bales and Wagner 2009](https://doi.org/10.1111/j.1753-318X.2009.01029.x)).

"In reality, water is carried through these structures [under bridges, through culverts]; however, in the elevation surface these features impede modeled overland surface flow. Thus, a hydrologically-enforced elevation surface is needed for hydrodynamic modeling." ([Poppenga and Worstell 2016](https://doi.org/10.2112/SI76-009))

### Burning in canals and ditches [Allen and Howard 2015](https://doi.org/10.3389/feart.2015.00072)