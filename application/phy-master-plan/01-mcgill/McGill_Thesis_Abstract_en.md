# Bayesian Hierarchical Inference of the Dark Matter Halo Concentration–Mass Relation from MaNGA Disk Galaxy Rotation Curves

Hongyi Xu  
Department of Physics, University of Toronto

## Abstract

Cosmological simulations predict that more massive dark matter halos are less centrally concentrated. We investigated how well gas velocity maps constrain halo mass and concentration in individual disk galaxies and whether the inferred population relation follows the predicted trend.

We fit empirical rotation curves to two-dimensional hydrogen-alpha velocity maps from the Mapping Nearby Galaxies at Apache Point Observatory (MaNGA) survey to identify disks with well-ordered rotation. For each selected galaxy, we modeled the gravitational contributions of the stellar bulge, stellar disk, and Navarro–Frenk–White halo to the rotation curve and included a correction for gas pressure support. We used the empirical stellar-to-halo mass relation to set the halo mass prior, leaving the concentration prior independent of halo mass so that the individual fits imposed no concentration–mass trend. We then used the No-U-Turn Sampler in PyMC 5 to draw Markov chain Monte Carlo (MCMC) samples from the joint posterior of all model parameters.

Of the 1,234 galaxies we modeled, 620 nearby late-type disk galaxies passed our checks on MCMC convergence, goodness of fit, and the posterior correlation between halo mass and concentration. Over the observed radii, different combinations of mass and concentration can produce similar rotation curves. The allowed values often trace a narrow, curved band. To preserve its shape, we used each galaxy’s paired draws directly in the population fit, reweighting them by importance sampling to account for the priors in the individual fits.

With disk inclinations fixed at their photometric estimates, we found a logarithmic slope of −0.093 (95% credible interval, −0.146 to −0.042), consistent with the predicted decrease in concentration with increasing halo mass. The fitted scatter in concentration at fixed halo mass was 0.237 dex. The limited radial coverage of the velocity maps leaves some uncertainty in individual halo parameters, so we interpret the fitted scatter as an upper limit on the true halo-to-halo scatter for these regularly rotating disks.
