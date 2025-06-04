This year the OpenTURNS Users'Day will be held on **Friday 13 june 2025 9h30-17h00 at EDF Lab Saclay**.

EDF Lab Saclay is located in Boulevard Gaspard Monge, Palaiseau. See here to locate the site: https://www.google.fr/maps/place/EDF+Lab+Paris-Saclay/@48.7159083,2.1946009,17z/data=!3m1!4b1!4m6!3m5!1s0x47e678beda89e9cd:0xd5dc25575693ff25!8m2!3d48.7159083!4d2.1971758!16s%2Fg%2F11cjpck0pz

The slides will be in english and we will speak english if necessary.



To register: https://evenium.events/tbjxctcg


**Program**:

8h30-9h30: Breakfast

- 9h30-10h: *Introduction*, Th. Yalamas (Phimeca Chief Officer)
- 10h-11h: *The Surprisingly Overlooked Efficiency of Sequential Monte Carlo (and how to make it even more efficient)*, N. Chopin (ENSAE)
- 11h-12h: 
   - New Features of OpenTURNS 1.24 and 1.25 and of Persalys: J. Schueller (Phimeca).
   - New Features on conditional modelling: A. Dutfoy (EDF)
   - New Features on Quantile estimation: M. Baudin (EDF)
   - New API for Gaussian Process Approximation: S. Haddad (Airbus)
   - Focus on : *Adaptive Simulation Methods for Reliability*: L. Brevault \& M. Balesdent (ONERA)

12h-13h30: Lunch with Persalys demonstration (to be defined)

- 13h30 - 15h45: Studies OpenTURNS inside (1/2)
   - *Uncertainty Cat*: M. Legkovskis (University of Warwick).
   - *Essentially exact Bayesian estimation of the Gutenberg-Richter model - Application to the Elsinore fault*: P. Arroucau, G. Daniel (EDF TEGG), A. Dutfoy (EDF R\&D)
   - *Active learning and optimization under uncertainty using OpenTURNS*: Matthias De Lozzo, Clément Laboulfie (IRT Saint Exupéry)
   - *OpenTURNS module ICSCREAM: Identification of penalizing Configurations using SCREening And Metamodel*: J. Mure, V. Chabridon (EDF R\&D)
   - *Adaptation to flood hazard assessment of the ICSCREAM methodology for the screening, metamodeling and penalizing of uncertain factors*: M. Keller, F. Delcoigne, C. Goeury (EDF R&D)

15h45 - 16h15: Gourmet break

- 16h15 - 17h25: Studies OpenTURNS inside (2/2)
   - *Parameters Uncertainty for Metocean Analysis - Wave height time series analysis: calibration with respect to buoys observations and extreme value analysis*: G. Mehlman (EDF Renewables - EDF UK)
   - *Study of uncertainty propagation and sensitivity analysis in the simulation chain of an additive manufacturing process*: O. Braydi (PHIMECA) 
   - to be defined

Presentations will be available at https://github.com/openturns/presentation#openturns-presentations

**Abstracts**:

**The Surprisingly Overlooked Efficiency of SMC (and how to make it even more efficient)**: N. Chopin (ENSAE)

This talk will present an overview of SMC samplers, which are algorithms to sample recursively from a sequence of distribution, and approximate their normalising constants. As I shall explain, they are also useful when one wishes to sample from a single target distribution. 
I will also cover recent advances in SMC samplers, such as waste-free SMC (based on joint work with Hai-Dang Dau), and their connection to mirror gradient descent. I will also present briefly particles, a python package that may be used to implement SMC samplers.

**Active learning and optimization under uncertainty using OpenTURNS**: Matthias De Lozzo, Clément Laboulfie (IRT Saint Exupéry)

GEMSEO is an open source Python library to automate multidisciplinary processes, starting with multidisciplinary design optimization (MDO) ones. It relies on specialized libraries, such as OpenTURNS for design of experiments, machine learning and uncertainty quantification. Recently, it has been enhanced with optimization under uncertainty and active learning capabilities. To do this, GEMSEO uses OpenTURNS features in an advanced way, such as polynomial chaos expansion, Gaussian process regression and iterative estimation of statistics. In this presentation, we briefly recall what GEMSEO is, describe the new features and illustrate the latter on two use cases. The first one is an academic MDO problem consisting in maximizing the range of an aircraft under constraints and uncertainties, while the second one consists in estimating the 10% quantile of a material's strength for fail safe structures. We end the presentation with the use of surrogate-based control variates, which has enabled us to estimate sampling statistics more accurately, including sensitivity indices.


**Uncertainty Cat**: M. Legkovskis (University of Warwick). 

UncertaintyCat is an interactive application designed to make Uncertainty Quantification (UQ) accessible to everyone! Whether you're an engineer, data scientist, or researcher, UncertaintyCat simplifies complex UQ techniques, providing AI-driven insights and a user-friendly interface.

**Essentially exact Bayesian estimation of the Gutenberg-Richter model - Application to the Elsinore fault**: P. Arroucau, G. Daniel (EDF TEGG), A. Dutfoy (EDF R\&D)

Probabilistic Seismic Hazard Assessment (PSHA) studies estimate the probability of earthquake-induced ground motion exceeding a specified threshold, based on an earthquake occurrence law and a magnitude distribution law for the region under consideration. These laws can be fitted to data collected in a seismic catalog: these fits are purely statistical and incorporate no physical information. 

More and more PSHA studies are focusing on a particular site and fitting seismic recurrence models caused by a particular fault. It is possible to incorporate geological knowledge related to the fault concerned into the estimation of recurrence models: the average slip rate of the fault and the rate of release of seismic energy.
We adopt a Bayesian approach that takes into account prior information on geological parameters, provided by the expert. The Bayesian approach readjusts the prior laws by taking into account information from the seismic catalog data. We calculate the normalization constant of the posterior laws, thus avoiding the use of MCMC-type algorithms whose parameterization is tricky.

We apply the approach to the Elsinore fault (USA). The results are compared with those obtained by maximizing the likelihood of a model on seismic catalog data without additional information on seismic parameters.

**Parameters Uncertainty for Metocean Analysis - Wave height time series analysis: calibration with respect tobuoys observations and extreme value analysis**: G. Mehlman (EDF Renewables - EDF UK)

Wave height is a key parameter for site assessment and design of the future asset we intend to build. Several datasets are available to gather the timeseries required for the study of normal and extreme conditions. In-situ buoy measurements are the most trusted sources of data but are limited in space and time. Reanalysis datasets are then used to have a longer period at different locations after a calibration with the buoy data. The project aims at quantifying the uncertainty on the final wave height used for normal conditions, by looking at the propagation of the sensors error and the uncertainty in the Linear Model used for calibration. The results are then used to estimate the uncertainty on the return period for the extreme events analysis. OpenTURNS is used to first assess the uncertainty on the Linear Model and then to perform the extreme events analysis. 

**OpenTURNS module ICSCREAM: Identification of penalizing Configurations using SCREening And Metamodel**: J. Mure, V. Chabridon (EDF R\&D)

In the framework of risk assessment in nuclear accident analysis, best-estimate computer
codes, associated to a probabilistic modeling of the uncertain input variables, are used
to estimate safety margins. A first step is often to identify the critical configurations (or
penalizing, in the sense of a prescribed safety margin) of several input parameters (called
“scenario inputs”), under the uncertainty on the other input parameters. However, the
large CPUtime cost of most of the codes involves to develop highly efficient strategies.
To achieve it with a very large number of inputs and from a small-size sample of simula-
tions, a specific and original methodology, called ICSCREAM (Identification of penalizing
Configurations using SCREening And Metamodel), has been proposed. The screening
of influential inputs is based on an advanced global sensitivity analysis indices, namely
the Hilbert-Schmidt Independence Criterion. Then, a Gaussian process metamodel is
sequentially built and used to estimate, within a Bayesian framework, the conditional
probabilities of exceeding a high-level threshold, according to the scenario inputs. The
efficiency of this methodology is illustrated on a high-dimensional (hundred inputs) use
case simulating an accident of primary coolant loss in a pressurized water reactor. The
study focuses on the peak cladding temperature (PCT) and critical configurations are
defined by exceeding the 90%-quantile of PCT.

**Adaptation to flood hazard assessment of the ICSCREAM methodology for the screening, metamodeling and penalizing of uncertain factors**: M. Keller, F. Delcoigne, C. Geiury (EDF R&D) 

This work aims to develop generic and operational methods for flood risk assessment and its relationship to human systems and activities. Specifically, we deal with the probabilistic quantification of flooding risk , which is crucial for power plants. Indeed, EDF must comply with constraints, which imply demonstrating the resilience of its power plants with respect to penalizing scenarios, and the definition of such scenarios.

To address these challenges, a R&D task force was formed with the experts in charge of maintaining and developing the open-source openTELEMAC  hydro-informatic system for use in the field of free-surface flows, on the one hand, and those involved with the development of UQ methodologies for industrial risk assessment, and their implementation in Open TURNS, on the other hand. Our first action was to test and adapt the ICSCREAM methodology, initially developed for the definition of penalizing scenarios in thermohydraulic assessment, to the context of hydraulic flooding risk, in comparison with the current methodology. We summarize our findings in this talk.

**Study of uncertainty propagation and sensitivity analysis in the simulation chain of an additive manufacturing process**: O. Braydi (PHIMECA)

Safran Additive Manufacturing Campus engaged Phimeca to develop an uncertainty propagation chain based on a hybrid simulation model for the additive manufacturing process. The objective was to identify the most influential parameters in the model and thereby gain better control over the process. The hybrid model consists of two intermediate models. The inputs of the first model are scalar values, and its outputs are correlated 3D fields. These output fields serve as the inputs for the second model, which produces scalar parameters as final outputs. Phimeca conducted the study and developed several Python scripts, mainly using the OpenTURNS library, to construct probabilistic models for the uncertain scalar input parameters, design and compute a Design of Experiments (DoE) to build and validate a Kriging metamodel that replaces the first intermediate model, and approximate the second model using a combination of Principal Component Analysis (PCA) and Polynomial Chaos Expansion (PCE) metamodeling. Finally, two sensitivity analyses were performed: a Sobol sensitivity analysis for the first model, and a Shapley sensitivity analysis for the second model, using the otshapley module.


