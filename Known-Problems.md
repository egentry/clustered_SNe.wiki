Known Problems:
 - After the last SN, a reverse shock can travel to the central boundary.  When it hits the boundary, things become unreliable. Take the momentum at a time before this reverse shock gets all the way in (the last local maximum of momentum with respect to time should have happened sooner than this shock reaching the center).
 - Sometimes I get zone crossing, despite `CFL = 0.2 `. This suggests something strange might be happening with setting the mesh velocity, `w`.
 - Sometimes the dual-energy formalism is needed because cooling goes crazy (appears to lose 10x the original energy of a cell). Is this a problem in grackle? Is this my problem. (Note, anecdotally, this seems more common for hot cells; shouldn't their cooling time be long though?)
 - If there are no SNe, the gas cools hydrostatically.  As it cools, it can pass a cooling instability, causing fluctuations to develop.  Decreasing the CFL number can help fix this. Also, I compute one cooling rate (per timestep) to apply to [almost] all of the zones outside the shock. This forces all those zones to cool uniformly.
 - It'd be nice to start from cluster birth, to include pre-SNe feedback. But that creates a shock early on, which is obnoxious to evolve for ~10 Myr before the SNe begin.
 - While SNe are going off, many runs still reach temperatures that are unphysically high (e.g. 10^10 K). Conduction slowly lets these temperatures drop back down, but it only returns to physical values after the SNe are finished.  What's going on here? What bit of physics is missing?


Concerned about any of these issues? Send me an email and I'd be interested in talking.  Find a solution? Submit a PR.

