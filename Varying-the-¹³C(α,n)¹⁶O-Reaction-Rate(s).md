## Introduction: Why vary the rate?
The ¹³C(α,n)¹⁶O reaction is the primary source of neutrons for the main s-process in AGB stars. Any changes to the initial conditions of the stellar matter, such as the abundances (see a previous subsection in this Wiki), affects the amount of matter we have to work with; any variation in the rates of neutron production will affect how the neutron-capture nuclei evolve along the s-process path. In this portion, we have documented how changing the reaction rates which specifically control the neutron flux affects the final abundances and s-process evolution in the star.

### Which rates were varied?
Both the forward reaction rate ( ¹³C(α,n)¹⁶O , neutron production) and the reverse rate ( ¹⁶O(n,α)¹³C , neutron destruction) were modified in our simulations, using the JINA-REACLIB database. It is important to make sure that the monitored network of rates for alpha capture on ¹³C come from the same model library; otherwise, it would be difficult to conclude whether any changes came from the difference in rates or rather from other discrepancies in model structure. The original model of choice for WinNet was Guo et. al. (2012), nicknamed as 'gl12' in WinNet and JINA documentation, as well as the results referenced and shown on this page. A list of all four available reaction rate models and their abbreviations are:
   * 'gl12' -- Guo et. al. (2012)
   * 'hd08' -- Heil et. al. (2008)
   * 'nacr' -- Angulo, C. (1999)
   * 'cf88' -- Caughlan, G. R. (1988)

## Methodology: Modifying the WinNet Code
The general framework for an s-process simulation using an AGB star exists in WinNet, called 'Example_AGB_cescutti', using the astrophysical model framework and initial abundances from G. Cescutti et. al. (2018). We did not modify or change any initial conditions (other than the 13C initial abundance, see the Wiki subpage on this). One portion of the simulation which was modified (removed) was the thermal pulse (TP) portion. This was largely due to the difficulties seen by all three of our WinNet programs in running the two portions of the simulation together. 

### Step 1 - Modifying The Reaction Rates
The first step was to open the data file containing the reaction rates and manually change the rate parameters. The reaction rates are obtained from JINA-REACLIB online and were calculated using the equation below (Cyburt et. al., Szányi et. al.):
<p align="center">
  <img src="https://github.com/user-attachments/assets/7bc63062-b75c-4e98-9632-efa36f85a39b" alt="Screenshot" width="400" />
</p>
As noted previously, both the forward and reverse reaction rates for the production of neutrons from 13C were modified. All four possible model libraries within REACLIB were used, independently, to observe the effects on the resulting network. 

### Step 2: Simulations with WinNet
#### 2(a): Creating the Plots
Because the TP portion of the AGB simulation was removed, the generic 'Plot_me.py' file that was created by running the simulation needed to be modified to remove any references to this data. Due to the fact that all three of our computers are Mac machines as well, some modifications were added to the script to make plots that could be saved outside of Docker rather than viewed live in the container. The generated plots compare the initial mass fraction to the final mass fractions generated (a) from WinNet to (b) from Cescutti et. al. (2018) data. For the four model parameters, these plots are shown below:

cf88:
<img width="400" height="300" alt="sprocess_abundances_cf88" src="https://github.com/user-attachments/assets/f5ff14d3-e961-4e55-add3-dd41a5672f05" />
nacr:
<img width="400" height="300" alt="sprocess_abundances_nacr" src="https://github.com/user-attachments/assets/5787a596-cbc6-45f4-a8cb-61bee15f8ef3" />
gl12:
<img width="400" height="300" alt="sprocess_abundances_gl12" src="https://github.com/user-attachments/assets/3faea141-0db0-4cff-a3ae-f2ffd91c634f" />
hd08:
<img width="400" height="300" alt="sprocess_abundances_hd08" src="https://github.com/user-attachments/assets/8dc21928-d171-4487-bb91-6b0ce2480fed" />

#### 2(b): creating the movie
The four models were then converted into four different animations showcasing the effect of the rate change on the propagation of nuclei up the nuclear chart. These four movies are shown below, again labeled by the particular reaction rate model used:

cf88:

https://github.com/user-attachments/assets/e9d16a7d-acb9-447c-934c-9c4f0415ca7c

nacr:

https://github.com/user-attachments/assets/e23b774f-2623-4e84-9eb4-955b5b549138

gl12:

https://github.com/user-attachments/assets/c8f08b81-ec1d-4400-bfd0-fa8bde8402e8

hd08:

https://github.com/user-attachments/assets/0596c3e6-da3b-4eb6-b528-048a76f0522a

### Step 3: Plotting the Four Networks for Comparisons
A separate Jupyter notebook using pandas and dataframes was developed in order to perform a direct comparison of the reaction rates on the final abundances. The following figure shows the two extreme regions of mass number, zoomed in for ease of viewing. 

<img width="1400" height="500" alt="allFourRates_zoomed_panel" src="https://github.com/user-attachments/assets/e6a50e08-cb1d-4872-9aee-12f641d2a42f" />

It is easy to see the effect on the A = 13 region of the chart when the ¹³C(α,n)¹⁶O / ¹⁶O(n,α¹³C rate(s) varied; however, the majority of the lower-A isotopes were fairly consistent across models. The high-A nuclei do show slight model-dependent fluctuations, but nothing that is of huge consequence. This makes sense to us, because all we have modified on this portion of the project so far is the rate of consumption (or production) of 13C rather than the initial abundance. 

The most interesting thing to note is that the oldest data (cf88, from 1988) is also the rate that had the most significant change: relative under-production of high-A isotopes compared to the newer models. This rate is also the lowest of the four REACLIB database rates for the ¹³C(α,n)¹⁶O reaction, and having a lower rate of production of neutrons would result in a lower total abundance of heavier-mass nuclei.

### Step 4: Putting It All Together: Initial Abundances and Reaction Rates
We decided next to combine the two variations we made to the WinNet AGB simulation (initial abundances and reaction rates). The goal here is to see how this would affect the final animation when compared to the initial, unmodified, example animation from WinNet. These movies are found on the home page of the Wiki, with an explanation as to the findings and conclusions drawn. Below is a plot showcasing the effect of changing the initial 13C abundance by a factor of 3x and 1/3x for the REACLIB model with the most deviation (cf88 from 1988). 

<img width="1440" height="576" alt="changeAbundance_cf88_zoomed" src="https://github.com/user-attachments/assets/35022a58-f76b-4c24-a000-8b26b0015063" />

There is more obvious change at both extremes in mass number. When the initial abundance is tripled from the original value given by Cescutti et. al. (2018), we see that the s-process propagates towards higher abundances with heavier isotopes, which makes sense to us because the amount of neutrons present in the AGB environment increases and hence the neutron capture probability goes up. When the initial abundance is cut to a third of what it was originally, we see that the s-process does not generate as many high-A nuclei, which also makes sense using the inverse of the previous argument. 

## Conclusions
This portion of the project confirmed what we expected: the rates reported in JINA-REACLIB do not cause significant variations in the s-process path. The higher-A nuclei have slight differences in their final abundances; however, these changes are minimal (within the same order of magnitude, as can be seen from Figure ##). What greatly impacted the final evolution of matter was changing both the rate and the initial 13C abundance, as can be seen from Figure ##. It can be concluded, therefore, that the particular initial density of matter in the stellar environment has a greater impact on the evolution of the s-process than the reaction rate variations for the primary production and destruction mechanisms of neutrons in AGB stars.

Further places of study for this project would be to (1) more dramatically change the reaction rates by scaling the rates by a large constant factor and (2) modify the reaction rates for any other neutron poisons. Including the thermal pulse (TP) portion of the AGB simulation alongside the 13C pocket would also be interesting, but due to time constraints, the TP portion was ignored from this project.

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