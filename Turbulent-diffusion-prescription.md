# Overview

I want to implement a subgrid model of turbulent diffusion, which can be tuned so that my 1D simulations give similar results as my 3D simulations.

**Note:** I have more of the math written up within a notebook (which is easier to latex in than these wiki pages). Unfortunately it isn't pushed to the repo, because it's a pain to change branches and keep having my notebooks disappear. If you are me, then look for `turbulent diffusion write up.ipynb` in the `analysis` dir. If you aren't me, I have it on dropbox ([raw file](https://www.dropbox.com/s/xowqsculq4t6yzf/turbulent%20diffusion%20write%20up.ipynb?dl=0) or [rendered on nbviewer](https://nbviewer.jupyter.org/urls/dl.dropbox.com/s/xowqsculq4t6yzf/turbulent%20diffusion%20write%20up.ipynb))  . If those dropbox references aren't working, send me an email and I'll look into it.

**Note:** I'm a little confused about what we actually want. In Gasoline, they implement mixing for thermal energy and metal fields, but not mass ([code](https://github.com/N-BodyShop/gasoline/blob/049036dd15019c5a83b8fea8307da41d29b675b2/SphPressureTerms.h)). But rather than applying the mixing as a diffusive term to metal density, which would be conservative, they apply it to _metallicity_, which I think is either non-conservative or not-actually-diffusion ([code](https://github.com/N-BodyShop/gasoline/blob/049036dd15019c5a83b8fea8307da41d29b675b2/SphPressureTerms.h#L73), in particular notice the difference of metallicities, `p->fMetals - q->fMetals`)). It's basically impossible to read what's going on, so I'm not sure if they're being conservative, but they definitely aren't solving standard diffusion.  A simple proof-by-counterexample (that they're not solving conservative diffusion) is a 1D domain with constant metallicity but non-constant density. In that case, metal density should diffuse (assuming a random velocity field), leading to non-zero metal fluxes. But in their code, `p->fMetals - q->fMetals` ensures no metal fluxes. Therefore they aren't measuring vanilla diffusion of a conservative [per unit volume] variable. (14 May 2018)


# Relevant Papers
I'm most primarily basing this off the Gasoline collaboration works:
 * [The original Gasoline paper](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:astro-ph/0303521)
 * [The Gasoline2 paper, which discusses turbulent diffusion](http://adsabs.harvard.edu/abs/2017arXiv170703824W)
 
In particular, in Gasoline2 they base their turbulent diffusion prescription off of:
 * [Shen, Wadsley and Stinson 2009](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:0910.5956). This paper was notable because it used a much more complicated shear model, rather than simple velocity differences. This model was motivated by [Smagorinsky's (1963)](http://adsabs.harvard.edu/abs/1963MWRv...91...99S) shear-based mixing model for atmospheres. Since it's _so_ heavily focused on _shear-based_ mixing, maybe it isn't worth having us implement this more complicated form? Maybe I should just use the simpler form, and adapt it to be velocity _divergence_-based?
 * and to a smaller extent [Cullen and Dehnen 2010](http://adsabs.harvard.edu/abs/2010MNRAS.408..669C), although that was more for their shock finding + artificial viscosity, not their turbulent diffusion

# Approach

## Caveat:

I'm currently a little confused. I thought the Shen, Wadsley and Stinson (2009) prescription was specifically supposed to avoid acting on spherically symmetric flows. But when I do the math for tensor, I find the norm to be non-zero, even for spherically symmetric flows. In particular, I find the velocity derivative tensor to be of the form `diag(dv/dr, 0, 0)`, when evaluating an arbitrary point and defining it to lie on the x-axis. (So the matrix for any other location should be similar.  When you make it trace-less you then get a shear tensor of the form `dv/dr * diag(2/3, -1/3, -1/3)`, which has magnitude `sqrt(2/3) * dv/dr`. 

This is convenient for me, but doesn't really pass the intuition-sniff-test. It doesn't seem like they simply wrote things wrong, but I'm still a little confused.

## The math

When you go through the math, you find that for a radially symmetric flow, evaluate _not_ at the origin, the shear tensor is:

```S = (dv/dr) * diag(2/3, -1/3, -1/3)```

which has a norm-squared: 

```|S| = sqrt(2/3) * dv/dr```
 **NOTE:** In [Wadsley, Keller and Quinn (2017)](https://arxiv.org/abs/1707.03824), they _clearly_ define |S| to have units of [S_ij]^2 (see section 2.4, just above equation 25).  But that doesn't match the dimensional analysis of `d_i = C |S| h^2` in section 2.5 of the same paper.  So I'll assume that when they say `|S|` they really mean the [[Frobenius](https://en.wikipedia.org/wiki/Matrix_norm#Frobenius_norm)] norm, not the norm-squared. I've already made the appropriate changes within this document.


This makes it easy to find the diffusion coefficient:

```D = C |S| h^2``` (Shen, Wadsley, Stinson 2010; equation 6)

for arbitrary constant C (originally suggested as 0.05-0.1, Shen, Wadsley, Stinson 2010; chosen as 0.03 as a default in [Gasoline2]((http://adsabs.harvard.edu/abs/2017arXiv170703824W)); but we'll tune it for our own use), and cell spacing `h`.

From there the diffusion law is relatively simple (Shen, Wadsley, Stinson 2010; equation 6, again):

``` dA/dt = ∇(D ∇A) ```

for fluid scalar A (such as metal content or internal energy).


# How to combine it with conduction

So now we have unsaturated conduction, saturated conduction and turbulent diffusion. How do we combine them?

Combining the conductions is already solved; we take the appropriate `min` operator on the flux.  But what about turbulent diffusion? We certainly _don't_ want to take a `min` operator. If the gas is static, but with a temperature differential, we still want conduction to operate, even though turbulent diffusion will be 0. So on the other hand we could take the `max` operator (which can be approximated simply by adding the fluxes).  I don't see a problem with just adding the fluxes, especially since we're just tuning `C`. I'll plan on doing that, but I'll also check with Mark to get his thoughts. 

So I'll just add the fluxes. And since it's a diffusion-flavored equation, I might as well add it into the implicit solver. I _think_ I can just add the two linearized matrices together (but not the identity component?), and that should be it.

# What needs to be done:
1. Write out these equations in a linearized form. 
2. Translate into implicit matrix components
3. Implement to code, **after** I figure out what's going on with cooling + physical conduction.