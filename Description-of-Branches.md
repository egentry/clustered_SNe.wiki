# What are all those branches for?

In general, any time I push a public branch, I probably won't ever merge it into the `master` branch.  These branches are meant to provide alternative functionality. These branches aren't necessarily better than the `master` branch; they simply solve different problems.

## Branch-by-branch description
Alternative feedback branches
 - `feedback-reference` : effectively a clone of `master`. This just gives me a "pinned" version for my feedback prescription comparison paper. Main notable difference is that the initial temperature is set to the equilibrium temperature for n ~ 1, Z = Z_solar (about 167 K)
 - `keller` : an implementation of Keller et al. (2014), an approach for tracking an unresolved multiphase fluid
 - `shutoff-cooling` : an implementation of Stinson et al. (2006), a prescription that temporarily turns off cooling for certain zones following each SN
 - `pure-momentum` : an implementation of the SN feedback prescription described by Goldbaum et al. (2016), which reverts to momentum-driven feedback at high cell masses (effectively low resolution).  Despite the name, it does not only inject momentum; it still injects 1e51 ergs of energy.

General branches
 - `gravity` : adds self-gravity (and optionally a hand-specified radially symmetric gravitational potential). This was requested by the referee of my first clustered SNe paper.
 - `MPI` : a partial implementation of adding MPI parallelism.  This is **mostly, but not completely** working.  When strong shocks pass from one CPU to another, they lose some strength.  This seems to indicate that I'm not passing enough/correct information between CPUs. If you want to get it working, maybe try looking at my boundary/ghost-cell routines + logic. In any event, this 1D problem is not ideally suited for parallelism, so MPI functionality is more of a pain than its worth (with respect to future development). Therefore, I never plan to merge this into master, even if you do get the MPI working perfectly.


## How up-to-date are these branches?
In general, I won't be pushing every update / bug-fix to every branch -- that's just too much of a hassle.  Instead, I'll probably only add patches that specifically relevant to that branch.  So core c++ functionally will probably get patched as needed, but python analysis routines will probably not be.

## Disclaimer
I don't care enough about these branches to ensure that they are stable + up-to-date.  Always run test problems on a branch before trusting it, and always check the commit history before assuming that a specific branch received a specific patch.  In general, these branches are provided for the sake of transparent science, not as a supported product.