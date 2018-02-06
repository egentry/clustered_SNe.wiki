# Overview

I haven't found many great write-ups, and this math gets pretty messy. So in order for me to know what I did, and for other people to have a framework to work from, I'll outline it here.

There are a few things we need to do:
  1) Write the flux equation, _F_, correctly. (This is surprisingly difficult to do clearly.)
  2) Express the flux equation in terms of _conservative_ variables: _F(**U**)_.
  3) Figure out the (eulerian) conservation law using:

![d_t \mathbf{U} = d_r (F(U) \cdot A)](http://chart.apis.google.com/chart?cht=tx&chl=d_t%20%5Cmathbf%7BU%7D%20%3D%20d_r%20(F(U)%20%5Ccdot%20A))

![d_t \mathbf{U} = d_r (F(U)) + 8 \pi r F(U)](http://chart.apis.google.com/chart?cht=tx&chl=d_t%20%5Cmathbf%7BU%7D%20%3D%20d_r%20(F(U))%20%2B%208%20%5Cpi%20r%20F(U))

![d_t \mathbf{U} = d_U(F) \cdot d_r(U) + 8 \pi r F(U)](http://chart.apis.google.com/chart?cht=tx&chl=d_t%20%5Cmathbf%7BU%7D%20%3D%20d_U(F)%20%5Ccdot%20d_r(U)%20%2B%208%20%5Cpi%20r%20F(U))

In particular, we want the matrix, ![d_U(F)](http://chart.apis.google.com/chart?cht=tx&chl=d_U(F)), which we will "constant-ify" (with respect to time) in order to make the system linear.

 4) Use the linearized equations to set up one large tensor system which applies to all the cells.
 5) Invert the matrix in order to find the implicit solution to conduction.

# Step 1: Flux Equation

We have: 
![\mathbf{Q} = - \kappa \nabla T](http://chart.apis.google.com/chart?cht=tx&chl=%5Cmathbf%7BQ%7D%20%3D%20-%20%5Ckappa%20%5Cnabla%20T)
where _T_ is temperature and Q is heat flux. We also know (Cowie and McKee 1977)
![\kappa(T) \approx \kappa_0 T^{5/2}](http://chart.apis.google.com/chart?cht=tx&chl=%5Ckappa(T)%20%5Capprox%20%5Ckappa_0%20T%5E%7B5%2F2%7D) where 
![\kappa_0 \equiv 6.1 \times 10^{-7} \mathrm{erg} \; \mathrm{s}^{-1} \; \mathrm{K}^{-7/2} \; \mathrm{cm}^{-1}](http://chart.apis.google.com/chart?cht=tx&chl=%5Ckappa_0%20%5Cequiv%206.1%20%5Ctimes%2010%5E%7B-7%7D%20%5Cmathrm%7Berg%7D%20%5C%3B%20%5Cmathrm%7Bs%7D%5E%7B-1%7D%20%5C%3B%20%5Cmathrm%7BK%7D%5E%7B-7%2F2%7D%20%5C%3B%20%5Cmathrm%7Bcm%7D%5E%7B-1%7D)
 so we have:

![F_{internal \;  energy}  = - \kappa_0 T^{5/2} d_r T](http://chart.apis.google.com/chart?cht=tx&chl=F_%7Binternal%20%5C%3B%20%20energy%7D%20%20%3D%20-%20%5Ckappa_0%20T%5E%7B5%2F2%7D%20d_r%20T)

Since we know that this flux is happening through _evaporation_ (mass transfer) we can equivalently find: ![F_{mass} = F_{internal \; energy} / e_{int}](http://chart.apis.google.com/chart?cht=tx&chl=F_%7Bmass%7D%20%3D%20F_%7Binternal%20%5C%3B%20energy%7D%20%2F%20e_%7Bint%7D) where ![e_{int}](http://chart.apis.google.com/chart?cht=tx&chl=e_%7Bint%7D) is the specific internal energy.

This gives us:

![F_{mass} = - e_{int}^{-1} \kappa_0 T^{5/2} d_r T](http://chart.apis.google.com/chart?cht=tx&chl=F_%7Bmass%7D%20%3D%20-%20e_%7Bint%7D%5E%7B-1%7D%20%5Ckappa_0%20T%5E%7B5%2F2%7D%20d_r%20T)

# Step 2: Flux vector in terms of conservative variables

We need to know ![e_{int}](http://chart.apis.google.com/chart?cht=tx&chl=e_%7Bint%7D) and _T_ in terms of conservative variables. I'll be using the _eulerian_ conservative variables: _ρ_, _ρu_ and _ρe_. (_ρ_ is the mass density, _u_ is the fluid velocity and _e_ is the specific total energy.) 

The first is easy:

![e_{int} = [E - (p^2 (2M)^{-1})] M^{-1}](http://chart.apis.google.com/chart?cht=tx&chl=e_%7Bint%7D%20%3D%20%5BE%20-%20(p%5E2%20(2M)%5E%7B-1%7D)%5D%20M%5E%7B-1%7D) where _E_ is the total energy and _p_ is the radial momentum.

For the second, _T_, we'll want to express it in terms of ![e_{int}](http://chart.apis.google.com/chart?cht=tx&chl=e_%7Bint%7D). First we'll start with the ideal gas law:

![P / \rho = k_B T (\mu m_p)^{-1}](http://chart.apis.google.com/chart?cht=tx&chl=P%20%2F%20%5Crho%20%3D%20k_B%20T%20(%5Cmu%20m_p)%5E%7B-1%7D)

where _P_ is pressure, _ρ_ is the mass density, _μ_ is the dimensionless mean molecular weight. Then we'll use the equation of state:

![P = (\gamma - 1) \rho e_{int}](http://chart.apis.google.com/chart?cht=tx&chl=P%20%3D%20(%5Cgamma%20-%201)%20%5Crho%20e_%7Bint%7D)

where _γ_ is the adiabatic index.

This gives us: ![T = (\mu m_p / k_B) (\gamma - 1) e_{int}](http://chart.apis.google.com/chart?cht=tx&chl=T%20%3D%20(%5Cmu%20m_p%20%2F%20k_B)%20(%5Cgamma%20-%201)%20e_%7Bint%7D)

Putting this together we have the flux equation in terms of conservatives:

![F_{mass} = - e_{int}^{3/2} (\mu m_p / k_B)^{7/2} (\gamma - 1)^{7/2}  \kappa_0  d_r e_{int}](http://chart.apis.google.com/chart?cht=tx&chl=F_%7Bmass%7D%20%3D%20-%20e_%7Bint%7D%5E%7B3%2F2%7D%20(%5Cmu%20m_p%20%2F%20k_B)%5E%7B7%2F2%7D%20(%5Cgamma%20-%201)%5E%7B7%2F2%7D%20%20%5Ckappa_0%20%20d_r%20e_%7Bint%7D)

![F_{mass} = - (2/5) (\mu m_p / k_B)^{7/2} (\gamma - 1)^{7/2}  \kappa_0  d_r e_{int}^{5/2}](http://chart.apis.google.com/chart?cht=tx&chl=F_%7Bmass%7D%20%3D%20-%20(2%2F5)%20(%5Cmu%20m_p%20%2F%20k_B)%5E%7B7%2F2%7D%20(%5Cgamma%20-%201)%5E%7B7%2F2%7D%20%20%5Ckappa_0%20%20d_r%20e_%7Bint%7D%5E%7B5%2F2%7D)

![F_{mass} = - (2/5) (\mu m_p / k_B)^{7/2} (\gamma - 1)^{7/2}  \kappa_0  d_r [(E/M) - (p^2 (2M^2)^{-1})]^{5/2}](http://chart.apis.google.com/chart?cht=tx&chl=F_%7Bmass%7D%20%3D%20-%20(2%2F5)%20(%5Cmu%20m_p%20%2F%20k_B)%5E%7B7%2F2%7D%20(%5Cgamma%20-%201)%5E%7B7%2F2%7D%20%20%5Ckappa_0%20%20d_r%20%5B(E%2FM)%20-%20(p%5E2%20(2M%5E2)%5E%7B-1%7D)%5D%5E%7B5%2F2%7D)

For simplicity, I'll define the constant _C_:

![C \equiv (2/5) (\mu m_p / k_B)^{7/2} (\gamma - 1)^{7/2}  \kappa_0](http://chart.apis.google.com/chart?cht=tx&chl=C%20%5Cequiv%20(2%2F5)%20(%5Cmu%20m_p%20%2F%20k_B)%5E%7B7%2F2%7D%20(%5Cgamma%20-%201)%5E%7B7%2F2%7D%20%20%5Ckappa_0)

such that ![F_{mass} = - C d_r [(E/M) - (p^2 (2M^2)^{-1})]^{5/2}](http://chart.apis.google.com/chart?cht=tx&chl=F_%7Bmass%7D%20%3D%20-%20C%20d_r%20%5B(E%2FM)%20-%20(p%5E2%20(2M%5E2)%5E%7B-1%7D)%5D%5E%7B5%2F2%7D).

That's great. I still need the flux _vector_ (for all conservatives, not just mass) but I'll assume the mass flux also carries the other conservatives proportionally, such that:

![\mathbf{F} = F_{mass} (1, p/M, E/M)^T](http://chart.apis.google.com/chart?cht=tx&chl=%5Cmathbf%7BF%7D%20%3D%20F_%7Bmass%7D%20(1%2C%20p%2FM%2C%20E%2FM)%5ET) 

(where the first element is the mass flux, the 2nd element is the momentum flux and the 3rd element is the energy flux).

# Step 3: d_U F matrix
This is where things get messy. I want the matrix:

![\partial F_i / \partial U_j](http://chart.apis.google.com/chart?cht=tx&chl=%5Cpartial%20F_i%20%2F%20%5Cpartial%20U_j)
