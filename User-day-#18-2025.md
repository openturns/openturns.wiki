This year the OpenTURNS Users'Day will be held on **Friday 13 june 2025 9h30-17h00 at EDF Lab Saclay**.

EDF Lab Saclay is located in Boulevard Gaspard Monge, Palaiseau. See here to locate the site: https://www.google.fr/maps/place/EDF+Lab+Paris-Saclay/@48.7159083,2.1946009,17z/data=!3m1!4b1!4m6!3m5!1s0x47e678beda89e9cd:0xd5dc25575693ff25!8m2!3d48.7159083!4d2.1971758!16s%2Fg%2F11cjpck0pz

The slides will be in english and we will speak english if necessary.



To register: https://evenium.events/tbjxctcg


**Program**:

8h30-9h30: Breakfast

- 9h30-10h: *Introduction*, Th. Yalamas (Phimeca Chief Officer)
- 10h-11h: *Sequential Monte Carlo methods*, N. Chopin (ENSAE)
- 11h-12h: 
   - New Features of OpenTURNS 1.24 and 1.25 and of Persalys: J. Schueller (Phimeca).
   - New Features on conditional modelling: A. Dutfoy (EDF)
   - New API for Gaussian Process Approximation: S. Haddad (Airbus)
   - Focus on : *Adaptive Simulation Methods for Reliability*: L. Brevault \& M. Balesdent (ONERA)

12h-13h30: Lunch with Persalys demonstration (to be defined)

- 13h30 - 15h45: Studies OpenTURNS inside (1/2)
   - *Essentially exact Bayesian estimation of the Gutenberg-Richter model - Application to the Elsinore fault*: P. Arroucau, G. Daniel (EDF TEGG), A. Dutfoy (EDF R\&D)
   - *Uncertainty Cat*: M. Legkovskis (University of Warwick).
   - to be defined
   - to be defined
   - to be defined

15h45 - 16h15: Gourmet break

- 16h15 - 17h25: Studies OpenTURNS inside (2/2)
   - *Parameters Uncertainty for Metocean Analysis: linear regression model between wave height observations and model*: G. Mehlman (EDF Renewables - EDF UK)
   - to be defined
   - to be defined


Presentations will be available at https://github.com/openturns/presentation#openturns-presentations

**Abstracts**:

**Uncertainty Cat**: M. Legkovskis (University of Warwick). 

UncertaintyCat is an interactive application designed to make Uncertainty Quantification (UQ) accessible to everyone! Whether you're an engineer, data scientist, or researcher, UncertaintyCat simplifies complex UQ techniques, providing AI-driven insights and a user-friendly interface.

**Essentially exact Bayesian estimation of the Gutenberg-Richter model - Application to the Elsinore fault**: P. Arroucau, G. Daniel (EDF TEGG), A. Dutfoy (EDF R\&D)

Probabilistic Seismic Hazard Assessment (PSHA) studies estimate the probability of earthquake-induced ground motion exceeding a specified threshold, based on an earthquake occurrence law and a magnitude distribution law for the region under consideration. These laws can be fitted to data collected in a seismic catalog: these fits are purely statistical and incorporate no physical information. 

More and more PSHA studies are focusing on a particular site and fitting seismic recurrence models caused by a particular fault. It is possible to incorporate geological knowledge related to the fault concerned into the estimation of recurrence models: the average slip rate of the fault and the rate of release of seismic energy.
We adopt a Bayesian approach that takes into account prior information on geological parameters, provided by the expert. The Bayesian approach readjusts the prior laws by taking into account information from the seismic catalog data. We calculate the normalization constant of the posterior laws, thus avoiding the use of MCMC-type algorithms whose parameterization is tricky.

We apply the approach to the Elsinore fault (USA). The results are compared with those obtained by maximizing the likelihood of a model on seismic catalog data without additional information on seismic parameters.