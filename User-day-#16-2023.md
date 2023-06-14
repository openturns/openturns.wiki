This year the OpenTURNS Users'Day will be held on **Friday 23 june 2023 9h30-17h00  at EDF Lab Saclay**.

EDF Lab Saclkay is located in Boulevard Gaspard Monge, Palaiseau. See here to locate the site: https://www.google.fr/maps/place/EDF+Lab+Paris-Saclay/@48.7159083,2.1946009,17z/data=!3m1!4b1!4m6!3m5!1s0x47e678beda89e9cd:0xd5dc25575693ff25!8m2!3d48.7159083!4d2.1971758!16s%2Fg%2F11cjpck0pz

The slides will be in english and we will speak english if necessary.

Here is the Discourse announce: https://openturns.discourse.group/t/user-day-2023-16/275

To register: https://site.evenium.net/7cqkcj9w/registration



**Program**:

8h30-9h30: Breakfast

- 9h30-10h: *Introduction*, E. Décossin (EDF R&D Information Technology Manager)
- 10h-11h: *Surrogate-based adaptive techniques for reliability analysis – Challenges, benefits and limitations*, JM. Bourinet (SIGMA Clermont)
- 11h-12h: 
   - *New features in OpenTURNS*, J. Schueller (PhiMECA), A. Dutfoy (EDF)
   - *New features in Persalys*, J. Schueller (PhiMECA)
   - *oteclm:  OpenTURNS module for the Extended Common Load Method*, V. Rychkov, A. Dutfoy (EDF)

12h-13h30: Lunch with Persalys demonstration (M. Baudin)

- 13h30 - 15h45: Studies OpenTURNS inside (1/2)
   - *Automotive Reliability Engineering with OpenTURNS : From Car Data to Validation Plan*, N. Bachelier (Renault)
   - *Efficient estimation of multiple expectations with the same sample by adaptive importance sampling and control variates*, J. Demange-Chryst (ONERA),
   - *Using OpenTURNS for probabilistic modeling in the case of dependent inputs. Application to a study of the impact of climate on aviation*, S. Salles (CERFACS)
   - *How GEMSEO uses OpenTURNS for multidisciplinary problems*, M. de Lozzo (IRT St Exupery)
   - *A digital twin of the Grand'Maison thrust bearing*, N. Tardieu (EDF)

15h45 - 16h15: Gourmet break with Persalys demonstration (M. Baudin)

- 16h15 - 17h: Studies OpenTURNS inside (2/2)
   - *Uncertainty analysis of single- and multiple-size-class frazil ice models*, F. Souillé (EDF)
   - *Info-gap robustness assessment of reliability evaluations using several OpenTURNS features*, A. Ajenjo (EDF)


Presentations will be made available at https://github.com/openturns/presentation#openturns-presentations

**Abstracts**:

**Surrogate-based adaptive techniques for reliability analysis – Challenges, benefits and limitations**, JM Bourinet (SIGMA Clermont)

Analyzing the behavior of systems in several fields of engineering is often based on costly-to-evaluate physical models. If the reliability of such systems is of interest, the computational cost precludes the use of Monte Carlo sampling techniques and their variants. Solutions based on approximations of the true physical models are often advocated in such a context, for the sake of computational efficiency.

Several types of approximations are available and most of them have been applied for reliability analysis over the past decades. All the techniques are based on some hypotheses about the form of the approximation, which makes them more or less suitable for the reliability problem to solve. These approximation techniques are also often used in an adaptive scheme, in order to construct an approximation of great accuracy at a reasonable number of evaluations of the true and expensive model.

The talk will first provide a review of problems which are challenging to solve with surrogate-based methods. The complexity of these problems arises from several potentially combined sources: dimensionality of the input space, nonlinearity of the limit-state function, lack of smoothness of the limit-state surface, etc. In a second part, I will address the use of kernels in adaptive schemes to solve the reliability analysis of some of the challenging problems presented earlier. The focus will be put on support vector regression, with a clear link to Gaussian process emulators a.k.a. kriging. The talk will illustrate the benefits of kernel-based adaptive methods with efforts made at several levels: application of sampling-based techniques for the selection of new learning points, fine tuning of surrogate models and parallel/GPU-accelerated computations. Limitations and perspectives of such approaches will also be evoked.

**Uncertainty analysis of single- and multiple-size-class frazil ice models**, F. Souille (EDF) 

Models that can predict temperature and ice crystal formation (frazil) in water are important for river and coastal engineering. Indeed, frazil has direct impact on submerged structures and often precedes the formation of ice cover. In this paper, an uncertainty analysis of two mathematical models that simulate supercooling and frazil is carried out within a probabilistic framework using OpenTURNS. The presented methodology offers new insight into the models and their parameterization.

 **Efficient estimation of multiple expectations with the same sample by adaptive importance sampling and control variates**, J. Demange-Chryst (ONERA).

Some classical uncertainty quantification problems require the
estimation of multiple expectations. Estimating all of them accurately
is crucial and can have a major impact on the analysis to perform, and
standard existing Monte Carlo methods can be costly to do so. We propose
in this presentation a new procedure based on importance sampling and
control variates for estimating more efficiently multiple expectations
with the same sample. We first show that there exists a family of
optimal estimators combining both importance sampling and control
variates, which however cannot be used in practice because they require
the knowledge of the values of the expectations to estimate. Motivated
by the form of these optimal estimators and some interesting properties,
we therefore propose an adaptive algorithm. The general idea is to
adaptively update the parameters of the estimators for approaching the
optimal ones. We suggest then a quantitative stopping criterion that
exploits the trade-off between approaching these optimal parameters and
having a sufficient budget left. This left budget is then used to draw a
new independent sample from the final sampling distribution, allowing to
get unbiased estimators of the expectations. We show how to apply our
procedure to sensitivity analysis, by estimating Sobol' indices and
quantifying the impact of the input distributions. Finally, realistic
test cases show the practical interest of the proposed algorithm, and
its significant improvement over estimating the expectations separately.
The algorithm and the test cases have been implemented using OPENTURS
and the code to reproduce the numerical experiments is publicly
available at:
https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2FJulien6431%2FMultiple_expectation_estimation.git&data=05%7C01%7Canne.dutfoy%40edf.fr%7C2261430b2f4542bee00608db41b97753%7Ce242425b70fc44dc9ddfc21e304e6c80%7C1%7C0%7C638176037064190188%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=Ci5NIc5yqZeJV%2FvQIGGWAmmkFp6h2Az44Ib79WYeA7M%3D&reserved=0.



 **oteclm:  OpenTURNS module for the Extended Common Load Method**, V. Rychkov, A. Dutfoy (EDF).

The Extended Common Load Method was established by T. Mankamo in the 1990s to study common cause failures in the special case of highly redundant systems (in practice when the number of redundant components exceeds 4).  Currently, the ECLM is used to calculate the probabilities of simultaneous blockage of several control clusters in a nuclear power plant. 
The oteclm module is an OpenTURNS module allowing to deploy the method and to take advantage of the advanced features of OpenTURNS to obtain more results than those initially proposed.


 **How GEMSEO uses OpenTURNS for multidisciplinary problems**, M. de Lozzo (IRT St Exupery).
 
The purpose of multidisciplinary design optimization (MDO) is to find a design solution that achieves a compromise between coupled disciplines, e.g. aerodynamics, structure, acoustics, economics and ecology. The literature proposes many ways to formulate an MDO problem whose pros and cons are case-dependent. The open source Python library GEMSEO automates the creation of the MDO process and its reconfiguration when changing the formulation. Then, to solve and analyze an MDO problem, GEMSEO proposes optimizers, designs of experiments, visualizations, coupling algorithms and surrogate models. Most capabilities use specialized libraries and can be easily extended with public and private plugins. Lastly, GEMSEO offers features for uncertainty management that rely strongly on OpenTURNS, e.g. uncertainty quantification and propagation, sensitivity analysis, polynomial chaos expansion, robust MDO. After a general introduction of the library, we will present how GEMSEO uses OpenTURNS for multidisciplinary problems under uncertainty.

 **Using OpenTURNS for probabilistic modeling in the case of dependent inputs. Application to a study of the impact of climate on aviation**, S. Salles (CERFACS).  

This PhD project aims at quantifying the impact of global warming on aircraft ground operations and more specifically, how future atmospheric conditions will affect performance at take-off according to different socio-economic scenarios. For that purpose, atmospheric variables resulting from global circulation climate models simulations, are used as inputs to an in-house aircraft performance model that produces performance variables as outputs. Due to the complexity of climate models, these atmospheric variables are subjected to large uncertainties. It is therefore important to quantify them properly through probabilistic modeling. Once quantified, uncertainties are propagated through the aircraft model to uncertainties on performance outputs. Sensitivity analysis is then used to identify and classify the major sources of uncertainties in the output. Because there is dependency between atmospheric variables, their joint distribution is estimated with fitting methods inherited from the copula theory. Sobol indices and Shapley effects are then computed with OpenTURNS and the otshapley library. This presentation will present how OpenTURNS was used to build the input joint distribution, the sensitivity analysis results and how the fitting method influences these results. 

 **A digital twin of the Grand'Maison thrust bearing**, N. Tardieu (EDF) 

This work aims to explore the use of the Digital Twins technology to monitor the equipment of an hydraulic power plant. More specifically, the thrust bearings of the reversible Francis turbine of the Grand'Maison power plant are considered. 
The mathematical description of the bearings results in a complex, multi-physical and multi-scale physical model that requires 2 physics codes that are strongly coupled. The solution time is  about one hour and it cannot be used as such in monitoring tools.
To circumvent this difficulty, the proposed methodology  is based on the reduction of the high-fidelity physical model using the chaos polynomial technique of the openTURNS library. By using this meta-model, the physical problem can be solved instantly with a controlled precision. The digital twin defined in this way can be used in a several manner: to propagate uncertainties in the input data or to assist in decision making when a monitoring sensor exceeds a threshold. 

 **Info-gap robustness assessment of reliability evaluations using several OpenTURNS features**, A. Ajenjo (EDF)

Power generation facilities such as nuclear and hydroelectric power plants are typical examples of complex industrial systems for which high safety standards must be met. These safety assessments generally rely on the use of computer models that simulate the real behavior of the studied system under specific operational conditions. However, this framework faces various sources of uncertainty that are commonly separated into aleatory uncertainty (due to natural variability of physical phenomena) and epistemic uncertainty (due to lack of knowledge). Techniques considering the propagation of aleatory uncertainty enable to evaluate risk-oriented quantities of interest such as low failure probabilities or high-order quantiles on which safety-related decisions are justified. However, these evaluations incorporate assumptions as, in practice, information is limited especially when considering complex systems and rare events.
Therefore, one may be interest in the notion of robustness to these underlying assumptions. The info-gap framework quantifies this broad notion by evaluating the highest level of epistemic uncertainty for which the system still guarantees an acceptable performance. In this work, it is applied to two real industrial cases, namely the reliability assessment of penstocks and the risk assessment of a nuclear accident related to a loss-of-coolant scenario. The methodological layers involved, summed up as aleatory and epistemic uncertainty representation, reliability quantity estimation and successive optimization problems, are tackled with the help of the OpenTURNS library.

 **Automotive Reliability Engineering with OpenTURNS: From Car Data to Validation Plan**, N. Bachelier (Renault).

Today, car connectivity allows OEM to get big data, compliant with
GDPR, from cars. Using OpenTURNS, best practices are deployed to make most realistic Stress – Strength computations regarding customer usage.
From usage (maneuvers / km), using parametric or non-parametric or upper tail distribution fitting and copula for usage and mileage dependency, Stress distribution (maneuvers @ given mileage or time in service) is more realistic.
Following Stress – Strength computations and no failures validation plan dimensionning give much more right sized tests.
This right sizing increases customer satisfaction and car residual value.
