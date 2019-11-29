# OpenTURNS is at SIAM UQ 2020

At the upcoming SIAM UQ conference 2020, held at Garching/Munich, Germany, March 24-27 2020, we are organising a minisymposium with the title "The OpenTURNS software for Uncertainty Quantification".

https://siam-uq20.ma.tum.de

OpenTURNS is an open source library for uncertainty propagation by probabilistic methods. Developed by a partnership of five industrial companies (EDF, Airbus, Phimeca, IMACS and ONERA), it benefits from a strong practical feedback. Classical algorithms of UQ are available: central dispersion, probability of exceedance, sensitivity analysis, metamodels and stochastic processes. Developed in C++, OpenTURNS is also available as a Python module and has gained maturity thanks to more than 10 years of development. The goal of this minisymposium is to gather the OpenTURNS community and get an overview of the trends within the software, the associated research topics and its industrial uses.

Organizers

* Michaël Baudin, EDF R&D, 6, quai Watier, 78401, Chatou Cedex - France, michael.baudin@edf.fr
* Thibault Delage, EDF R&D, 6, quai Watier, 78401, Chatou Cedex - France, thibault.delage@edf.fr	

## Overview of OpenTURNS, its new features and its graphical user interface

* Authors : Michaël Baudin, Thibault Delage, Anne Dutfoy, Anthony Geay, Ovidiu Mircescu, Aurélie Ladier, Julien Schueller and Antoine Dumas.
 * Institution : EDF
 * Country : France
 * Email : michael.baudin@edf.fr, thibault.delage@edf.fr, anne.dutfoy@edf.fr, anthony.geay@edf.fr, ovidiu.mircescu@edf.fr, ladier@phimeca.com, schueller@phimeca.com, dumas@phimeca.com
 * Speaker : Michaël Baudin

### Summary

The statistical characterization of the output of a system subject to uncertain inputs is the core of OpenTURNS, an open source library for uncertainty propagation by probabilistic methods. In the first part, the new features in the library will be presented, which include sequential statistical estimators for the mean and the estimation of Sobol' indices based on asymptotics statistics. We will also review the new calibration algorithms which are based on least squares and bayesian MAP estimators. In the second part, we review the new features in the open source GUI PERSALYS which can take into account for statistical dependencies based on copulas (and estimate its parameters). Moreover, we will present how the GUI can propagate the uncertainties through a one dimensional field function and provide interactive graphical tools using Paraview and the High Density Region dimension reduction algorithm.

## Uncertainties in Civil Engineering: a FE-model calibration process for Cultural Heritage applications

 * Authors : Vladimir Cerisano Kovačević, Michele Betti
 * Institution : Kobe Innovation Engineering and University of Florence
 * Country : Italy
 * Email : vladimir.kovacevic@kobe-ie.com, michele.betti@unifi.it
 * Speaker : Vladimir Kovacevic

### Summary

Since the assessment of the vulnerability of existing and/or historical structures requires the support of a numerical model (usually built by using the finite element technique), the quantification or the reduction of the effects introduced by the unavoidable uncertainties is essential in order to provide effective computational predictions of their structural behavior. Uncertainties affecting civil structures can be grouped in two main categories: aleatory and epistemic. The first group is typically affected by the randomness of the natural phenomena; the second group considers the inaccuracy due to the lack-of-knowledge. While aleatory uncertainties are typically irreducible, the epistemic uncertainties are potentially reducible since they are due to roughness in modeling the overall physical environment. In this respect, experimental tests can offer support in order to reduce uncertainties on the physical behavior: the outcome of the numerical analyses should match the observed condition and, eventually, the damage pattern, or the testing data that can be retrieved from the actual structure. In this paper, a workflow developed inside an open source environment, based on EDF’s salome_meca, code_aster, OpenTURNS and Python libraries, is presented with the aim to describe the whole process constituting the finite element model calibration. This calibration is fundamental in existing structures and, to some extent, represents a digital twin of the object which should be able to both replicate the current condition of the structure and to predict its physical behavior in extreme conditions (f.i. under earthquake loads). Some illustrative case studies in the field Cultural Heritage Structures are eventually discussed.

## Using OpenTURNS for surrogate modeling in the context of uncertainty reduction and data assimilation for 1D and 2D hydrodynamics

 * Authors : S. Ricci (CECI, CERFACS/CNRS-5318), M. De Lozzo (IRT), S. El Garroussi (CECI, CERFACS/CNRS-5318), N. Goutal (EDF-LNHE, LHSV), D. Lucor (LIMSI), I. Mirouze (CECI, CERFACS/CNRS-5318)
 * Institution : CERFACS, IRT, EDF, LIMSI
 * Country : France
 * Email : ricci@cerfacs.fr, matthias.delozzo@irt-saintexupery.com, Siham.ElGarroussi@cerfacs.fr, nicole.goutal@edf.fr, didier.lucor@limsi.fr, mirouze@cerfacs.fr
 * Speaker : Sophie Ricci

### Summary

River hydraulic models are used for environmental risk assessment associated to flooding and consequently, inform decision support systems for civil security needs. Uncertainties in model input such as friction, hydrologic inflows and bathymetry translate into uncertainties in model output, also called quantity of interest, such as water level, discharge and velocity, thus limiting the use of deterministic approach. An ensemble-based approach is often favored as it provides a statistical description of the hydraulic variables, given statistical assumptions on the inputs. Appreciating the dependency of the model output from model input and investigating how important is each model input in determining its output is provided using sensitivity analysis tools which rely on the classical Monte Carlo approach, known for its robustness but slow convergence and large associated computational cost. This cost is significantly reduced when surrogate models are used, without loss of accuracy. The merits of this strategy were shown in several studies using OpenTURNS and will be discussed here. Finally, the uncertainty quantification ensemble framework is naturally compatible with ensemble-based data assimilation methods such as Ensemble Kalman filter that aim at reducing the uncertainty. As the consequence, the use of surrogate models for data assimilation as well as the combination of OpenTURNS functionalities with those of data assimilation dedicated libraries will also be discussed.  

## Generating random waveforms for stochastic tsunami computations using OpenTURNS

 * Authors : Luca Arpaia, Jeremy Rohmer, Anne Lemoine and Rodrigo Pedreros
 * Institution : BRGM
 * Country : FRANCE
 * Email : l.arpaia@brgm.fr; J.Rohmer@brgm.fr, a.lemoine@brgm.fr, r.pedreros@brgm.fr
 * Speaker : Luca Arpaia

### Summary

Many studies for near field earthquake-induced tsunami simulations have shown that the spatial distribution of the fault slip can have a significant impact on the nearshore wave propagation and ultimately on the wave height at some sensible locations. However fault's rupture is a complex phenomenon which depends on pre-rupture stress condition, geometrical setting and frictional property of the fault, which are largely unknown. In the present study, we model the slip spatial field on the fault as a random field [Mai and Beroza, 2002]. Instead of resorting to the classical Gaussian assumption, random slip patterns are modelled with a joint lognormal distribution to account for the fact that the probability of negative values is zero. The Karhunen-Loeve (KL) expansion is used to generate the slip patterns [Gonzalez et al., 2016] while the ocean free surface displacement is computed by means of the Okada solution of an elastic dislocation problem. Finally, wave propagation is performed by solving numerically the non-linear shallow water equations. The interest is to compactly represent the mapping between a variable of interest at the coast Y and the vector of the input random variables (the coefficients of the KL expansion) through the generalized Polynomial Chaos Expansion (gPCE) implemented in the software OpenTURNS [Baudin et al., 2015]. The gPCE surrogate is tested on idealized one-dimensional benchmarks as well as on the historical event of the 1755 Lisbonne tsunami.

