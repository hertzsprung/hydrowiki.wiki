* existing flood models are not interactive: you set up a scenario, you run and wait, you assess the result
* it's slow to iterate
* limits exploration of design scenarios
* but so many other tools are interactive and provide realtime feedback to the modeller: CAD, image and video editing, game design

## What kind of interaction do users want?
* See the effect of editing any input: DEM, friction, any source or sink terms (rainfall, BCs, sewers, infiltration)
* Hydroconditioning and DEM editing
  * AI-assisted removal of DEM obstructions

## What kind of research is needed?
* Mixed precision (appropriate choice of half/single/double precision); lower precision reduces storage, I/O, and compute time
* Want fast, coarse estimates, then progressively refine somehow
* To make this fast, maybe parallel-in-time could help
* Mixed precision compute fits perfectly here, too
* Also JPEG-style frequency interlacing: can it be done with PDEs? could wavelets be relevant here?