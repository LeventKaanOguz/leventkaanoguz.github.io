---
title: Quarkonium-System
description: A C++ engine for quark-model spectroscopy with Gaussian bases, with fits of potential models to the measured states and a statistical comparison of the models.
category: research
importance: 1
github: LeventKaanOguz/Quarkonium-System
---

Quarkonium-System solves non-relativistic and relativized (Godfrey–Isgur type) quark-model Hamiltonians by expanding
the wave function in Gaussians (E. Hiyama's Gaussian Expansion Method). It grew out of my PHYS 400 thesis under
Prof. Altuğ Özpineci, with whom it is developed.

- **Two-body systems** (charmonium, bottomonium, B_c): potential models with several forms of the running coupling and of
  the spin interaction, fitted to the states listed by the Particle Data Group.
- **Predictions:** states outside the fit, leptonic and two-photon decay widths, and the B_c spectrum.
- **Statistics:** theory uncertainties, information criteria, cross-validation, bootstrap, MCMC and model averaging.
- **Few-body systems:** a correlated-Gaussian solver for baryons and multiquark configurations.

The source code, the analysis report and the citation information are in the
[GitHub repository](https://github.com/LeventKaanOguz/Quarkonium-System).
