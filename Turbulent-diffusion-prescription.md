# Overview

I want to implement a subgrid model of turbulent diffusion, which can be tuned so that my 1D simulations give similar results as my 3D simulations.

# Relevant Papers
I'm most primarily basing this off the Gasoline collaboration works:
 * [The original Gasoline paper](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:astro-ph/0303521)
 * [The Gasoline2 paper, which discusses turbulent diffusion](http://adsabs.harvard.edu/abs/2017arXiv170703824W)
 
In particular, in Gasoline2 they base their turbulent diffusion prescription off of:
 * [Shen, Wadsley and Stinson 2009](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:0910.5956). This paper was notable because it used a much more complicated shear model, rather than simple velocity differences. This model was motivated by [Smagorinsky's (1963)](http://adsabs.harvard.edu/abs/1963MWRv...91...99S) shear-based mixing model for atmospheres. Since it's _so_ heavily focused on _shear-based_ mixing, maybe it isn't worth having us implement this more complicated form? Maybe I should just use the simpler form, and adapt it to be velocity _divergence_-based?
 * and to a smaller extent [Cullen and Dehnen 2010](http://adsabs.harvard.edu/abs/2010MNRAS.408..669C), although that was more for their shock finding + artificial viscosity, not their turbulent diffusion

# Approach

## Caveat:

I'm currently a little confused. I thought the Shen, Wadsley and Stinson (2009) prescription was specifically supposed to avoid acting on spherically symmetric flows. But when I do the math for tensor, I find the norm to be non-zero, even for spherically symmetric flows. In particular, I find the velocity derivative tensor to be of the form `diag(dv/dr, 0, 0)`, when evaluating an arbitrary point and defining it to lie on the x-axis. (So the matrix for any other location should be similar.  When you make it trace-less you then get a shear tensor of the form `dv/dr * diag(2/3, -1/3, -1/3)`, which has magnitude `2/3 * (dv/dr)^2`. 

This is convenient for me, but doesn't really pass the intuition-sniff-test. It doesn't seem like they simply wrote things wrong, but I'm still a little confused.

## The math

When you go through the math, you find that for a radially symmetric flow, evaluate _not_ at the origin, the shear tensor is:

```S = (dv/dr) * diag(2/3, -1/3, -1/3)```

which has a norm-squared: 

```|S| = 2/3 (dv/dr)^2```

This makes it easy to find the diffusion coefficient:

```D = C |S| h^2``` (Shen, Wadsley, Stinson 2010; equation 6)

for arbitrary constant C (typically 0.05-0.1, Shen, Wadsley, Stinson 2010, but we'll tune it for our uses), and cell spacing `h`.

From there the diffusion law is relatively simple (Shen, Wadsley, Stinson 2010; equation 6, again):

``` dA/dt = ∇(D ∇A) ```

for fluid scalar A (such as metal content or internal energy).
