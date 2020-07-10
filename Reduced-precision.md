When model is memory bound, reducing precision has the following advantages:
* reduced memory I/O, so more data items can be transferred over a given bandwidth
* better cache utilisation
* overall reduced energy consumption

* [bfloat16](https://en.wikipedia.org/wiki/Bfloat16_floating-point_format) supported by increasing number of products, including Xeon processors with AVX-512 BF16
* model should be "information efficient" ([Palem et al., 2014](https://doi.org/10.1098/rsta.2013.0281))

Applications to NWP:
* Operational ENDgame uses Cray XC40 with 500 compute nodes each with 36 CPU cores ([Maynard and Walters, 2019](https://doi.org/10.1016/j.cpc.2019.07.002))
* Machine learning-based optimisation of mixed precision treatment for MPDATA ([Rojek 2018](https://doi.org/10.1002/cpe.4644))

Applications to flood inundation modelling:
* A fast two-dimensional floodplain inundation model, [Lamb et al., 2009](https://doi.org/10.1680/wama.2009.162.6.363) mentions single precision, but not clear if it actually is single precision!
* many models can run in all-double or all-single precision, I need to gather the citations for this
* [Smith and Liang, 2013](https://doi.org/10.1016/j.compfluid.2013.09.018) deal with single/double precision switching, big speed-up but they lost accuracy in Malpasset run
* [Brodtkorb and Sætra, 2012](https://pdfs.semanticscholar.org/bf8f/db2f6d84da0151918ec571902ddf9e28bafe.pdf): "single precision gives you roughly double the performance, because the size of your data is halved and single precision operations are twice as fast. Furthermore, it is often the case that 
 odeling errors, measurement errors, and other factors shadow the errors imposed by using single precision. For example in [2], the handling of dry states completely masks the errors introduced by using single precision arithmetic for the target scenarios, meaning single precision is sufficiently accurate. However, it is still important to keep floating point errors in mind when implementing all numerical codes."
  * they also talk about using water depth, not water elevation, as prognostic variable, as floating point is more accurate for numbers close to zero
* Flood Modeller webinar: "Konrad Adams: In certain situations, running models in single precision can lead to mass balance errors that would not occur when running a model at double precision. This is particularly the case when running models with large reservoirs, where a small increase in water level in reservoirs with very large surface areas can be missed when running your model in single precision. The model will see the appropriate changes in inflow or outflow but volume of the reservoir may not increase (as the volumetric increase in storage from a 0.001m rise in water levels is very small in comparison to the total volume in the reservoir). If you encounter this in your model then try running your model in double precision mode to see if this helps to resolve your mass balance errors."

## Why use reduced precision for flood inundation modelling?
* friction and topography aren't known precisely, so use half/single precision
* prognostic quantities also not known exactly, maybe could be stored at single precision