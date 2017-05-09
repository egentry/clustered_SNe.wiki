Why do some runs fail with errors?
 - Some seeds cause problems.  Ideally I would track down all of these bugs, but that's pretty non-trivial.  For now, try lowering the CFL value. If that doesn't work, try adding more cells (increase the resolution).  If that doesn't work, try a different seed (look for one that is more stable --- clearly this is less ideal). If that doesn't work, try fiddling with the overall size of the computational domain.
 - Ideally I would like to track down all the bugs, but that's non-trivial. If you find a bug, please submit a PR!


What do all these branches mean?
 - See [Description of Branches](https://github.com/egentry/clustered_SNe/wiki/Description-of-Branches)