# Overview

I want to implement a subgrid model of turbulent diffusion, which can be tuned so that my 1D simulations give similar results as my 3D simulations.

# Relevant Papers
I'm most primarily basing this off the Gasoline collaboration works:
 * [The original Gasoline paper](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:astro-ph/0303521)
 * [The Gasoline2 paper, which discusses turbulent diffusion](http://adsabs.harvard.edu/abs/2017arXiv170703824W)
 
In particular, in Gasoline2 they base their turbulent diffusion prescription off of:
 * [Shen, Wadsley and Stinson 2009](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:0910.5956)
 * and to a smaller extent [Cullen and Dehnen 2010](http://adsabs.harvard.edu/abs/2010MNRAS.408..669C), although that was more for their shock finding + artificial viscosity, not their turbulent diffusion

# Approach
Unfortunately I can't directly implement the Cullen and Dehnen (2010) prescription, as it is designed to be zero for spherically symmetric flows. 