When model is memory bound, reducing precision has the following advantages:
* reduced memory I/O, so more data items can be transferred over a given bandwidth
* better cache utilisation
* overall reduced energy consumption

[bfloat16](https://en.wikipedia.org/wiki/Bfloat16_floating-point_format) supported by increasing number of products, including Xeon processors with AVX-512 BF16

Applications to NWP:
* Operational ENDgame uses Cray XC40 with 500 compute nodes each with 36 CPU cores
* Model is memory bound, reduced precision mean

Applications to flood inundation modelling:
* A fast two-dimensional floodplain inundation model, [Lamb et al., 2009](https://doi.org/10.1680/wama.2009.162.6.363) mentions single precision, but not clear if it actually is single precision!