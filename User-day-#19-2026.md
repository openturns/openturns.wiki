This year the OpenTURNS Users'Day will be held on **Friday 12 june 2026 9h00-17h00 at EDF Lab Saclay**.

EDF Lab Saclay is located in Boulevard Gaspard Monge, Palaiseau. See here to locate the site: https://www.google.fr/maps/place/EDF+Lab+Paris-Saclay/@48.7159083,2.1946009,17z/data=!3m1!4b1!4m6!3m5!1s0x47e678beda89e9cd:0xd5dc25575693ff25!8m2!3d48.7159083!4d2.1971758!16s%2Fg%2F11cjpck0pz

The slides will be in english and we will speak english if necessary.



To register: https://evenium.events/1g0jctgu/


**Program**:

8h30-9h30: Breakfast

- 9h30-10h: *Introduction*, E. Decossin, EDF R&D, Information Technology Program Manager
- 10h-11h: *Brief introduction to conformal prediction, with a discussion for computer experiments*, S. da Veiga (ENSAI)
- 11h-12h30: 
   - *New Features of OpenTURNS 1.26 and 1.27 and of Persalys*, J. Schueller (PhiMeca).
   - Focus on: *FCE: orthonormal basis or not? The OpenTURNS capabilities*, A. Dutfoy (EDF)
   - Focus on: *Optimization with OpenTURNS*, M. Balesdent, L. Brevault (ONERA)
   - Focus on: *Benchmarking integration features in OpenTURNS*, M. Baudin, P. Borel and F. Husson (EDF)

12h30-14h: Lunch with Persalys demonstration (to be defined)

- 14h - 16h30: Studies OpenTURNS inside (1/2)
   - *Sequential Design of Experiments using the LOLA-Voronoi Algorithm*, M. Sahlke (Airbus)
   - *Polynomial chaos expansion for creating a monitoring indicator for hydroelectric turbines*, M. Baudin and JC. Clément (EDF)
   - *Reliability of penstock pipes: estimation of complex probabilities of failures*, A. Dumas (Phimeca), Ph. Bryla, E. Ardillon (EDF)
   - *othpc: OpenTURNS meets High-Performance Computing*, E. Fekhari (EDF)
   - *otmeshing: Meshing capabilities in high dimension*, R. Lebrun (Airbus), J. Schueller (PhiMeca)
   - *Management uncertainties through structural test pyramid for composite structures*, E. Donfack Siewe (Airbus, Onera)


16h30: Gourmet break

Presentations will be available at https://github.com/openturns/presentation#openturns-presentations

**Abstracts**:

**Brief introduction to conformal prediction, with a discussion for computer experiments**, S. da Veiga (ENSAI).

Conformal prediction has emerged recently as a promising and popular framework for producing confidence intervals around predictions with no assumptions on the data distribution and without relying on asymptotics on the number of observations. In this talk we will start by introducing the basics of conformal prediction, and discuss the numerous extensions that have been proposed to widen its practical applicability and computability (cross-validation, adaptivity, asymmetry, …). We will also discuss open questions related to how it can be applied or not in the field of computer experiments.

**Benchmarking integration features in OpenTURNS**, M. Baudin, P. Borel and F. Husson (EDF).

This presentation provides a systematic benchmark of the multidimensional integration methods available in the OpenTURNS library. We evaluate the efficiency of various algorithms specifically for expectation estimation and polynomial chaos expansion. The analyzed methods range from classical Monte Carlo and Latin Hypercube Sampling to quasi-Monte Carlo (QMC) sequences and Smolyak quadratures. To assess their performance, we utilize a standardized collection of 16 test problems, including the Ishigami and G-Sobol' functions. The algorithms are compared based on their absolute estimation error relative to the sample size and overall sampling time. Our Borda score analysis demonstrates that QMC with the Sobol' sequence and Gauss quadrature generally provide the highest accuracy. The study also highlights practical user considerations, such as domain constraints, weighting functions, and sequence adaptation. Finally, we outline current software limitations and propose future improvements, such as integration into the otbenchmark module.

**Sequential Design of Experiments using the LOLA-Voronoi Algorithm**, M. Sahlke (Airbus)

This presentation explores an adaptive Design of Experiments method that sequentially generates new sample points based on model responses. It explains how the algorithm uses Voronoi tessellation to mathematically identify and explore undersampled regions in the input space. Finally, it details how the method evaluates model non-linearity to efficiently concentrate sampling in highly complex areas.

**Polynomial chaos expansion for creating a monitoring indicator for hydroelectric turbines**, M. Baudin and JC. Clément (EDF).

This project aims to design a monitoring indicator for hydroelectric turbines by replacing a slow physical model with a fast an accurate polynomial chaos metamodel. A probabilistic approach was used to manage uncertain parameters, requiring thousands of supercomputer simulations to build a training database while overcoming convergence failures in extreme operating regimes. Logarithmic data transformations ensured strictly positive physical outputs, and sensitivity analysis identified eccentricity and clearance as the primary drivers of maximum pressure. The study demonstrates that large Monte-Carlo sampling outperforms quadrature methods, which fail by concentrating calculations in unstable zones. Finally, propagating uncertainty through the validated metamodel establishes reliable monitoring thresholds, with conformal prediction proposed to provide statistically valid confidence intervals in future diagnostics.

**Reliability of penstock pipes: estimation of complex probabilities of failures**, A. Dumas (Phimeca), Ph. Bryla, E. Ardillon (EDF)

A probabilistic model for penstock integrity assessment has been implemented in the Persalys tool. This model takes into account uncertainties and scatter of input data concerning material characteristics and pipe wall thinning due to corrosion. Two different failure criteria have been implemented : the 1st one is a plastic collapse criterion, whereas the 2nd criterion also considers ruptures due to the presence of manufacturing planar flaws.
Many penstock configurations can be considered, and among them, some result in probability estimates that are relatively difficult to obtain. The performance function has several failure zones (brittle and ductile failure modes), which makes the application of methods such as the subset sampling ineffective. This presentation will detail these specific calculation cases, the resulting challenges, and the correct estimation solutions using the method FORM enhanced by a guided multi-start strategy and importance sampling.

**Management uncertainties through structural test pyramid for composite structures**, E. Donfack Siewe (Airbus - Onera)

This work develops a multiscale framework using Random Fields to capture spatial variability in composite interfaces, identifying material parameters through Bayesian calibration (ABC-KNN). It is applied to an Airbus stiffened panel to evaluate how local material heterogeneity influences debonding and buckling performance compared to traditional deterministic models.

**othpc: OpenTURNS meets High-Performance Computing**, E. Fekhari (EDF)

othpc is a simple Python tool that facilitates the evaluation of numerical models on a SLURM-based high-performance computing (HPC) facility. The package enables the direct application of OpenTURNS' uncertainty quantification methods to computationally costly numerical models deployed on HPC (e.g., FEM or CFD models).

**PCE: orthonormal basis or not? The OpenTURNS capacities**, A. Dutfoy (EDF)

The PCE meta-model involves projecting a model onto a Hilbert space orthogonal to the input distribution. This method requires the selection of a projection space, a basis for that space, and a method for calculating the coefficients. OpenTURNS supports the implementation of this method and offers several strategies. In this presentation, we illustrate two strategies that use either an orthonormal or a non-orthonormal basis.
