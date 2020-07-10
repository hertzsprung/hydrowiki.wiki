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
* Also JPEG-style frequency interlacing: can it be done with PDEs? could wavelets be relevant here?

Modern software packages—across computer-aided design, video game development, image and video editing—provide a real-time, interactive user interface, but current flood modelling methods are not yet fast enough to allow real-time interactivity.  I’ve thought of three work packages to develop mathematical and computational methods to bring interactive flood modelling a step closer to reality: