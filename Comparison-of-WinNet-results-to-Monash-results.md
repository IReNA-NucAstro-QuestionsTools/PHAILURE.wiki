As the abundances of 3 $\mathrm{M_{\odot}}$ $Z$ = 0.014 model available from Monash publications (Set 0 models from Szányi et al., 2025), we can compare the predictions for the abundance pattern of WinNet Example_AGB_cescutti_C13pocket model. First, we check the differences between the two models:

- **Trajectory.** The WinNet example run simulates only one interpulse period between the sixth and the seventh thermal pulses, i.e., there is no contribution from the thermal pulse. The Monash code runs through the whole evolution of the stars, including 28 thermal pulse circles. It means that the temperature conditions can be much different in the models.
- **Method and input physics.** The WinNet example run only calculates the abundances in the intershell, i.e., provides us pure s-process material, while the Monash code dredges up the material of the intershell into the surface. For these so-called third dredge-ups and also for the convection, the Monash code uses a time-dependent mixing scheme, which also modifies the abundance of the isotopes. 
- Although both models use solar abundances for initial (with some example in the case of WinNet, see Table 1 of Cercutti et al., 2018), but not from the same source: WinNet and Monash take the abundances from Grevesse & Noels (1993) and Asplund et. al. (2009), respectively.
- **Nuclear input.** Both codes use JINA reaclib fits; therefore, e.g., the same decay rates, but there are some key differences:
   - WinNet uses 'gl12' labelled fit for $\mathrm{^{13}C(\alpha,n)}$, while Monash uses 'il10' fit based on Iliadis et al. (2010).
   - WinNet uses 'ks03' labelled fits (based on the KaDoNiS database v0.3) for $\mathrm{(n,\gamma)}$ reaction, while Monash uses 'ka02' labelled fits (based on the KaDoNiS database v0.2).
- **Inclusion and size of the $\mathbf{^{13}C}$ pocket.** In the WinNet example run, we change the pocket size with changing the mass fraction of $\mathrm{^{13}C}$, i.e. this fraction is the same in the whole region. In Monash code, the protons from the envelope are partially mixed at the end of each TDU down to a mass extent in the intershell denoted by $M_{\mathrm{PMZ}}$, using an exponential profile. In this model, $M_{\mathrm{PMZ}}$ = 2 $\times$ $10^{-3}$ $\mathrm{M_{\odot}}$, which corresponds to $X_\mathrm{^{13}C}$ = 2.60 $\times$ $10^{-2}$ in WinNet model, which uses $X_\mathrm{^{13}C}$ = 1.95 $\times$ $10^{-2}$.

To eliminate the above differences between models, we normalised the number abundances to the abundance of the unbranched _s_-only isotope $\mathrm{^{150}Sm}$. 

<img width="800" height="600" alt="monwin" src="https://github.com/user-attachments/assets/17d201f4-ca2b-442c-96c0-befd721ef7ec" />

Conclusions:

- Monash code only includes the relevant (328) isotopes for the _s_-process, instead of the huge network (2000 isotopes) of WinNet. Therefore there are a lot more blue dots than red ones. 
- As abundances of the Monash model are the mix-up of initial composition and the _s_-process material, the iron peak isotopes are present to a larger extent than in the WinNet model.
- The first and the second abundance peaks are higher in the WinNet model, which suggests that we can make the predictions of the two models closer if we increase the pocket size. The predictions of the two models are closest at around $X_\mathrm{^{13}C}$ = 2.30 $\times$ $10^{-2}$:

<img width="800" height="600" alt="monwin4" src="https://github.com/user-attachments/assets/7c3a7d0e-f79b-42d9-8f5e-a30bc98e5b4d" />
