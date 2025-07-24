# PHysicists Attempting sImuLations Under a Restrictive Environment (PHAILURE)
### Sydney Coil, Chloe Jones, and Balázs Szányi

## Background: The s-process

The competition between $\beta$-decay lifetimes and neutron capture cross sections affects the final nucleosynthesis abundances. When the series of slow neutron captures along a stable isotopic chain reaches a very long-lived, yet unstable, nucleus, the direction of propagation after this nucleus is highly sensitive to the neutron capture rates and the neutron flux of the environment. These are called 'waiting points' or 'branching points'.

When an AGB star above 3 $\mathrm{M_{\odot}}$ begins to thermally pulse and reaches temperatures above 300 MK, it is possible to ignite the $\mathrm{^{22}Ne(\alpha,n)^{25}Mg}$ reaction in the He shell. In the H shell, the $\mathrm{^{13}C(\alpha,n)^{16}O}$ reaction provides substantial free neutrons for use during the s-process. However, this reaction does not occur enough to match observations of stellar neutron flux, and the <sup>14</sup>N(n,p)<sup>14</sup>C reaction is a neutron poison. To solve this problem, a partial mixing zone (PMZ) was proposed to introduce hydrogen from the H-burning layer to <sup>12</sup>C, which triggers the reaction pathway <sup>12</sup>C(p,γ)<sup>13</sup>N(β)+)<sup>13</sup>C. This PMZ is often referred to as the <sup>13</sup>C pocket. ***What is the source on this?***

Our work builds on that of Cescutti et. al (2018, arXiv). This work looked at s-process isotopic abundances in a <sup>13</sup>C pocket to determine uncertainties in both neutron capture and beta-decay rates. Cescutti found that beta-decay rates had the most impact around branching points and neutron capture rates on <sup>56</sup>Fe, <sup>64</sup>Ni, and <sup>138</sup>Ba. Cescutti et. al (2018, RAS) goes into more detail about the methods to determine the effects of these neutron capture rates on the overall reaction network. In this study, each rate was changed in mass instead of being changed one at a time. To support this work, we changed certain reaction rates individually and also examined the impact of the size of the pocket.

Motivation + Conclusion: 

From literatures, need to rewrite: 

"In the thermally pulsing AGB phase, conditions are suitable for ($\mathrm{\alpha}$,n) neutron-source reactions to be initiated in the He-rich intershell. The $\mathrm{^{22}Ne(\alpha,n)^{25}Mg}$ reaction is activated for temperatures greater than 300 MK during the convective pulses of AGB stars with an initial mass greater than $\sim$ 3 $\mathrm{M_{\odot}}$. The $\mathrm{^{13}C(\alpha,n)^{16}O}$ reaction is activated during the H-burning phase, at \textit{T} $\sim$ 90 MK and results in a high total amount of free neutrons but a low maximum neutron density ($\sim$ $\mathrm{10^{7}}$ $\mathrm{n\,cm^{-3}}$). Recent studies of the low-energy range of the 13C(a,n)16O reaction rate at the deep underground accelerator facilities of LUNA in Italy (83) and JUNA in China (84) have removed most of the uncertainties in the extrapolation of the previous higher-energy data. The overall uncertainty is presently at the level of 20%, and_
_efforts are underway to reduce this value using a new Monte Carlo–based, Bayesian error analysis of the cross-section data. However, there is not enough 13C in the H-burning ashes to produce the strong neutron flux required to match the observations and, furthermore, the H-burning ashes also contain large quantities of 14N, which is a neutron poison via the 14N(n,p)14C reaction. A solution to this problem was found by assuming that at the deepest extent of each TDU episode, when a sharp discontinuity is present between the convective H-rich envelope and the radiative He-rich region, a partial mixing region (PMZ) could form where protons and a high 12C abundance are present together. The proton-capture chain 12C(p,g)13N(b+)13C would then lead to the formation of a so-called 13C pocket. The formation of the PMZ leading to the 13C pocket has provided a good solution to the problem of the missing 13C neutron-source abundance in AGB stars. However, there is still no consensus on the physical process that drives such partial mixing, and different methods have been used by different groups in theoretical simulations."

- Varying the <sup>13</sup>C($\mathrm{\alpha}$,n) rate: determines what fraction of <sup>13</sup>C burns during the interpulse period / lower rate, lower s-process abundances
- Varying the pocket size: the pocket size is very uncertain / $N_\mathrm{n}$ (neutron density) $sim$ $\frac{X(13C}{X56Fe} --> higher $N_\mathrm{n}$ results higher $\tau$ (neutron exposure) = $\int N_n v_{th} dt$ --> higher $\tau$ shifts the abundance peak towards heavier isotopes 

## Results
### Our first simulation: simulating the <sup>13</sup>C pocket of a thermally-pulsing AGB star in WinNet

https://github.com/user-attachments/assets/da88020e-2d61-4140-9731-acad4a94e28b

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