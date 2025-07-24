<details>
  <summary>Click this if your name is Andrea</summary>
  :P
</details>

## Varying the <sup>138</sup>Ba, <sup>88</sup>Sr, <sup>64</sup>Ni, and <sup>56</sup>Fe Neutron Capture Rates
Cescutti et. al. (2018) highlighted the four nuclei listed in the title as critical nuclei in their sensitivity study for the impact of s-process nucleosynthesis in AGB stars. We decided to also vary these four rates in the WinNet REACLIB parameter file to see their relative effects on the final abundances. Rather than taking all the rate parameters from a different database, we decided to just shift a<sub>0</sub>, the first parameter of the rate equation (see "Varying the <sup>13</sup>C(alpha,n)16O Reaction Rate(s)" for this equation). 
### <sup>138</sup>Ba
<sup>138</sup>Ba is a neutron magic number nucleus at the high end of the main s-process path. Any significant change in the neutron capture rate could have impactful consequences to any further nucleosynthesis. And in fact, it did. T

## Extra Movies . . .
We were curious to see what would happen if we included fission rates, neutrino interactions, and weak interactions in the simulation since these are excluded. Here is the plot showing only including the fission rates (despite the fact that this does not happen in AGB stars):


https://github.com/user-attachments/assets/e2c655af-4044-415a-add4-a8a8b6723e17

The reaction network only makes it to the N=82 shell closure and no further. Cool!