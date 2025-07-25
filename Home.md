# PHysicists Attempting sImuLations Under a Restrictive Environment (PHAILURE)
### Sydney Coil, Chloe Jones, and Balázs Szányi

## Background: The _s_ process

The _slow_ neutron capture process ('_s_ process') is a series of neutron captures that occurs along the line of stability up the nuclear chart. There are two primary sites and two primary sources for the _s_ process: $\mathrm{^{13}C(\alpha,n)^{16}O}$ in AGB stars ('main' _s_ process) and $\mathrm{^{22}Ne(\alpha,n)^{25}Mg}$ in massive stars ('weak' _s_ process). The amount of initial neutron seed material, the relevant reaction rates for neutron production, and the temperature of the star affect the final abundance pattern observed; the two different processes and stellar environments, then, will typically cover different mass regions of the nuclear chart, with a small region of overlap. However, when an AGB star above 3 $\mathrm{M_{\odot}}$ begins to thermally pulse and reaches temperatures above 300 MK, it is possible to ignite the $\mathrm{^{22}Ne(\alpha,n)^{25}Mg}$ reaction in the He-rich intershell located between He- and H-burning shells during the thermal pulses. The $\mathrm{^{13}C(\alpha,n)^{16}O}$ reaction, which is active during the H-burning phases, is the primary neutron source, and provides substantial free neutrons for use during the _s_ process. However, this reaction does not occur enough to match observations of stellar neutron flux, and the <sup>14</sup>N(n,p)<sup>14</sup>C reaction is a neutron poison. To solve this problem, a partial mixing zone (PMZ) was proposed to introduce hydrogen from the H-rich envelope to <sup>12</sup>C, which triggers the reaction pathway <sup>12</sup>C(p,γ)<sup>13</sup>N(β+)<sup>13</sup>C. This reaction pathway creates the <sup>13</sup>C pocket.

Our work builds on that of Cescutti et. al (2018). This work looked at _s_-process isotopic abundances in a <sup>13</sup>C pocket to determine uncertainties in both neutron capture and $\beta$-decay rates. Cescutti found that $\beta$-decay rates had the most impact around branching points and neutron capture rates on <sup>56</sup>Fe, <sup>64</sup>Ni, and <sup>138</sup>Ba. In this study, each rate was changed in mass instead of being changed one at a time. To support this work, we changed certain reaction rates individually and also examined the impact of the size of the pocket.


## Results
To show how this reaction calculation changes, we first present the preliminary network calculation with standard reaction rates and abundances:

https://github.com/user-attachments/assets/da88020e-2d61-4140-9731-acad4a94e28b

More in-depth individual changes can be reviewed under their respective changes. Here, we present the most dramatic change to the network calculation, which includes an increase to the <sup>13</sup>C abundance by a factor of 3 and using the JINA-REACLIB rate found in cf88. This reaction rate (outlined in more detail in the "Varying the <sup>13</sup>C(α,n)<sup>16</sup>O Reaction Rate(s)" page) resulted in the most drastic network change from the network we were given, in addition to also being the oldest reaction rate used. The resulting network calculation is as follows:

https://github.com/user-attachments/assets/d6ac39ac-92b6-4c67-a8a3-374ce8cfcb1e

As expected, the reaction pathway does not change at all. In addition, the abundance fraction favors toward the higher A species, as expected when changing the initial <sup>13</sup>C abundance. While changing the reaction rate on its own under-predicts the abundance of high A species, when run in combination with an elevated initial <sup>13</sup>C abundance, the effect of raising the initial abundance supersedes that of changing the reaction rate, and the high A elements are overproduced with respect to the initial calculation. Varying the <sup>13</sup>C($\mathrm{\alpha}$,n) rate determines what fraction of <sup>13</sup>C burns during the interpulse period. In addition, the pocket size is very uncertain: $N_\mathrm{n}$ (neutron density) $\sim$ $\frac{X(13C)}{X(56Fe)}$. A higher $N_\mathrm{n}$ results in higher $\tau$ (neutron exposure) = $\int N_n v_{th} dt$, and higher $\tau$ shifts the abundance peak towards heavier isotopes. A more detailed analysis of each change in isolation can be found in respective pages.

Further places of study for this project would be to (1) more dramatically change the reaction rates by scaling the rates by a large constant factor and (2) modify the reaction rates for any other neutron poisons. Since Cescutti et. al. also varied important waiting point abundances and rates, for isotopes like <sup>56</sup>Fe, <sup>64</sup>Ni, and <sup>138</sup>Ba, future versions and updates to this model should include changes to these isotopes as well. Including the thermal pulse (TP) portion of the AGB simulation alongside the 13C pocket would also be interesting, but due to time constraints, the TP portion was ignored from this project.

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
- Lugaro, M. et al. "The s Process and Beyond." ANNUAL REVIEW OF NUCLEAR AND PARTICLE SCIENCE 73, 315 (2023)
- Thielemann, F.-K. "Thermonuclear reaction rates from statistical model calculations." Advances in nuclear astrophysics; Proceedings of the Second IAP Workshop, Paris, France, July 7-11, 1986