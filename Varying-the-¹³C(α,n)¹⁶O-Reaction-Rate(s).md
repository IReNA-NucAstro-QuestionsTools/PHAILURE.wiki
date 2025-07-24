## Introduction: Why vary the rate?
The ¹³C(α,n)¹⁶O reaction is the primary source of neutrons for the main s-process in AGB stars. Any changes to the initial conditions of the stellar matter, such as the abundances (see a previous subsection in this Wiki), affects the amount of matter we have to work with; any variation in the rates of neutron production will affect how the neutron-capture nuclei evolve along the s-process path. In this portion, we have documented how changing the reaction rates which specifically control the neutron flux affects the final abundances and s-process evolution in the star.

### Which rates were varied?
Both the forward reaction rate ( ¹³C(α,n)¹⁶O , neutron production) and the reverse rate ( ¹⁶O(n,α)¹³C , neutron destruction) were modified in our simulations, using the JINA-REACLIB database. It is important to make sure that the monitored network of rates for alpha capture on ¹³C come from the same model library; otherwise, it would be difficult to conclude whether any changes came from the difference in rates or rather from other discrepancies in model structure. The original model of choice for WinNet was Guo et. al. (2012), nicknamed as 'gl12' in WinNet and JINA documentation, as well as the results referenced and shown on this page. A list of all four available reaction rate models for modifications were:
   * 'gl12' -- Guo et. al. (2012)
   * 'hd08' -- Heil et. al. (2008)
   * 'nacr' -- Angulo, C. (1999)
   * 'cf88' -- Caughlan, G. R. (1988)

## Methodology: Modifying the WinNet Code

## Results: Movies and Plots

## Conclusions
Further places of study for this project would be to (1) more dramatically change the reaction rates by scaling the rates by a dramatic constant factor and (2) modify as well the reaction rates for any neutron poisons. Including the thermal pulse portion of the AGB simulation alongside the 13C pocket would also be interesting, but due to time constraints, the TP portion was ignored from this project.

## Relevant WinNet Codes / Files

## Literature Review / References (also on main page)
- Reichert, M. et. al. "The Nuclear Reaction Network WinNet." ApJ 268(2), 28 (2023).
- Cescutti, G. et. al. "Uncertainties in s-process nucleosynthesis in low-mass stars determined
from Monte Carlo variations." MNRAS 478, 4101–4127 (2018).
- Cescutti, G. & Matteucci, F. "Impact of AGB Stars on the Chemical Evolution
of Neutron-Capture Elements." Universe 2022 8, 173 (2022).
- Szányi, B. et. al. "Impact of T- and ρ-dependent decay rates and new (n,γ)
cross-sections on the s process in low-mass asymptotic giant
branch stars." A&A, 697, A48 (2025).
- Caughlan, G. R. "Thermonuclear Reaction Rates V." ADNDT 40, 283 (1988).
- Angulo, C. "A compilation of charged-particle induced thermonuclear reaction rates." Nuclear Physics, A656, 3-183 (1999).
- Heil et. al. "The 13C(α, n) reaction and its role as a neutron source for the s process." PRC78, 025803 (2008).
- Guo et. al. "NEW DETERMINATION OF THE 13C(α,n)16O REACTION RATE AND ITS INFLUENCE ON THE s-PROCESS NUCLEOSYNTHESIS IN AGB STARS." ApJ 756 193 (2012)
- JINA Reaclib database: [Cyburt et al., ApJS 189 (2010) 240](http://iopscience.iop.org/0067-0049/189/1/240).