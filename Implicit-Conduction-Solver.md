# Overview

I haven't found many great write-ups, and this math gets pretty messy. So in order for me to know what I did, and for other people to have a framework to work from, I'll outline it here.

There are a few things we need to do:
  1) Write the flux equation, _F_, correctly. (This is surprisingly difficult to do clearly.)
  2) Express the flux equation in terms of _conservative_ variables: _F(**U**)_.
  3) Figure out the conservation law using:

![d_t \mathbf{U} = d_r (F(U) \cdot A)](http://chart.apis.google.com/chart?cht=tx&chl=d_t%20%5Cmathbf%7BU%7D%20%3D%20d_r%20(F(U)%20%5Ccdot%20A))

![d_t \mathbf{U} = d_r (F(U)) + 8 \pi r F(U)](http://chart.apis.google.com/chart?cht=tx&chl=d_t%20%5Cmathbf%7BU%7D%20%3D%20d_r%20(F(U))%20%2B%208%20%5Cpi%20r%20F(U))

![d_t \mathbf{U} = d_U(F) \cdot d_r(U) + 8 \pi r F(U)](http://chart.apis.google.com/chart?cht=tx&chl=d_t%20%5Cmathbf%7BU%7D%20%3D%20d_U(F)%20%5Ccdot%20d_r(U)%20%2B%208%20%5Cpi%20r%20F(U))

In particular, we want the matrix, ![d_U(F)](http://chart.apis.google.com/chart?cht=tx&chl=d_U(F)), which we will "constant-ify" (with respect to time) in order to make the system linear.

 4) Use the linearized equations to set up one large tensor system which applies to all the cells.
 5) Invert the matrix in order to find the implicit solution to conduction.

# Step 1: Flux Equation

Using: 
![\mathbf{Q} = - \kappa \nabla T](http://chart.apis.google.com/chart?cht=tx&chl=%5Cmathbf%7BQ%7D%20%3D%20-%20%5Ckappa%20%5Cnabla%20T) 
and 
![\kappa(T) \approx \kappa_0 T^{5/2}](http://chart.apis.google.com/chart?cht=tx&chl=%5Ckappa(T)%20%5Capprox%20%5Ckappa_0%20T%5E%7B5%2F2%7D) where 
![\kappa_0 \equiv 6.1 \times 10^{-7} \mathrm{erg} \; \mathrm{s}^{-1} \; \mathrm{K}^{-7/2} \; \mathrm{cm}^{-1}](http://chart.apis.google.com/chart?cht=tx&chl=%5Ckappa_0%20%5Cequiv%206.1%20%5Ctimes%2010%5E%7B-7%7D%20%5Cmathrm%7Berg%7D%20%5C%3B%20%5Cmathrm%7Bs%7D%5E%7B-1%7D%20%5C%3B%20%5Cmathrm%7BK%7D%5E%7B-7%2F2%7D%20%5C%3B%20%5Cmathrm%7Bcm%7D%5E%7B-1%7D)
 we have:

![F_\mathrm{internal \;  energy}  = - \kappa_0 T^{5/2} d_r T](http://chart.apis.google.com/chart?cht=tx&chl=F_%5Cmathrm%7Binternal%20%5C%3B%20%20energy%7D%20%20%3D%20-%20%5Ckappa_0%20T%5E%7B5%2F2%7D%20d_r%20T)



